# Port a Rust de Freeder v87-exp — notas de trabajo

> Este archivo es la bitácora del port (para retomar el trabajo). Lo que se verificó de verdad y lo que no, está en `README.md`.

## Decisiones

- **Aplicación nativa de escritorio** (no un envoltorio web): lógica en Rust puro (`freeder-core`), adaptadores de plataforma
  (`freeder-platform`) y la interfaz con **egui/eframe 0.38** (`freeder-app`, renderer `glow`).
- Cada módulo de `freeder-core` conserva el nombre y la API de su equivalente en Dart (`flutter_app/lib/core`, `lib/state`),
  que es a su vez port del JS original (`src/exp/*.js`, `index_exp.html`).
- Enteros de Dart → `i64`; `double` → `f64`; JSON suelto (`Object?`) → `serde_json::Value` (con `preserve_order` y `float_roundtrip`).
- Cadenas: la lógica trabaja con `String` de Rust; donde Dart/JS usan unidades UTF-16 (índices de texto) se usa `util::len16`.
- Tiempo/temporizadores: sin closures; cada motor tiene su cola de temporizadores y un `tick(now_ms)` (ver `scheduler`).
- Pruebas de oro: `crates/freeder-core/tests/golden/*.json` (generados ejecutando el JS original con `tools/golden/*.js`).

## Convenciones de port (obligatorias para todos los módulos)

1. **Nombres**: el módulo Rust se llama como el archivo Dart (`quiz_flow.dart` → `quiz_flow.rs`); funciones y campos en
   `snake_case` con el mismo nombre (`computePts` → `compute_pts`); tipos en `CamelCase` sin cambios. Comentarios y
   documentación en español, como el resto del proyecto (copiar los de Dart cuando expliquen un «por qué»).
2. **El JS original manda**: si el Dart y el JS (`/home/claude/freeder/src/exp/*.js`, `index_exp.html`) discrepan, vale el JS
   (los vectores de oro salen de él). Cualquier discrepancia hallada se anota en el informe final del módulo.
3. **Tiempo**: nada de `Future`, `async`, hilos ni closures que capturen el estado. Los temporizadores usan
   `scheduler::Timers<Tag>` (una etiqueta `enum` por temporizador) y un `tick()` que despacha con `match`; los relojes son
   `Rc<dyn Clock>` (`SystemClock` en la app, `ManualClock` en las pruebas). En las pruebas, «avanzar el reloj» = repetir
   `set(next_due)` + `tick()` hasta el destino, para que cada temporizador vea la hora a la que venció (como el reloj falso de Dart).
4. **Callbacks de puertos → eventos sondeados**: `tts_port` y `speech_port` entregan sus avisos con `poll()`; `DocImporter::pick`
   es síncrono. La lógica nunca bloquea esperando a la plataforma.
5. **JSON suelto** (`Object?`) = `serde_json::Value`; números de Dart `int` = `i64`, `double` = `f64`; mapas ordenados = `IndexMap`.
   Para equivalencias de JS (`Math.round`, `toFixed`, `trim`, longitud UTF-16, `imul`…) usar `util`. Regex: crate `regex` con
   clases ASCII (`[0-9]`, no `\d`) porque JS `\d` es ASCII; sin lookahead (se codifica a mano).
6. **Pruebas**: cada módulo trae pruebas en `tests/<modulo>*.rs` (o `#[cfg(test)]` si no hay vectores) que repiten el test de Dart
   (`flutter_app/test/*.dart`). Los vectores JSON están en `tests/golden/` y se leen con `tests/common/mod.rs`
   (`load_golden`, `expect_json` con tolerancia 1e-9).

## Entorno de verificación

- `cargo test -p freeder-core` y `-p freeder-platform` con `CARGO_TARGET_DIR` fuera del proyecto (el scratchpad).
- Solo hay toolchain de Linux x86-64 (no se pudo instalar el objetivo de Windows): lo específico de Windows/macOS se compila por
  primera vez en GitHub Actions (`.github/workflows/build-rust.yml`).
- Para capturar la app real: `xvfb-run` + Mesa llvmpipe (software GL). Variables: `FREEDER_DATA` (carpeta de datos),
  `FREEDER_SIZE=480x860`, `FREEDER_SHOT_DIR` y `FREEDER_SCRIPT="wait=1;theme=pixel;samples;shot=nombre;quit"` (los comandos
  están en `run_cmd` de `crates/freeder-app/src/main.rs`; `import=ruta1|ruta2` importa archivos como si se soltaran en la ventana).
- Antecedente: el primer intento de «Freeder PC» (hecho con Codex, `Freeder_Rust_PC.exe`) se analizó solo de forma estática (no se
  ejecutó); de él se aprovechó únicamente el formato de su `library.json` (ver `freeder-platform/src/codex.rs`).

## Hallazgos que cambiaron también el proyecto Flutter

- `startIndexFor`: con avance 100 % el JS no limita el índice a `n-1` (el port de Dart sí lo hacía) → corregido en `library.dart`.
- Generador de oro del lector: `remainingMs()` del JS no recibe parámetros (lee `idx`); el vector `rem` salía siempre desde 0
  → corregido en `gen_golden_reader.js` y regenerado `reader.json`.

## Lector de PDF propio (nació del fallo «asignatra / rograma» visto en la versión Flutter)

`syncfusion_flutter_pdf` (Flutter) y `pdf-extract` (primer intento en Rust) son bibliotecas de terceros que en algunos PDF
pierden letras. Se escribió un lector propio, gemelo en Rust (`freeder-core/src/pdf_text.rs`) y en Dart
(`flutter_app/lib/core/pdf_text.dart`), y las dos apps lo usan **primero**; la biblioteca queda de respaldo y de contraste
(`choose_own` / `choosePdfText`: gana el propio salvo que la biblioteca saque más de 1,02·letras + 8).

- Tablas de caracteres generadas con `tool/gen_pdf_tables.py` (nombres de glifo Adobe, WinAnsi, MacRoman, Standard, acentos).
- Dos causas posibles del fallo «asignatra / rograma» quedan cubiertas con muestras: anchos 0 para «u» y «p» (`zero_widths`) y
  letras que el ToUnicode deja como U+F075 / U+F070 (`pua_letters`; antes se descartaban como «uso privado»; ahora se pliegan a
  la letra salvo en fuentes de símbolos, donde U+F0B7 sigue siendo «•»).
- PDF de prueba artesanales y su texto esperado: `tool/gen_pdf_samples.py` → `crates/freeder-core/tests/pdfs/` (los mismos
  archivos están en `flutter_app/test/pdfs/`).
- Decisión deliberada: la web (pdf.js) convierte en la práctica cada línea en un párrafo; el lector propio detecta párrafos reales,
  une palabras partidas con guion y une el párrafo que continúa en la página siguiente.
- Sin descifrado: un PDF con `/Encrypt` lanza «el PDF está cifrado» para que se use la biblioteca (que sí abre los que tienen
  clave de usuario vacía).

## Estado del port

| Módulo (Dart → Rust) | Estado |
|---|---|
| util, kv_store, ports, texts, scheduler | hecho (pruebas unitarias) |
| game, scoring | hecho + oro (`game.json`) |
| reader, reader_view, library, session | hecho + oro (`reader.json`) |
| voice_logic, tts_port, speech_port, importer_port | hecho + oro (`voice.json`) |
| quiz_data, quiz, quiz_flow, dictation | hecho + oro (`quiz.json`) y pruebas de flujo |
| fold_table, pixel_felt | hecho + oro (`felt.json`) |
| cuenta, challenge, xstore | hecho + pruebas y oro (`challenge.json`, `store.json`) |
| import_formats, pdf_text | hecho + pruebas (PDF contrastados con poppler) |
| audio/synth, sfx | hecho + oro muestra a muestra (`sfx.json`) |
| state (App, motor, lector, voz, dictado) | hecho (`app_flow`, `quiz_flow`) |
| platform (FileKvStore, importador, TTS, audio) | hecho (14 pruebas); **Windows/macOS sin compilar** |
| UI egui (temas, superficies, pantallas, hojas, superposiciones) | hecho; recorrido por las pantallas en los 4 temas bajo Xvfb |
| README, flujo de GitHub Actions, zip | hecho |

Pendiente / ideas: firma de los ejecutables, icono del `.exe`, desenfoque de fondo (no disponible en egui), dictado por micrófono
en PC, migrar `Id::new`/`Ui::id` cuando se suba de versión de egui.
