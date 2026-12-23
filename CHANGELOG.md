# Changelog

All notable changes to the Captain Tsubasa (Mega CD) English translation.

## 1.0 — 2026-12-23 (public release)

- **Public release v1.0**: xdelta patch `CaptainTsubasa_MegaCD_english_v1.0.xdelta`
  (MD5 `25f22d1a56d2c86d6f12778bd3309a94`) against the clean Japanese Track 1
  (`0b855e1f4d00e679e9d138c3e803ad15`) reproduces Track 1
  `00049706713634e7b008ef025082723d` byte for byte; CUE
  `d2183a67202d1412c156821469890c4a` (351 B).
- **EmuHawk test (author, 23/12/2026)**: full game and outro confirmed working;
  the outro video now plays correctly from the gallery cheat.
- **Known limitation / roadmap**: English subtitles for videos/cinematics are
  **not included in v1.0** and are documented as pending for a later version
  (v1.1); see `docs/SUBTITULOS_PENDIENTES.md` and
  `docs/FR_SUBTITLES_ANALYSIS.md`.
- **Hardware real**: EDC/ECC fixed for all 320 modified Mode 1 sectors;
  confirmation on original hardware is pending after burning the current
  CUE+BIN (the author will test when possible).

## Historial de desarrollo (antes de la release)

- **23/12/2026 (cierre, versión 1.0 publicada)** — El usuario confirma en
  EmuHawk que **el outro ya funciona perfecto** con el build
  `00049706713634e7b008ef025082723d` (R8 dedup + R9 ECC). Se documenta como
  **pendiente para una versión posterior (v1.1)** añadir subtítulos en inglés a
  los vídeos/cinemáticas (análisis de la versión francesa en
  `FR_SUBTITLES_ANALYSIS.md`; sin incluir en v1.0). Se prepara la publicación:
  repo GitHub `migueljerico/captain-tsubasa-megacd-english`, parche xdelta
  `CaptainTsubasa_MegaCD_english_v1.0.xdelta` (MD5
  `25f22d1a56d2c86d6f12778bd3309a94`, Track 1 japonés `0b855e1f…` → Track 1
  inglés `00049706…`), CUE `d2183a67…` e imagen completa CUE+BIN en el release
  v1.0. Queda pendiente la prueba en hardware real por el usuario tras grabar.

- **23/12/2026 (versión 1.0, R8 final + R9 EDC/ECC)** — **Outro corregido sin
  tocar el DMA**: el intento de ayer (`MSTART 0x5BAA 0x1000→0x2000 B`, build
  `5659d74f…` archivado como `old/Captain Tsubasa (English 1.0 outro-fail
  2026-12-22)`) colgaba el handshake Sub/Main en la primera página. Solución
  final: handler OP19 deduplicado en `SSTART` (JMP en `0xDA50` a `0x13F50`,
  tabla 256 B en `0x14100`, strip de 32 slots y DMA original de `0x1000` B);
  máximo 22 glifos únicos/llamada; bloque 68 `0x02FE` recupera el texto
  completo (`ASSISTANCE`, `CO., LTD.`, 75 apariciones). `SSTART_stage`
  `aa2d463a4eec884700cca45a008a4f49`; `CNM_ALL_stage` y `MSTART_stage`
  vuelven a `a509e657…` y `c07d136f…`. **Hardware real (R9)**: los 213/215
  sectores parcheados (y 107 heredados de `Save Select 2`) tenían EDC/ECC
  inválidos; `tools/cd_ecc.py` + `build_final_disc.py` recalculan EDC/ECC de
  los 320 sectores Mode 1 que difieren del Track 1 japonés original, todos
  válidos. Disco final reconstruido con el mismo nombre `English 1.0`: Track 1
  MD5 `00049706713634e7b008ef025082723d`, CUE
  `d2183a67202d1412c156821469890c4a`. Ver `REGRESIONES.md` R8/R9,
  `FR_SUBTITLES_ANALYSIS.md` (análisis de subtítulos de la versión francesa) y
  `tools/verify_final_disc.py` (sectores EDC/ECC OK: 320).
- **22/12/2026 (intento R8 descartado)** — Se probó a ampliar el DMA de
  `MSTART` `0x5BAA` de `0x1000` a `0x2000` B y reajustar bloque 68 `0x02FE` a
  63 glifos (`GRAPHICS`/`SUPPORT`/…). En EmuHawk la primera página salía bien
  pero el juego se colgaba (handshake Sub/Main); build `5659d74f…` archivado
  como `old/Captain Tsubasa (English 1.0 outro-fail 2026-12-22)`. Sustituido
  por la solución final de arriba (dedup OP19, R8).
- **22/12/2026 (versión 1.0)** — **Renombrado a `(English 1.0)`**: los ficheros
  de la raíz pasan de `Captain Tsubasa (English).cue` / `(English) (Track
  1/2/3).bin` a `Captain Tsubasa (English 1.0).cue` / `(English 1.0) (Track
  1/2/3).bin` (contenido del disco idéntico: Track 1 MD5
  `a7026f55b57386aaa1e844e281283214`; CUE nuevo 351 B, MD5
  `d2183a67202d1412c156821469890c4a`). Se eliminan de la raíz los ficheros con
  el nombre antiguo. `build_final_disc.py` y `verify_final_disc.py`
  actualizados.
- **22/12/2026** — **`POINT` -> `GOALS`**: etiqueta de resultado de partido en
  la piscina alta de SSTART (`0x1A51E`, `マ POINT マ` -> `マ GOALS マ`, mismo
  tamaño 9 B; reempaquetada en `SSTART_stage 0x1A49C` y espejo `COMSEL_stage
  0x449C`), y comentario de penalti rec 362 `GRABBED 1 POINT!` ->
  `GRABBED 1 GOAL!`. Disco final: `Captain Tsubasa (English).cue` (339 B, MD5
  `cdd2feaa6413401e3d9fe866fe23655b`) + Track 1 (MD5
  `a7026f55b57386aaa1e844e281283214`). Build anterior archivado como
  `old/Captain Tsubasa (English 2026-12-21d)` (Track 1 `8bf7bd36…`, CUE
  `e1abfe96…`). Guardas en `comsel_verify_stage.py` y `guion_verify_stage.py`.
- **21/12/2026 (cierre, revisión final)** — **Disco final**:
  `Captain Tsubasa (English).cue` (339 B, MD5
  `cdd2feaa6413401e3d9fe866fe23655b`) + Track 1 (MD5
  `8bf7bd36d986f607be35b3ddec6404c2`). 1) **Fondos dañados de tabla 2**: los
  glifos de título/diálogo (USUAL2 original) son relleno E + sombra F sobre
  tablero D/0; el build anterior apuntaba tabla 2 a los tiles planos de tabla 1
  y pintaba recuadros azules sobre fondos tramados. Ahora tabla 1 usa
  `USUAL0 0x1D0..0x1D7` (planos) y tabla 2 `USUAL0 0x1D8..0x1DF` (D/0+E+F).
  2) **Z y W rediseñadas** (Z legible, W de 3 trazos con dos vértices).
  3) **Comentarios de defensa**: `{DA}/{D6} NOW` -> `{DA}/{D6} CAME`;
  `TO {D1} / {DA} GOT` -> `TO {D1} / {DA} CAME!`; `{DB} BOXED / HIM IN!`;
  `TO {D1} / {DA} AND / {DB} CAME`; `BOXED IN BY {E1}!`; `{DC} {DD} TOO`.
  4) **Entradas**: `EAT!`/`EAT IT!` -> `TAKE!` / `YAH!` / `TAKE THIS!`.
  5) **Botón verde**: `THR` -> `THRU` (`819dc8`). Build anterior archivado como
  `old/Captain Tsubasa (English 2026-12-21c)` (Track 1 `3e025637…`, CUE
  `427f7966…`). Detalle y guardas en `docs/REGRESIONES.md` (R4–R6).
- **21/12/2026 (cierre)** — **Regresiones corregidas**: `Captain Tsubasa
  (English).cue` (339 B, MD5 `cdd2feaa6413401e3d9fe866fe23655b`) + Track 1 (MD5
  `3e0256370ae3fa87ddcde7cdfb56ec18`). 1) **Pantalla negra tras robar un
  balón**: el parche FOE pisaba con NOP el RTS compartido de rel `0x222A`
  (SSTART `0x1822A`); restaurado `4E75` y guardas en verificadores. 2) **Q/Z
  corruptos**: glifos movidos de `0x80..0x83`/USUAL2 `0x12C..0x12F` (zonas
  sobrescritas en runtime por COMSEL/MT_FACE) a `0x1D0..0x1D3` de
  USUAL0/MSTART; `I` centrada en `0x1D4/0x1D5` (arregla `MEET ING`); ambas
  tablas apuntan a `0xE1D0..0xE1D5`. 3) **Textos**: `PAS` -> `PASS` (rec 346,
  sin D0 inicial) y `BLK` -> `BLOCK` (`bd9fab7c`, reubicada). Build anterior
  archivado como `old/Captain Tsubasa (English 2026-12-21b)` (Track 1
  `07f6f299…`, CUE `ae0fb72f…`). Detalle en `docs/REGRESIONES.md`.
- **21/12/2026 (continuación)** — **Logo redibujado de ROSTER insertado y disco
  final reconstruido y verificado offline**: `Captain Tsubasa (English).cue`
  (339 B, MD5 `cdd2feaa6413401e3d9fe866fe23655b`) + Track 1 (MD5
  `3e0256370ae3fa87ddcde7cdfb56ec18`) + Track 2/3 `English` (`ce8ec0d0…`,
  `8bb95c94…`). Nuevo `MT_FACE_stage.chr` (`903608f8…`: 54 tiles en
  `0x9500..0x9BC0`: logo `南葛` 80×24 px 10×3 en VRAM 0x7C8..0x7E5 + subtítulo
  `CAPTAIN TSUBASA` 95×11 en 0x7E6..0x7FD) y COMSEL (`b53054d1…`: rutinas
  nuevas en `0x2D700` paleta 13 entradas con gris `0x0888` y `0x2D740`
  nametable; llamadas `0x2AEB6`/`0x2AEDA` reapuntadas; rutinas viejas
  intactas). 14 ficheros ISO parcheados (2.137 sectores, 214 con cambio);
  `roster_logo_verify.py` OK (render == mockup 0 px). Build anterior archivado
  como `old/Captain Tsubasa (English 2026-12-21)` (Track 1 `84f80e67…`, CUE
  `092a9f69…`). Mockups: `docs/mockups/roster_logo_mockup_final*.png`.
- **21/12/2026** — **Arte SHOT_BG integrado y disco final reconstruido y
  verificado offline**: `Captain Tsubasa (English).cue` (339 B, MD5
  `cdd2feaa6413401e3d9fe866fe23655b`) + Track 1 (MD5
  `84f80e67c754f8f2382033a48d16ea2c`) + Track 2/3 `English` (copias del audio
  japonés: `ce8ec0d0…` y `8bb95c94…`). SHOT_BG (`b44ff631…`) añade subtítulos
  `CAPTAIN TSUBASA` 95×11 en los bloques 2–7 y 36, `2P Battle Mode` en el
  bloque 10 y `KOJIRO HYUGA` vertical en el bloque 37 (camisetas de 6/7
  intactas), además de lo ya integrado (precargas k0..8 y state8). ROSTER
  investigado (tiles en `MT_FACE.CHR` `0x9500..0x9B00`, rutina `0x2C28A`) pero
  sin cambios en ese build (superado por la continuación del 21/12, que inserta
  el logo redibujado). Build raíz anterior archivado como
  `old/Captain Tsubasa (English 2026-12-20b)` (Track 1 `8d87dd41…`, CUE
  `ce96471e…`). Ver `SESION_2026-12-20.md`, `ARTE_PENDIENTE_2026-12-20.md` y
  `PROGRESS.md`.
- **20/12/2026 (continuación)** — **Disco final corregido y verificado offline**
  tras probar el usuario el build anterior: `Captain Tsubasa (English).cue` (MD5
  `1a0329882fe29a05cb821507b669cc41`) + Track 1 (MD5
  `8d87dd41f58ab9f9566f6e3bda6f8cf8`). Correcciones: Q/Z de tabla 2 movidas a
  USUAL2 `0xaa/0xab/0xac/0xe1` (antes `0x12c..0x12f` fuera del banco cargado);
  glifo `/` evitado (`PRESS-CNTR`, `HI-LOW`); 59 pistas únicas de 16 celdas
  acortadas a ≤15; burbujas con F1 x=13 restaurado y 13 líneas acortadas; HUD
  `PASS` y técnica +1 celda (`#$C`, `TAKAHA BLOCK 85`); subtítulo
  `CAPTAIN TSUBASA` aprobado en la pantalla collage/state8 (x132..251, y208..223).
  El build 20/12 previo se archiva como `old/Captain Tsubasa (English 2026-12-20)`
  (Track 1 `b353c8e4…`, CUE `71d24f89…`). Ver `SESION_2026-12-20.md`,
  `COLLAGE_STATE8_EN.md` y `PROGRESS.md`.
- **20/12/2026** — **Mockup de precarga aprobado e integrado; disco final
  reconstruido y verificado offline**: `Captain Tsubasa (English).cue` (MD5
  `1a0329882fe29a05cb821507b669cc41`) + Track 1 (MD5
  `b353c8e4b38013e615fcd9e80b863b70`). Integra 13 staging: Q/Z, HUD/resultado,
  guion, fuentes USUAL/MSTART y las 9 pantallas de precarga en inglés con subtítulo
  `CAPTAIN TSUBASA` estilo intro (`letras_v2`, 120×16) y logo de k0/k1 alineado
  8 px más arriba. Mockup guardado en `docs/mockups/preload_screens_english_mockup*.png`
  y documentado en `PRECARGA_EN.md`. El disco del 18/12 se archiva en `old/`.
  Pendiente de probar en emulador y publicar. Detalle en `SESION_2026-12-20.md`.
- **19/12/2026** — **Correcciones offline en staging**: Q/Z en tablas
  1/2 y `USUAL0/1/2`; resultado `前半`/`後半`/`9分` -> `1H`/`2H`/`9'` y sufijos
  `くん`/`さん` -> espacio; HUD `TIGER TACKLE` corregido (técnica `TIGER`, acciones ≤7,
  técnica +1 celda con parche `0x229F6`) y combos E2/E3 con espacio (`FIERCE TACKLE`,
  `SHARP BLOCK`, `GOOD P CUT`); pistas COMSEL ≤16 celdas; guion comentarios `F1 x=11`;
  precarga `SHOT_BG` en staging provisional (`LOADING...`/`NOW LOADING!` + subtítulo
  `CAPTAIN TSUBASA`) — **rehacer sobre la base `fc24fb97…` antes de inyectar** para no
  perder título/copyright en inglés, y **rehacer el subtítulo con el estilo exacto de
  `obs/title_v54/mockup_title_push_style_2x.png`** (no el 5×7 negro liso rechazado
  por el usuario). El disco de la raíz sigue siendo el del 18/12.
  Detalle en `SESION_2026-12-19.md` y `obs/pre_match/preload_en_NOTES.md`.
- **18/12/2026** — **Disco final construido y verificado offline**:
  `Captain Tsubasa (English).cue` + Track 1 (MD5 Track 1
  `88cff9d6f97f756990bf2363b6093b4a`, CUE
  `1a0329882fe29a05cb821507b669cc41`). Integra menús, nombres, guion y créditos
  del outro sobre `Save Select 2` (archivado en `old/`); `SCEN42` intacto.
  Pendiente de probar en emulador y publicar. Ver `SESION_2026-12-18.md` y
  `OUTRO_42_EN.md`.
- **17/12/2026** — Staging completo verificado offline (sin construir disco):
  menús SSTART/COMSEL, nombres ALL_PSD, guion ALL_DATA/ALL_DAT2 y créditos del
  outro (CNM bloques 66/67/68 + KANJI/KANJI2 + parche OP19 de SSTART a 8 px).
  Arte de fondo `SCEN42` intacto. Detalle en `SESION_2026-12-17.md` y
  `OUTRO_42_EN.md`.
- **13/12/2026** — Organización de discos: raíz con el original, la base v53 y
  los tests; el resto archivado en `old/` con el índice
  `docs/DISCOS_ARCHIVO.csv`.
- **13/12/2026** — Pantalla 原作: AUTHOR/YOICHI/TAKAHASHI en fuente condensada
  3×9, T y A separadas y mancha central eliminada.
  `Captain Tsubasa (Gensaku T-A Gap on v53).cue`; SCEN
  `8fd8ad3342a86fa0b72ff9602b575bf7`; Track 1
  `5cad1a920cbbf9b07ee493146965e667`. Los contornos exteriores quedan
  pendientes de la ventana de 32 px del motor.
- **13/12/2026** — Tarjetas verticales de Hyuga y Wakabayashi: actores
  verificados en los glifos japoneses (日向小次郎/堀秀行 y 若林源三/飛田展男),
  sondas de celdas A–P/A–T y layout de párrafo. Nombres y actores completos:
  `Captain Tsubasa (Intro Cards Final on v53).cue`; SCEN
  `2d1791a57ae87edab7ac72df7eaafe8d`; Track 1
  `c19bee282c6ad801ed1065ad7376b01f`. La N final es de 3 px con el palo
  derecho recto (se lee como H; decisión del usuario). Cargado en el emulador;
  pendiente el veredicto de las tarjetas.
- **13/12/2026** — PUSH START BUTTON: única pantalla pendiente de la intro. El
  texto ya es inglés original; el logo sigue en japonés. Quick save del usuario
  sobre el disco final (20:33) y captura del framebuffer en
  `mockups/push_start_current.png`. Analizado el state: paleta localizada
  (`mockups/push_start_palette.png`), pero sin VRAM/plano utilizables; para
  editar el arte hace falta volcado de VRAM o trazar el código. Juego y outro:
  pendientes.
- **07/12/2026** — v27 **fallida y archivada**: el `原作` no sigue el orden
  esperado; la prueba A/B/C mostró que la celda 0 se dibuja encima de `原作`,
  así que el reparto celdas→pantalla es distinto y el texto sale descolocado.
  Se revierte a v25 como base buena.
- **07/12/2026** — v26 **fallida y archivada**: una letra por celda (8×16) en el
  `原作`; el motor empareja celdas y lo deforma. Se descarta.
- **07/12/2026** — v25: Ed Warner (portero del Toho) `WAKASHIMAZU` / `(N. TOBITA)`
  en `SCEN00` (`0x5F520`, 8+8 celdas; tarjeta horizontal). 790 bytes cambiados,
  0 fuera de rango. MD5 del Track 1: `67cecb430dcf25a713e6aa7c9e85c2f9`.
- **07/12/2026** — v24: Patty (`S. NAKAZAWA` / `(C. SAKAMOTO)`) inyectada en
  `SCEN00` (`0x60D20`, 8+8 celdas); 758 bytes cambiados, 0 fuera de rango.
  MD5 del Track 1: `8d99e65cbf17b1d9a3c2a774f5cb20f7`.
- **07/12/2026** — v23: Bruce (`RYO ISHIZAKI` / `(Y. MARUYAMA)`) inyectado en
  `SCEN00` (`0x2D7E0`, 8+8 celdas); sirve para la tarjeta del campo y la del
  balón (mismo bloque). 758 bytes cambiados, 0 fuera de rango.
  MD5 del Track 1: `583e8417023ad3fa8f58037859f828eb`.
- **07/12/2026** — v22: Julian Ross (`JUN MISUGI` / `(MIZOGUCHI)`) y
  Philip Callahan (`H. MATSUYAMA` / `(MIE SUZUKI)`) inyectados en `SCEN00`
  (`0x5ED20` y `0x5F120`); 1.403 bytes cambiados, 0 fuera de rango.
  MD5 del Track 1: `9e36f0c7c72e572df203fc1fb7cd4e28`.
- **07/12/2026** — v21: Roberto Hongo (`ROBERTO HONGO` / `(H. TANAKA)`),
  filas 12 + 8 celdas, tinta `0xE/0xF`. Verificado en pantalla.
  MD5 del Track 1: `a27c258a124e88ba9df629c39265a81e`.
- **06/12/2026** — v20: Katagiri y Mikami; verificado en pantalla.
  MD5 del Track 1: `328857f226e56504ebc25237146c9232`.
- **06/12/2026** — v19: Tsubasa y Misaki con la fuente fina simétrica.
- **03/12/2026** — Copyright v13c: tilemap real, texto a ancho completo,
  © intacto, sin restos de japonés ni tiles corruptos.
  MD5 del Track 1: `fd9cad23506cf91416db4aeacb36c7c4`.
