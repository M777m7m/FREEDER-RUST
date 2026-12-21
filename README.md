# Freeder para PC (Rust)

Port **nativo de escritorio** de Freeder v87-exp (lectura rápida RSVP con retención, juego de fichas y cuatro temas) para
**Windows, Linux y macOS**. No es un envoltorio web: la lógica está escrita en Rust y la ventana usa egui/eframe.

| Crate | Qué es | Tamaño |
|---|---|---|
| `freeder-core` | Toda la lógica (lector, juego, preguntas, «La cuenta», desafío, recuerdo libre, sonidos sintetizados, lector de PDF…) | ~14 500 líneas |
| `freeder-platform` | Lo que toca el sistema: archivos, selector de archivos, PDF/DOCX/TXT, voz, audio, zona horaria | ~900 líneas |
| `freeder-app` | La ventana (temas, pantallas, lector, hojas, superposiciones) | ~8 000 líneas |

## Cómo obtener el programa (sin instalar nada en tu PC)

1. Sube **el contenido** de esta carpeta (no la carpeta misma) a un repositorio de GitHub. Si no ves `.github` ni `.cargo`,
   son carpetas ocultas: súbelas también (se pueden arrastrar desde el explorador de archivos).
2. En el repositorio abre la pestaña **Actions**, elige **«Compilar Freeder para PC (Rust)»** y pulsa **Run workflow**.
   Tarda unos 10–20 minutos.
3. Entra en la ejecución terminada y baja los **Artifacts**: `Freeder-Windows` (`freeder.exe`), `Freeder-Linux` y `Freeder-macOS`
   (`.tar.gz`; descomprime y, si hace falta, `chmod +x freeder`).
4. Si algún sistema falla, baja el artefacto `logs-…` correspondiente (`01_pruebas.log`, `02_compilar.log`) y envíamelo.

Compilar tú mismo: instala Rust (https://rustup.rs) y ejecuta `cargo run --release -p freeder-app`.
En Linux hacen falta `libasound2-dev`, `libspeechd-dev`, `libxkbcommon-dev` y `libwayland-dev`.

- **macOS**: el programa no está firmado; la primera vez, clic derecho → *Abrir*. El artefacto es para Apple Silicon (M1 o más nuevo).
- **Windows**: SmartScreen puede avisar por ser un programa sin firmar: *Más información → Ejecutar de todos modos*.

## Uso en el escritorio

- **Importar**: Inicio → «Agregar documento» (TXT, DOCX o PDF, hasta 5 MB) o **arrastrar los archivos sobre la ventana**.
  Para texto suelto: Más → «Pegar Texto Manualmente».
- **Teclado en el lector**: `Espacio` reproduce/pausa · `←` `→` retroceden/avanzan (como ⏮ ⏭) · `↑` `↓` ±10 PPM · `V` voz · `Esc` atrás.
- **Datos**: Windows `%APPDATA%\Freeder` · macOS `~/Library/Application Support/Freeder` · Linux `~/.local/share/freeder`.
  Con la variable de entorno `FREEDER_DATA=carpeta` se usa esa carpeta (modo portátil).
- **Más opciones → «Importar de Freeder PC»**: trae los documentos de la primera versión de escritorio
  (`%APPDATA%\FreederPC\library.json`) si existe en el equipo.

## Qué está verificado y qué no (leer antes de confiar)

**Verificado aquí (Linux x86-64):**

- **125 pruebas del núcleo** (15 grupos) y **14 de plataforma**, todas pasan. Muchas comparan contra *vectores de oro* generados
  ejecutando el JavaScript original de la versión web (juego, lector, preguntas, voz, fieltro de píxeles, almacenamiento,
  desafío) y los sonidos se comparan muestra a muestra con los de la web.
- La aplicación completa compila y se ejecutó bajo un servidor gráfico virtual recorriendo las pantallas, hojas y
  superposiciones en los **cuatro temas** (capturas revisadas a ojo), sin errores.
- **Lector de PDF propio** (`freeder-core/src/pdf_text.rs`): se contrastó con `pdftotext` (poppler) sobre un conjunto de PDF
  de Chrome, LibreOffice, LaTeX, XeLaTeX, reportlab y matplotlib, y sobre ~80 PDF reales del sistema: 99,8 % de las letras o más
  en los documentos de prosa. 23 PDF artesanales con el texto esperado escrito a mano y 2 760 archivos dañados al azar no producen ningún pánico. Entre los
  artesanales hay dos que reproducen el fallo visto en la versión Flutter («asignatra», «rograma») por dos caminos posibles:
  anchos 0 para «u» y «p», y «u» y «p» que el PDF declara como caracteres de uso privado (U+F075, U+F070).

**NO verificado:**

- **Las compilaciones de Windows y macOS.** Aquí solo hay toolchain de Linux. El código específico de Windows/macOS
  (ruta de datos, fuentes del sistema, voz WinRT/AVFoundation, selector de archivos) nunca se compiló: lo hace por primera vez
  el flujo de GitHub Actions. Si falla, el registro dice dónde.
- **El sonido y la voz reales.** No hay tarjeta de sonido en este entorno; la síntesis se comprobó numéricamente, no a oído.
- **Tu PDF concreto.** No tengo el archivo que falló en el teléfono; el lector se probó con muchos otros.
- **Pixel-exacto con la web.** La lógica es la misma, pero la pantalla es aproximada (ver abajo).

**Diferencias conocidas con la versión web/Flutter:**

- Sin desenfoque de fondo (*backdrop blur*): egui no lo tiene; los paneles de cristal se dibujan con degradados y reflejos.
- Formato `.doc` antiguo: no se lee (se pide guardarlo como DOCX o PDF), igual que en Flutter.
- **PDF**: el lector propio detecta *párrafos reales* (salto de línea doble solo donde hay un salto de párrafo), une las palabras
  partidas con guion al final de línea y une el párrafo que continúa en la página siguiente. La web (pdf.js) en la práctica
  convierte *cada línea* del PDF en un párrafo; esta diferencia es deliberada. Si el lector propio sacara claramente menos letras
  que `pdf-extract` (la biblioteca de respaldo), se usa el de la biblioteca.
- PDF cifrado con contraseña: no se abre. PDF escaneado (imagen): no tiene texto; se avisa.
- El dictado por micrófono no se ofrece en PC (el botón no aparece).

## Créditos de recursos incluidos

Carlito (letra de la interfaz), Liberation Sans/Serif/Mono y DejaVu Sans (letras del visor cuando no hay Arial/Georgia/Courier
del sistema), Noto Color Emoji (iconos en imagen). Las licencias están junto a los recursos: letras en
`crates/freeder-app/assets/fonts`, emoji en `crates/freeder-app/assets/emoji`.

Las carpetas `tool/` y `tools/` son generadores de datos (tablas de caracteres de PDF, PDF de prueba, miniaturas, vectores de
oro, textos de ejemplo). Los de `tools/` ejecutan el JavaScript original de la versión web, que no va en este paquete: sirven
para regenerar archivos, no para compilar.

Bitácora técnica del port (decisiones, convenciones, estado de cada módulo): `PORTING_RS.md`.
