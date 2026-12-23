# Registro de regresiones y guardas (para que no vuelvan a ocurrir)

Documento de referencia obligada antes de tocar código/tablas/tiles del parche.
Cada regresión incluye causa raíz VERIFIED, síntoma, corrección y **guarda
automática** en los verificadores.

---

## R1 — Pantalla negra con música tras robar un balón (build 21/12, `07f6f299…`)

- **Síntoma**: al robar un balón en un partido la pantalla se queda en negro
  (VDP sin imagen) mientras la música CD sigue sonando; el juego no responde.
- **Causa raíz (VERIFIED)**: el parche de texto `??` -> `FOE` del HUD
  (`fix_fonts_result_patch.py` / `comsel_banks_patch.py`) sustituía 38 bytes en
  rel `0x2206..0x222B` de los 5 bloques de COMSEL y del espejo en SSTART
  (`0x18206..0x1822B`). El código nuevo se escribió como
  `… 201f defc0004 4e75 4e71 4e71 4e71`: el último word (`4E71`, rel `0x222A`)
  **pisó el `RTS` compartido** (`4E75`) al que saltan las ramas `bcs.w`/`bcc.w`
  de rel `0x21E8` y `0x21F4` (rutina de rangos en `0x21DA`). Al cumplirse la
  condición de salida temprana, esas ramas caían en los NOPs y seguían en la
  rutina siguiente (`rel 0x222C: bsr 0x2238; move.w $6(a2,d0.w),d5;
  bra 0x29142`), con pila/registros corruptos -> cuelgue del juego. La
  condición se da en partido tras robos/acciones con ciertos valores.
- **Corrección**: el último word vuelve a ser `4E75` (RTS compartido intacto).
  El cuerpo nuevo ocupa rel `0x2206..0x2225` (`rts` en `0x2224`), relleno de 2
  NOPs en `0x2226..0x2229` y `4E75` original en `0x222A`.
  Cadena correcta (38 B):
  `dafc0002 2f00 7a10 6100fd58 7a19 6100fd52 7a0f 6100fd4c 201f defc0004 4e75 4e71 4e71 4e75`.
- **Guarda automática**: `tools/fix_fonts_verify.py` y
  `tools/comsel_verify_stage.py` comprueban en los 5 bloques COMSEL y en
  SSTART que:
  1. rel `0x222A..0x222B` == `4E75` (RTS compartido presente),
  2. las ramas de rel `0x21E8` (`0x65`) y `0x21F4` (`0x64`) apuntan a `0x222A`,
  3. los bytes nuevos del bloque FOE son exactamente la cadena de arriba.
- **Builds afectados**: `old/Captain Tsubasa (English 2026-12-21b)` (Track 1
  `07f6f2999da1f50f99553ca9c644adcb`). Corregido en el build del 21/12 con
  Track 1 `3e0256370ae3fa87ddcde7cdfb56ec18`.

---

## R2 — Caracteres Q/Z corruptos (y `MEET ING` con hueco) (builds 20–21/12)

- **Síntoma**: la letra Z (y Q si aparecía) se veía como basura de colores
  distinta en cada pantalla: rayas verdes en ROSTER (`ISHIZA`, `NAKAZA`),
  barras verticales en MEETING (`IZAWA`), bloque negro en el HUD de partido,
  barras melocotón/verde en el diálogo (`MIZUTA`).
- **Causa raíz (VERIFIED)**: los glifos Q/Z se habían puesto en tiles de VRAM
  que el juego **sobrescribe en runtime**:
  - intento 1: tiles `0x70..0x73` de USUAL0 -> los pisa el buffer `$BA000`
    (16 tiles -> VRAM `0x70..0x7F`),
  - intento 2: tiles `0x80..0x83` de USUAL0 -> los pisa el buffer `$BA400`
    (32 tiles -> VRAM `0x80..0x9F`),
  - intento 3: tiles `0x12C..0x12F` de USUAL2 -> van a VRAM `0x32C..0x32F`,
    dentro de `0x320..0x51F`, que pisa la carga de `MT_FACE.CHR`
    (chunk 0 -> VRAM `0x6400`, tile `0x320`).
  En las pantallas COMSEL los buffers dinámicos se suben a:
  `$BA000`->`0x70..0x7F`, `$BA400`->`0x80..0x9F`, `$BBC00`->`0xA0..0xB1`,
  `$B9800`->`0xC0..0xF7`, `$B8000`->`0x100..0x18F`. Verificado con volcado real
  de VRAM (diag 21/12): tile `0x82/0x83` = `0000fffd…` (rayas), mientras
  `0x1D0/0x1D1` seguían siendo glifos de fuente intactos.
- **Corrección (revisada 21/12 cierre)**: Q/Z/I/W se colocan en tiles de
  **USUAL0/MSTART** (zona `0x190..0x1FF`, cargada al arranque y nunca
  sobrescrita):
  - **tabla 1** (menús, tinta plana E sobre fondo D): Q `0x1D0/0x1D1`,
    Z `0x1D2/0x1D3`, I `0x1D4/0x1D5`, W `0x1D6/0x1D7`
    (`SSTART 0xF00` + copia `MSTART 0x5ED8` -> words `0xE1D0..0xE1D7`);
  - **tabla 2** (diálogo/título, estilo contorno): Q `0x1D8/0x1D9`,
    Z `0x1DA/0x1DB`, I `0x1DC/0x1DD`, W `0x1DE/0x1DF` (`SSTART 0x1DC80` ->
    words `0xE1D8..0xE1DF`), con el estilo propio de la tabla 2: fondo de
    tablero D/0, relleno E y sombra F a izquierda/abajo (ver R4).
  USUAL0 `0x80..0x83` y USUAL2 `0x12C..0x12F` se restauran a cero.
  La `I` de tabla 1 usa glifo centrado (`0x1D4/0x1D5`, serif cols 2..5, asta
  cols 3..4) para que `MEETING`/`ISHIZA` no parezcan tener un espacio.
  Los tiles `0x1D8..0x1DF` pisan kana de tabla 1 (`0x4b..0x50`, `0x9c`) que no
  usa ningún texto inglés (verificado en COMSEL/guion/PSD y menús traducidos).
- **Guarda automática**: `tools/fix_fonts_verify.py` comprueba:
  - `USUAL0`/MSTART `0x80..0x83` == 0, `USUAL2` `0x12C..0x12F` == 0,
  - tiles `0x1D0..0x1DF` presentes en USUAL0 y copia identica en MSTART,
  - entradas exactas de tabla 1 (`0x13/0x1B/0x24/0x21` -> `0xE1D4..0xE1D7`) y
    tabla 2 (`-> 0xE1DC/0xE1DD`, `0xE1D8/0xE1D9`, `0xE1DA/0xE1DB`,
    `0xE1DE/0xE1DF`),
  - misma mascara de relleno Q/Z/I/W en ambas tablas; I con bbox x 2..5, y 5..14,
  - los 8 tiles de tabla 2 `0x1D8..0x1DF` son exactamente la conversión
    esperada a estilo tabla 2 (fondo D/0, relleno E, sombra F),
  - `USUAL2` `0xAA/AB/AC/E1` identicos al original (arte UI, regresion 181232).
- **Builds afectados**: `2026-12-20b`, `2026-12-21`, `2026-12-21b`,
  `2026-12-21c`.

---

## R3 — `PAS` en vez de `PASS` y `BLK` en vez de `BLOCK` (regresiones de texto)

- **`PAS`**: el comentario de partido nº 1247 (registro 346 de ALL_DATA,
  `FE D0 パス! FF`, 6 bytes) se había traducido como `PAS` (3 letras) porque con
  el `D0` inicial solo caben 3 bytes. Corregido: se omite la línea 0 vacía
  (sin `D0`) y `PASS` (4 bytes) ocupa la línea 0 -> `FE 1A 0B 1D 1D FF` (6 B
  exactos). `tools/guion_patch.py` tiene un fallback general
  (`drop_leading_empty`) cuando una línea 0 vacía impide que quepa la
  traducción; `tools/guion_verify_stage.py` verifica este caso como excepción
  documentada (mismo tamaño de registro, resto de controles identicos).
- **`BLK`**: la entrada `bd9fab7c` (ブロック) de `comsel_ui_en_final.json` estaba
  como `BLK`; corregida a `BLOCK`. No cabe in-place (5->6 B) y
  `comsel_banks_patch.py` la reubica en el tail pad en cero de cada bloque
  (rel 0x4763/0x4505/0x4743/0x4797) actualizando las referencias del script.
  `comsel_verify_stage.py` comprueba `bd9fab7c -> BLOCK`.
- **`MEET ING`**: no era un espacio en la cadena (la cadena original ya es
  `MEETING`); era el glifo de la `I`, desplazado a la derecha en la fuente
  original. Resuelto con el glifo centrado de R2.

---

## R4 — Fondos de letras dañados en pantallas de fuente tabla 2 (build `3e025637…`, 21/12)

- **Síntoma**: en pantallas con fondo tramado (título/`ELEM PRELIMS` y
  `LEVEL UP HERE!`) aparecían recuadros azul marino sólidos detrás de las
  letras I/Z/Q/W (capturas 180436, 180721). En menús de fondo liso no se veía
  porque el recuadro coincidía con el color del panel.
- **Causa raíz (VERIFIED)**: las pantallas de título/diálogo usan la **tabla 2**
  (`SSTART 0x1DC80`), cuyos glifos originales (USUAL2) son de **dos colores**
  (relleno E blanco + sombra/contorno F negro) sobre fondo de **tablero D/0**
  (transparente/azul). El parche anterior había apuntado la tabla 2 a los
  mismos tiles planos de tabla 1 (`USUAL0 0x1D0..0x1D5`), que tienen fondo D
  sólido en todas las celdas y no tienen sombra F. Sobre fondo liso el D era
  invisible; sobre fondo tramado tapaba el patrón con un rectángulo azul.
- **Corrección**: la tabla 2 apunta ahora a tiles propios en
  `USUAL0 0x1D8..0x1DF` generados en estilo tabla 2: fondo de tablero D/0,
  relleno E en la máscara y sombra F a la izquierda y abajo (misma convención
  medida en los glifos originales de USUAL2). La tabla 1 mantiene sus tiles
  planos `0x1D0..0x1D7`.
- **Guarda automática**: `fix_fonts_verify.py` exige que las entradas de tabla 2
  para Q/Z/I/W apunten a `0x1D8..0x1DF` y que esos 8 tiles sean byte a byte la
  conversión esperada desde la máscara de tabla 1 (fondo D/0 + E + F).
  Mockup verificado en `obs/pre_match/mockup_levelup_fixed_compare.png` y
  `obs/pre_match/mockup_title_I_compare.png`.
- **Build afectado**: `2026-12-21c` (Track 1 `3e025637…`). Corregido en Track 1
  `8bf7bd36d986f607be35b3ddec6404c2`.

---

## R5 — Formas de Z y W poco legibles (build `3e025637…`, 21/12)

- **Síntoma**: la Z parecía un `2` y la W se veía como un bloque/V raro
  (capturas 174557, 180436, 174454).
- **Causa (VERIFIED)**: la Z nueva de `0x1D2/0x1D3` se había dibujado con
  remates abajo que la confundían con un `2`; la W de tabla 1 era el glifo
  original del juego (tiles `0x00C/0x06F`), que tiene dos filas centrales
  macizas y se lee mal.
- **Corrección**: nuevas máscaras en `build/font_glyph_tiles.json` y
  `fix_fonts_result_patch.py`:
  - Z: barra superior `.######.`, diagonal escalonada de 2 px, barra inferior
    `.######.` (tiles tabla 1 `0x1D2/0x1D3`, tabla 2 `0x1DA/0x1DB`);
  - W: glifo de 7 px con tres trazos verticales y dos vértices inferiores
    (`.##...##` / `.##.#.##` / `.###.###` / `..##.##.` / `..#...#.`)
    (tiles tabla 1 `0x1D6/0x1D7`, tabla 2 `0x1DE/0x1DF`).
  Mockups en `obs/pre_match/mockup_levelup_ZW_compare.png` (forma) y
  `obs/pre_match/mockup_levelup_fixed_compare.png` (forma + fondo).
- **Guarda**: `fix_fonts_verify.py` valida máscara única en ambas tablas y los
  tiles exactos; `guion_verify_stage.py` no aplica (fuentes).

---

## R6 — Traducciones sin sentido/incompletas en acciones de defensa y entrada (21/12)

- **Síntomas (capturas 175619, 180932, 181108)**:
  - `NAKANO NOW` / `YAMADA NOW` -> borrador `{DA} NOW` / `{D6} NOW`;
  - `TO NAKANO / MISAKI GOT` y `TO AKEMA / TSUBA GOT` -> `{Dx} GOT`;
  - `EAT!` / `EAT IT!` al hacer una entrada (くらえ! = "¡toma esto!").
- **Causa (VERIFIED)**: los registros de comentario de ALL_DATA tienen tamaño
  fijo y poco hueco (p. ej. rec 101/102/191/192 = 15 B: solo caben 6 B de texto
  con token incluido; rec 106/193 = 21 B: 11 B; rec 107 = 26 B: 15 B). El
  borrador anterior abrevió a `NOW`/`GOT`/`EAT!` para caber, perdiendo sentido.
- **Corrección (respetando bytes y tokens por línea)**:
  - `{DA}/{D6}が きた!` -> `{DA} CAME` / `{D6} CAME` (6 B exactos);
  - `{D1}に` + `{DA}が ついた!` -> `TO {D1}` / `{DA} CAME!` (11 B);
  - `{D1}に` + `{DA}と` + `{DB}が ついた!` -> `TO {D1}` / `{DA} AND` /
    `{DB} CAME` (15 B);
  - `{DB}に` + `とりかこまれた!` -> `{DB} BOXED` / `HIM IN!` (14 B + token
    `{DA}` de la línea 0);
  - `{DC}たち` -> `{DC} AND CO`; `{DC} {DD}たち` -> `{DC} {DD} TOO`
    (17 columnas máx. renderizadas); `{E1}にんに/が かこまれた/かこんだ` ->
    `BOXED IN BY {E1}!` donde el presupuesto lo permite (rec 105);
  - `くらえ!` -> `TAKE!` (rec 199/215/250), `YAH!` (rec 213, solo caben 4 B),
    `TAKE THIS!` (rec 251); rec 250 ya decía `TAKE!`.
- **Guarda automática**: `guion_verify_stage.py` comprueba el texto exacto
  reconstruido de los registros 101-107, 191-193, 199, 213, 215, 250 y 251.
  `comsel_verify_stage.py` comprueba `819dc8 -> THRU` (botón verde del menú de
  partido: antes `THR`, ahora `THRU` como las demás opciones de 4 letras).
- **Build afectado**: `2026-12-21c`. Corregido en Track 1
  `8bf7bd36d986f607be35b3ddec6404c2`.

---

## R7 — `POINT` en la etiqueta de resultado de partido (build `8bf7bd36…`, 21/12 final)

- **Síntoma**: al final del partido aparecía la palabra `POINT` en la pantalla
  de resultados; la traducción correcta en fútbol es `GOALS`.
- **Causa (VERIFIED)**: la cadena original de la piscina alta de SSTART
  (`0x1A51E`, 9 B: `93 00 1a 19 13 18 1e 00 93`, `マ POINT マ`) estaba en
  `KEEP_TEXT` de `tools/menu_high_en.py` y se dejaba intacta; se referencia en
  las pantallas 65, 124 y 126 (resultado/horas de partido). Además el
  comentario de penalti rec 362 (línea 1270) decía `GRABBED 1 POINT!`
  (`1てん もぎとった〜!!`).
- **Corrección**: `HIGH_SPEC_EN["93001a1913181e0093"] = "{93} GOALS {93}"`
  (mismo tamaño 9 B, 5 letras; `menu_build_stage.py` lo reempaqueta en
  `SSTART_stage 0x1A49C` y espejo `COMSEL_stage 0x449C`); comentario rec 362
  pasa a `GRABBED 1 GOAL!`.
- **Guarda automática**: `comsel_verify_stage.py` exige
  `93 00 11 19 0b 16 1d 00 93` (`マ GOALS マ`) en SSTART `0x1A49C` y COMSEL
  `0x449C`, y que no quede la secuencia de `POINT`; `guion_verify_stage.py`
  exige rec 362 = `{D1}` / `PENALTY!` / `GRABBED 1 GOAL!`.
- **Build afectado**: `old/Captain Tsubasa (English 2026-12-21d)` (Track 1
  `8bf7bd36…`). Corregido en Track 1 `a7026f55b57386aaa1e844e281283214`.

---

## R8 — Vídeo del outro roto desde el cheat de galería: basura a partir del glifo 32 (22/12, corregido 23/12)

- **Síntoma (captura del usuario 22/12 17:27 y volcado `obs/diag/outro_20261222_173249_*`)**:
  la página `VOICE CAST / YOKO KOGAI / HIDEYUKI / TANAKA / KOICHI / HASHIMOTO /
  HIROTAKA / SUZUOKI` muestra bien las 3 primeras líneas y `TANA`, y desde la
  `K` de `TANAKA` (glifo 32 de la llamada OP19) aparecen bloques de tiles
  basura; el resto de páginas del outro con >32 glifos también se corrompen.
- **Causa raíz (VERIFIED con volcado VRAM/CRAM + savestate del emulador)**:
  - `SSTART` `OP19` (runtime `$1DA50`, fichero `0xDAA50`) construye cada
    llamada con hasta **64 glifos**: copia 128 B/glifo a WordRAM `$BC000`
    (main `$23C000`) y escribe en el tilemap de texto entradas de tile
    `$E700+4g` (`g=0..63` → tiles VRAM `0x700..0x7FF`). El tilemap del frame
    `s0001` referencia 74 celdas en tiles `>=0x780` (glifos 32..63).
  - El único `bset.b #4,$FF8021` de `SSTART` es el del handler `OP19`; en
    `MSTART`, la rutina `$FF1A90` (fichero `0x5B90`) ejecuta el descriptor
    `$FF1AAA` (fichero `0x5BAA`): DMA de **`0x1000` B** desde `$23C000` a VRAM
    `0xE000`.
  - En `s0001`: WordRAM `$BC000` contiene los 64 glifos completos (`0x2000` B),
    pero VRAM `0xE000..0xEFFF` solo contiene los **32 primeros**;
    `0xF000..0xFFFF` (tiles `0x780..0x7FF`) conserva basura vieja. Las
    llamadas japonesas originales nunca pasan de 32 glifos (barrido de los 69
    bloques de `CNM_ALL.BIN`), por eso el fallo no se veía en japonés.
- **Intento descartado (22/12, build `5659d74f…`, archivado como `English 1.0 outro-fail 2026-12-22`)**:
  ampliar el descriptor `MSTART` `0x5BAA` de `0x1000` a `0x2000` B (`94 08` →
  `94 10`) y ajustar bloque 68 `0x02FE` a 63 glifos. En EmuHawk la primera
  página se dibuja bien pero el juego se cuelga: el volcado
  `obs/diag/outro_20261222_181322_*` muestra la tarea CNM suspendida dentro de
  `OP19` (`$1E246=0x700F2`) y el scheduler Sub esperando el handshake del
  Main (`$1016C/$10174`, bit1 de `$FF8003`); el descriptor de 8 KB se ejecuta
  repetidamente mientras el bit4 de estado Sub sigue puesto, saturando el ISR.
  **No volver a ampliar ese DMA en el ISR.**
- **Corrección final (23/12, VERIFIED offline con mini-emulación 68k)**:
  - `MSTART` queda con el descriptor original (`94 08`, DMA `0x1000` B = 32
    glifos).
  - Se sustituye la entrada del handler `OP19` en `SSTART` (fichero `0xDA50`,
    runtime `$1DA50`) por `JMP $13F50` y se añade un handler nuevo en zona
    cero libre de `SSTART` (fichero `0x3F50`, 230 B; tabla de 256 B en runtime
    `$14100`): **deduplica glifos por código dentro de cada llamada**. Cada
    glifo único ocupa un slot (`0xE700+4*slot`, buffer `$BC000+slot*128`);
    las apariciones repetidas reutilizan el mismo tile base. El strip sigue
    siendo de 32 slots (`0x1000` B) y el DMA original no cambia; no se toca el
    handshake Sub/Main.
  - `tools/outro42_patch.py` aplica el handler (constantes `OP19_DEDUP_*`),
    mantiene el layout completo de bloque 68 `0x02FE` (75 apariciones, 22
    glifos únicos; vuelve `ASSISTANCE` y `CO., LTD.`) y restaura `MSTART`.
  - Máximo de glifos únicos por llamada en las 49 llamadas: **22** (≤32).
    Simulación de las 49 llamadas con el código 68k real (intérprete mínimo):
    buffer/tilemap/script pointer/flags correctos en todas.
- **Evidencia**: `tools/outro42_dedup_verify.py` (intérprete de prueba),
  `obs/outro42_en_final/` regenerado, `obs/diag/outro_20261222_173249_*`.
- **Guarda automática**: `tools/outro42_verify_stage.py` valida el JMP de
  `0xDA50`, el código y zona libre de `SSTART`, el descriptor original
  `MSTART 0x5BAA` (`94 08`), `<=32` glifos únicos por llamada y los MD5
  nuevos (`SSTART_stage aa2d463a…`, `CNM_ALL_stage a509e657…`,
  `MSTART_stage c07d136f…`); `fix_fonts_verify.py` y `roster_logo_verify.py`
  actualizados al MD5 nuevo de `SSTART_stage`.
- **Build corregido**: Track 1 `00049706713634e7b008ef025082723d` (CUE
  `d2183a67202d1412c156821469890c4a`, `English 1.0`); archivo del intento
  fallido: `old/Captain Tsubasa (English 1.0 outro-fail 2026-12-22)` (Track 1
  `5659d74f…`, CUE `41f9ea7f…`).
- **Confirmación EmuHawk (23/12/2026)**: el usuario probó el build
  `00049706713634e7b008ef025082723d` y confirmó que **el outro ya funciona
  perfecto** desde el cheat de galería. Queda pendiente la prueba en hardware
  real tras grabar el CUE/BIN corregido.

---

## R9 — Fallo solo en hardware real (segundo partido) por EDC/ECC inválidos en sectores parcheados (23/12)

- **Síntoma (hardware real, fotos `Downloads/5861867285545423293.jpg` y
  `...306.jpg`)**: el build `English 1.0` con el outro roto (Track 1
  `a7026f55…`/`5659d74f…`) no pasa de la primera parte del segundo partido en
  consola real; en EmuHawk no ocurre. Pendiente confirmar si además hay
  problema de grabación/lente.
- **Causa raíz VERIFIED (offline)**: `tools/build_final_disc.py` copiaba sólo
  los 2048 B de user data de los sectores MODE1/2352 y conservaba EDC/ECC del
  sector base. Los 213/215 sectores reemplazados tenían **EDC y ECC
  inválidos**; además la base `Save Select 2` ya arrastraba **107 sectores**
  con EDC/ECC inválidos (COMSEL/SSTART/SCEN00/SHOT_BG etc.). El Track 1
  japonés original tiene 0 sectores inválidos. Los emuladores ignoran ECC;
  una unidad CD real puede marcar esos sectores como erróneos/Uncorrectable,
  explicando fallos exclusivos de hardware.
- **Corrección**: `tools/cd_ecc.py` (EDC CRC-32 poly 0xD8018001 + ECC P/Q
  Mode 1, verificado contra el Track 1 japonés original) y
  `tools/build_final_disc.py` recalculan EDC/ECC de **todos** los sectores
  Mode 1 del disco que difieren del Track 1 japonés original (no sólo los 14
  ficheros de staging). Nuevo build: 215 sectores de datos cambiados, 320
  sectores con EDC/ECC recalculado; los 320 sectores cambiados vs original
  son válidos (barrido completo del Track 1: 0 sectores inválidos).
- **Guarda automática**: `tools/verify_final_disc.py` exige
  `sector_ecc_valid()` en todos los sectores del disco que difieren del Track 1
  japonés original (`sectores EDC/ECC OK: 320`) y el nuevo MD5 Track 1
  `00049706713634e7b008ef025082723d`.
- **Build afectado**: todos los builds anteriores (incluido `English 1.0
  pre-outro` `a7026f55…` y el intento `outro-fail` `5659d74f…`). Corregido en
  Track 1 `00049706713634e7b008ef025082723d`.
- **Estado hardware real (23/12/2026)**: pendiente de confirmación por el
  usuario tras grabar el CUE/BIN corregido; en EmuHawk el juego y el outro
  están confirmados. La versión v1.0 se publica con los EDC/ECC validados
  offline (320 sectores Mode 1) y se documenta la prueba en hardware como
  pendiente.

---

## Normas derivadas (obligatorias)

1. **Nunca pisar bytes compartidos**: antes de reescribir código, comprobar si
   algún branch de fuera salta dentro del rango parcheado y si el último byte
   del rango es un `RTS`/etiqueta compartida. Los verificadores deben
   comprobar los destinos de branch, no solo los bytes nuevos.
2. **Nada de glifos/tiles en zonas dinámicas**: los tiles VRAM `0x70..0x18F`
   y `0x320..0x51F` los sobrescriben COMSEL/MT_FACE en runtime. Zona segura
   para glifos de fuente: `0x190..0x1FF` de USUAL0/MSTART.
3. **Un cambio de fuente se verifica en las dos tablas** (SSTART `0xF00` +
   MSTART `0x5ED8`, y SSTART `0x1DC80`) y con la copia embebida de MSTART.
   **Tabla 1 y tabla 2 NO comparten estilo**: tabla 1 = tinta plana E sobre D
   (menús de fondo liso); tabla 2 = relleno E + sombra F sobre tablero D/0
   (título/diálogo con fondos tramados). No apuntar la tabla 2 a tiles planos.
4. **Los textos con límite de bytes se comprueban con el encoder real** (no a
   ojo): si no cabe, se documenta la excepción y se verifica en el verificador.
   En comentarios de partido, el presupuesto incluye los tokens (1 B) y los
   mandos F1/F3/F4 retenidos; los F0 sueltos se reciclan como relleno.
