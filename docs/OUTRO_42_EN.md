# Outro 42 — créditos traducidos al inglés (staging)

**Fecha:** 17/12/2026 (actualizado 23/12/2026)  
**Modelo de trabajo:** DeepSeek V4.1 Flash 1214  
**Alcance:** traducción de la capa de texto de los créditos finales (instrucciones `OP19` de `CNM_ALL.BIN`, bloques 66/67/68). **No se toca ningún dibujo de fondo** de `SCEN42.CHR` (brazo de Tsubasa, letrero `医務室`, periódico): quedan tal como en el original por indicación del usuario.

> Estado (23/12/2026): **staging y disco final `Captain Tsubasa (English 1.0)` corregidos y verificados offline**. Fix final R8: el handler `OP19` de `SSTART` se sustituye por uno **deduplicado** (`JMP 0xDA50`→`0x13F50`, tabla 256 B en `0x14100`) que reutiliza slots por código de glifo; caben hasta 32 glifos **únicos** (máx. real 22) en el strip de `0x1000` B que sube el DMA original de `MSTART` `0x5BAA` (`94 08`). Se descartó el intento de ampliar el DMA a `0x2000` B (build `5659d74f…`, colgaba el handshake Sub/Main; archivado en `old/Captain Tsubasa (English 1.0 outro-fail 2026-12-22)`). Ver §2.1 y `docs/REGRESIONES.md` R8/R9. No se ha tocado EmuHawk/procesos/discos cargados; la prueba en emulador/hardware real del fix queda pendiente por el usuario.

---

## 1. Qué se ha traducido

- Los bloques CNM del final son **66, 67 y 68** (`CNM_ALL.BIN`, base de bloque `0x4000`):
  - bloque 66 en `0x108000` — carga `SCEN42.CHR` + `KANJI.CHR` — **14 llamadas OP19**
  - bloque 67 en `0x10C000` — carga `SCEN42.CHR` + `KANJI2.CHR` — **17 llamadas OP19**
  - bloque 68 en `0x110000` — carga `SCEN42.CHR` + `KANJI2.CHR` — **18 llamadas OP19**
- Total: **49 llamadas OP19**, 152 runs japonesas originales transcritas y sustituidas por texto inglés.
- Los bloques 61/62/64/65 (`SCEN3D/3E/40/41`) se analizaron y no contienen créditos ni texto japonés que traducir; el único texto legible es `BREAK Time`, ya en inglés. No se tocan.
- `MSTART.BIN` no contiene texto traducible (es código residente + hoja de tiles de la fuente compartida). **No se parchea**: el descriptor `0x5BAA` (runtime `$FF1AAA`) conserva el DMA original de `0x1000` B (32 glifos) tras descartar el intento de `0x2000` B (§2.1).

Contenido traducido:

- Reparto de voces (16 actores, bloque 66).
- Cooperación: Arts Vision, Gen Co., Ltd., Sakumi Matsuda, Noriko Ajiro, Noriyoshi Matsuura, Mitsuyoshi Maruyama.
- Obra original: Captain Tsubasa / Original work: Yoichi Takahashi (`TAKA-` / `HASHI`).
- Staff completo de los bloques 67 y 68: SEGA MEGA CD / Captain Tsubasa All Staff, planificación in-game/out-game, gráficos y asistencia, programa, soporte de desarrollo, sonido, special thanks, empresas (Earthly Soft, Data Planning, T's Music, Arts Vision, Gen, SEGA Falcom, SEGA Enterprises), 1994.
- Mensajes finales: `THANK YOU FOR PLAYING!` y `SEE YOU IN THE NEXT GAME!`.
- `TECMO, LTD.` se conserva en inglés.

Las tablas completas de cada llamada (offset, payload nuevo y líneas) están en la §4; el detalle máquina-legible con códigos de glifo está en `obs/outro42_en_final/outro42_final_plan.json` y la fuente editable en `tools/outro42_patch.py` (`FINAL_LAYOUTS`). Los mockups fueron revisados y aprobados por el usuario el 18/12/2026.

---

## 2. Cómo se dibuja el texto: hallazgo y ajuste del motor

- `SCEN42.CHR` tiene 60 chunks en 5 grupos de 12 (paletas, tilemaps 64×36, metadatos, gráficos `g3`, gráficos extra `g4`). La ventana de texto es de 28×18 celdas (224×144 px) en `(16,32)–(239,175)`; los glifos son 16×16 4bpp con tinta `0xE` blanca y `0xF` negra (paleta 3).
- El handler `OP19` de `SSTART` está en runtime `$1DA50` (fichero `0xDAA50`). Copia cada glifo a 4 tiles del tilemap (TL, BL, TR, BR) y avanza el puntero de tilemap por glifo.
- **Ajuste aplicado en `build/SSTART_stage.bin`:** en el fichero, offset `0xDAA6`:
  - original: `58 4A` = `ADDQ.W #4,A2` (avance de 2 celdas = 16 px por glifo)
  - staging: `54 4A` = `ADDQ.W #2,A2` (avance de 1 celda = 8 px por glifo)
- Para que el avance de 8 px sea correcto, **todos los glifos nuevos se dibujan solo en la mitad izquierda de 8 px** (tiles TL/BL); los tiles TR/BR quedan a cero. Se asignan en slots libres verificados a cero de `KANJI.CHR` / `KANJI2.CHR`, sin tocar los glifos japoneses originales.
- Verificación estática: se desensamblaron los **69 bloques** de `CNM_ALL.BIN`; **solo los bloques 66/67/68 contienen `OP19`**. El ajuste no afecta a otros bloques CNM. Queda pendiente la prueba en emulador por el usuario.

### 2.1 Fix del vídeo roto del outro (22/12 intento descartado; 23/12 solución final)

- **Síntoma:** al reproducir el outro desde el cheat de galería, las primeras líneas de `VOICE CAST` se veían bien y a partir del **glifo 32** (`K` de `TANAKA`) aparecían bloques de tiles basura; en capturas del emulador el resto de páginas largas también salía corrupto.
- **Evidencia (volcado VRAM/CRAM/VSRAM + savestate `obs/diag/outro_20261222_173249_*`):**
  - `SSTART` `OP19` (`$1DA50`, fichero `0xDAA50`) copia cada glifo (128 B) a `$BC000` (WordRAM; main `$23C000`) y escribe en el tilemap de texto entradas de tile `$E700+4g`, con `g=0..63` → tiles VRAM `0x700..0x7FF`.
  - En el frame inicial (`s0001`), WordRAM `$BC000` contiene los 64 glifos completos (`0x2000` B, comprobado contra `KANJI_stage`), pero VRAM `0xE000..0xEFFF` solo tiene los **32 primeros** (`0x1000` B); `0xF000..0xFFFF` (tiles `0x780..0x7FF`) conserva basura de la pantalla anterior. El tilemap de texto referencia 74 celdas en tiles `>=0x780` (glifos 32..63 y sus tiles TR/BR de fin de línea).
  - El flag `bset #4,$FF8021` del handler `OP19` es el único uso de ese bit en `SSTART`; en `MSTART`, la rutina `$FF1A90` (fichero `0x5B90`) ejecuta el descriptor `$FF1AAA` (fichero `0x5BAA`): DMA `0x1000` B desde `$23C000` a VRAM `0xE000`.
- **Intento descartado (22/12):** ampliar el descriptor `0x5BAA` a `0x2000` B (`94 08`→`94 10`) y reajustar bloque 68 `0x02FE` a 63 glifos. En EmuHawk la primera página se dibuja bien pero el juego se cuelga con el sonido en marcha (volcado `obs/diag/outro_20261222_181322_*`): la tarea CNM queda suspendida en `OP19` (`$1E246=0x700F2`) y el scheduler Sub espera el handshake del Main (`$1016C/$10174`, bit1 de `$FF8003`); el descriptor de 8 KB se repite cada VBlank saturando el ISR. Build `5659d74f…` archivado como `old/Captain Tsubasa (English 1.0 outro-fail 2026-12-22)`.
- **Corrección final (23/12):**
  - `MSTART` `0x5BAA` vuelve al descriptor original `94 08` / `0x1000` B (32 glifos).
  - `SSTART`: la entrada del handler `OP19` (fichero `0xDA50`, runtime `$1DA50`) pasa a `JMP $13F50`; en la zona cero libre `0x3F50` (230 B) hay un handler nuevo que **deduplica glifos por código** dentro de cada llamada: cada glifo único recibe un slot (`0xE700+4*slot`, buffer `$BC000+slot*128`, tabla de 256 B en runtime `$14100`); las apariciones repetidas reutilizan su tile base. Strip de 32 slots (`0x1000` B) y DMA original intactos; no se toca el handshake Sub/Main. Se mantiene el parche `54 4A` del handler viejo en `0xDAA6` (código ya inalcanzable).
  - `tools/outro42_patch.py` aplica el handler (constantes `OP19_DEDUP_*`), mantiene el layout completo de bloque 68 `0x02FE` (`GRAPHICS`/`ASSISTANCE`/`DATA PLANNING`/`CO., LTD.`/`SATOSHI SAITO`/`Y. NAKAGAWA`/`T. SUKETOMO`: 75 apariciones, 22 glifos únicos) y restaura/verifica `MSTART`.
  - `tools/outro42_dedup_verify.py`: mini-intérprete 68k ejecuta el código real sobre las 49 llamadas OP19; 49 OK, máx. 22 glifos únicos (≤32), buffer/tilemap/`$1E246`/flags correctos.
- **Simulación offline de la página 1:** con el strip de 32 glifos deduplicados, el mockup `obs/outro42_en_final/en_b66_01_p00_pc00F2.png` sigue siendo el esperado (mismo texto y posiciones). Evidencia del fallo original: `obs/diag/outro_fix_b66_01_before_after.png`.

---

## 3. Ficheros de staging y MD5

| Fichero | MD5 | Nota |
|---|---|---|
| `build/SSTART_stage.bin` | `aa2d463a4eec884700cca45a008a4f49` | Menús/HUD SSTART + `GOALS` + parche `OP19` `54 4A` + handler OP19 deduplicado (`JMP 0xDA50`→`0x13F50`, tabla en `0x14100`) |
| `build/COMSEL_stage.bin` | `74423d172b22fcaf7be709bdd6a67b79` | Bloque 0 + bancos 1–4 (UI/HUD, ROSTER, `GOALS`) |
| `build/ALL_PSD_stage.bin` | `78aaa7c3b548a39788d4eccef1e6465a` | 672 nombres activos romanizados a 6 letras |
| `build/ALL_DATA_stage.bin` | `92f470cf55d9d13b4ed243520699d3bd` | Guion inglés corregido (comentarios, `PASS`, `GRABBED 1 GOAL!`) |
| `build/ALL_DAT2_stage.bin` | `0c198103e8e7eb77363114621b2b75b2` | Guion inglés corregido |
| `build/MSTART_stage.bin` | `c07d136f5fa9022979559a2613429669` | USUAL0 embebido + tabla 1; descriptor DMA `OP19` original en `0x5BAA` (`0x1000` B) |
| `build/CNM_ALL_stage.bin` | `a509e65704c3645cc17fbddff23dd4c4` | Solo bloques 66/67/68; 49 payloads nuevos (layout completo; `<=32` glifos únicos/llamada) |
| `build/KANJI_stage.chr` | `e1c1388e4c35b298be0ad65e0ed7def3` | 31 glifos nuevos en slots libres |
| `build/KANJI2_stage.chr` | `31adb44dca752abdc9a5b9dae949c710` | 36 glifos nuevos en slots libres |
| `extracted/SCEN42.CHR` | `dab6bd1e1a1bf35f4cf83fbf893e6fca` | **Intacto**; no existe `build/SCEN42_stage.chr` |

Disco final en raíz (23/12/2026, `English 1.0` con R8 final + R9 EDC/ECC): `Captain Tsubasa (English 1.0).cue` MD5 `d2183a67202d1412c156821469890c4a` (351 B), Track 1 MD5 `00049706713634e7b008ef025082723d`, Track 2 `ce8ec0d0d9bc0eba31e13e6f4b79a17a`, Track 3 `8bb95c9482f9e8d61ecf8bfb8bb5f1f9` (ver `docs/DISCOS.md` y `tools/verify_final_disc.py`). 320 sectores Mode 1 con EDC/ECC recalculados y válidos. Builds anteriores: `old/Captain Tsubasa (English 1.0 pre-outro 2026-12-22)` (Track 1 `a7026f55…`, CUE `755d46f4…`) y `old/Captain Tsubasa (English 1.0 outro-fail 2026-12-22)` (Track 1 `5659d74f…`, CUE `41f9ea7f…`). Base archivada: `old/Captain Tsubasa (Save Select 2).cue` MD5 `0c82c3934e153197bc3c7d1602289b93`, Track 1 MD5 `fc30e0352f61ad60a624d4455d1082dd`.

> **Orden de reconstrucción:** `tools/outro42_patch.py` modifica `build/SSTART_stage.bin` (parche `54 4A` + handler dedup), restaura `build/MSTART_stage.bin` (descriptor original) y regenera `CNM_ALL_stage.bin`, `KANJI_stage.chr`, `KANJI2_stage.chr`, el plan y los mockups. Si se vuelve a ejecutar `tools/menu_build_stage.py` o `fix_fonts_result_patch.py`, hay que volver a ejecutar `tools/outro42_patch.py` después y reconstruir el disco con `tools/build_final_disc.py`.

### CNM_ALL_stage

| Bloque | Base fichero | Llamadas | Cola nueva | MD5 del bloque parcheado |
|---:|---:|---:|---|---|
| 66 | `0x108000` | 14 | `0x2000..0x26C6` | `2aa6fd87716ad269a3301db42b1494e3` |
| 67 | `0x10C000` | 17 | `0x2000..0x2648` | `ccaf11688cf644c23968ba55dba48496` |
| 68 | `0x110000` | 18 | `0x2000..0x2872` | `f72a2b005d14e0099fc52d275690e30d` |

Dentro de cada bloque solo cambian:
- las 2 palabras de offset (`call + 2`) de cada instrucción `00 19`;
- la cola nueva a partir de `0x2000` (payloads `[glifos... FFFF x y]... FFFF`).
Todo lo demás del bloque y los bloques 0–65/69 quedan idénticos al original.

### Glifos nuevos

Se usan glifos ASCII estrechos 8×16: fuente `Consolas Bold` 12 px umbralizada a bitmap; píxel blanco `0xE`, sombra derecha/inferior `0xF`, resto `0`. Cada glifo ocupa 128 B (4 tiles), solo tiles 0/1 (mitad izquierda); tiles 2/3 a cero. Los slots originales japoneses de ambas fuentes quedan intactos.

- **KANJI (bloque 66, 31 glifos):** espacio=`E0`, `(`=`E1`, `)`=`E2`, `,`=`E3`, `-`=`E4`, `.`=`E5`, `:`=`E6`, `A`=`E7`…`P`=`F6`, `R`=`F7`…`Z`=`FE`.
- **KANJI2 (bloques 67/68, 36 glifos):** espacio=`A0`, `!`=`A1`, `'`=`A2`, `(`=`A3`, `)`=`A4`, `,`=`A5`, `-`=`A6`, `.`=`A7`, `1`=`A8`, `4`=`A9`, `9`=`AA`, `A`=`AB`…`P`=`BA`, `R`=`BB`…`V`=`BF`, `W`=`DB`…`Z`=`DE`.

No se usan minúsculas ni otros signos; el texto del roll es todo mayúsculas ASCII.

---

## 4. Cambios por llamada OP19

### Bloque 66 (`base archivo 0x108000`)



| call PC | offset word (archivo) | target nuevo | fin payload | lineas EN (x,y) |

|---:|---:|---:|---:|---|

| `00F2` | `0x1080F4` | `0x2000` | `0x20B2` | (3,4) `VOICE CAST`; (3,7) `YOKO KOGAI`; (3,9) `HIDEYUKI`; (3,11) `TANAKA`; (3,13) `KOICHI`; (3,15) `HASHIMOTO`; (3,17) `HIROTAKA`; (3,19) `SUZUOKI` |

| `0102` | `0x108104` | `0x20B2` | `0x2130` | (2,8) `EIKO YAMADA`; (2,11) `NOBUO TOBITA`; (2,14) `YUKO MARUYAMA`; (2,17) `CHIKA SAKAMOTO` |

| `01F4` | `0x1081F6` | `0x2130` | `0x21BA` | (16,6) `SHOZO IIZUKA`; (16,9) `MIE SUZUKI`; (16,12) `KEIICHI NANBA`; (16,15) `TOMOMICHI`; (16,17) `NISHIMURA` |

| `0200` | `0x108202` | `0x21BA` | `0x2234` | (16,8) `NORIKO UEMURA`; (16,11) `HOCHU OTSUKA`; (16,14) `BIN SHIMADA`; (16,17) `AYA URAGUCHI` |

| `031A` | `0x10831C` | `0x2234` | `0x22C0` | (16,6) `SHIGERU`; (16,8) `NAKAHARA`; (16,11) `KAZUE IKURA`; (16,14) `KENYU HORIUCHI`; (16,17) `ISSEI FUTAMATA` |

| `0326` | `0x108328` | `0x22C0` | `0x2350` | (16,5) `MASAMI KIKUCHI`; (16,8) `MEGUMI TANO`; (16,11) `SHINGO`; (16,13) `SAKAMORI`; (16,16) `NOBUYUKI`; (16,18) `FURUTA` |

| `0332` | `0x108334` | `0x2350` | `0x23D4` | (16,8) `JUNJI KITAJIMA`; (16,11) `TOMOKO SUZUKI`; (16,14) `RYO HORIKAWA`; (16,17) `MIKI NARAHASHI` |

| `043A` | `0x10843C` | `0x23D4` | `0x244E` | (2,8) `REIKO SUZUKI`; (2,11) `TAKAO OYAMA`; (2,14) `KUMIKO WATANABE`; (2,17) `OMI MINAMI` |

| `0446` | `0x108448` | `0x244E` | `0x24D8` | (2,8) `MICHIKO NEYA`; (2,11) `YASUYUKI HIRATA`; (2,14) `KAZUNOBU CHIBA`; (2,17) `NOBUYUKI HIYAMA` |

| `0452` | `0x108454` | `0x24D8` | `0x2514` | (2,8) `KAZUO OKA`; (2,11) `(IN ANY ORDER)` |

| `04E2` | `0x1084E4` | `0x2514` | `0x25A6` | (2,11) `COOPERATION`; (2,13) `ARTS VISION`; (2,15) `CO., LTD.`; (2,17) `SAKUMI MATSUDA`; (2,19) `NORIKO AJIRO` |

| `04FE` | `0x108500` | `0x25A6` | `0x2626` | (2,5) `GEN CO., LTD.`; (2,8) `NORIYOSHI`; (2,11) `MATSUURA`; (2,14) `MITSUYOSHI`; (2,17) `MARUYAMA` |

| `0524` | `0x108526` | `0x2626` | `0x26A8` | (16,5) `CAPTAIN`; (16,7) `TSUBASA`; (16,9) `ORIGINAL`; (16,11) `WORK:`; (16,14) `YOICHI`; (16,16) `TAKA-`; (16,18) `HASHI` |

| `0544` | `0x108546` | `0x26A8` | `0x26C6` | (6,14) `TECMO, LTD.` |



### Bloque 67 (`base archivo 0x10C000`)



| call PC | offset word (archivo) | target nuevo | fin payload | lineas EN (x,y) |

|---:|---:|---:|---:|---|

| `00F2` | `0x10C0F4` | `0x2000` | `0x206A` | (3,5) `SEGA`; (3,7) `MEGA CD`; (3,10) `CAPTAIN`; (3,12) `TSUBASA`; (3,15) `ALL`; (3,17) `STAFF!` |

| `01EC` | `0x10C1EE` | `0x206A` | `0x2112` | (16,4) `IN-GAME`; (16,6) `PLANNING`; (16,8) `ATSUNORI`; (16,10) `KAWAUCHI`; (16,13) `OUT-GAME`; (16,15) `PLANNING`; (16,17) `YOSHIAKI`; (16,19) `GOTO` |

| `028E` | `0x10C290` | `0x2112` | `0x21B0` | (3,4) `GRAPHICS`; (3,7) `Y. MIZUSHIMA`; (3,10) `H. YAMAMOTO`; (3,13) `A. YAJIMA`; (3,16) `H. MIYAJIMA`; (3,19) `HARUO KON` |

| `02FA` | `0x10C2FC` | `0x21B0` | `0x223A` | (3,5) `GRAPHICS`; (3,8) `ASSISTANCE`; (3,11) `SATOSHI SAITO`; (3,14) `Y. NAKAGAWA`; (3,17) `T. SUKETOMO` |

| `0306` | `0x10C308` | `0x223A` | `0x2292` | (2,6) `HIROKO`; (2,9) `YAMAMOTO`; (2,12) `REI`; (2,15) `KEIICHI TANAKA` |

| `0312` | `0x10C314` | `0x2292` | `0x22BA` | (3,8) `TSUYOSHI`; (3,11) `NAGAI` |

| `032E` | `0x10C330` | `0x22BA` | `0x233C` | (16,5) `PROGRAM`; (16,8) `M.YOSHITAKE`; (16,10) `T. ABE`; (16,12) `A. OBA`; (16,15) `TAKAHIDE`; (16,17) `YAMAKAWA` |

| `033A` | `0x10C33C` | `0x233C` | `0x2390` | (16,6) `DEV.`; (16,8) `SUPPORT`; (16,11) `M. TSURUTA`; (16,14) `S. TENMA` |

| `03C4` | `0x10C3C6` | `0x2390` | `0x2404` | (3,5) `SOUND`; (3,8) `PRODUCTION`; (3,11) `TOMOYUKI`; (3,14) `KIYOTA`; (3,17) `TSUYOSHI SATO` |

| `03D0` | `0x10C3D2` | `0x2404` | `0x2452` | (3,6) `KUNIO`; (3,9) `KOMATSU`; (3,12) `TAKUMI`; (3,15) `KUSANAGI` |

| `045A` | `0x10C45C` | `0x2452` | `0x249A` | (3,6) `SPECIAL`; (3,9) `THANKS`; (3,12) `TAKASHI SAITO` |

| `04EA` | `0x10C4EC` | `0x249A` | `0x24DC` | (4,12) `SAKUMI MATSUDA`; (4,15) `NORIKO AJIRO` |

| `04F6` | `0x10C4F8` | `0x24DC` | `0x253C` | (2,11) `NORIYOSHI`; (2,13) `MATSUURA`; (2,15) `MITSUYOSHI`; (2,17) `MARUYAMA` |

| `0512` | `0x10C514` | `0x253C` | `0x2588` | (2,8) `KAZUTAKA YANO`; (2,11) `MITSUKI`; (2,14) `MORIMOTO` |

| `051A` | `0x10C51C` | `0x2588` | `0x25CE` | (2,8) `NAOKI AOKI`; (2,11) `KOTARO`; (2,14) `HAYASHIDA` |

| `0540` | `0x10C542` | `0x25CE` | `0x260A` | (16,6) `THANK`; (16,8) `YOU FOR`; (16,10) `PLAYING!` |

| `0560` | `0x10C562` | `0x260A` | `0x2648` | (2,4) `SEE YOU IN THE`; (2,6) `NEXT GAME!` |



### Bloque 68 (`base archivo 0x110000`)

| call PC | offset word (archivo) | target nuevo | fin payload | lineas EN (x,y) |
|---:|---:|---:|---:|---|
| `00F2` | `1100F4` | `0x2000` | `0x206A` | (3,5) `SEGA`; (3,7) `MEGA CD`; (3,10) `CAPTAIN`; (3,12) `TSUBASA`; (3,15) `ALL`; (3,17) `STAFF!` |
| `019A` | `11019C` | `0x206A` | `0x20BE` | (3,8) `DEVELOPMENT`; (3,11) `EARTHLY SOFT`; (3,14) `CO., LTD.` |
| `01F0` | `1101F2` | `0x20BE` | `0x2166` | (16,4) `IN-GAME`; (16,6) `PLANNING`; (16,8) `ATSUNORI`; (16,10) `KAWAUCHI`; (16,13) `OUT-GAME`; (16,15) `PLANNING`; (16,17) `YOSHIAKI`; (16,19) `GOTO` |
| `0292` | `110294` | `0x2166` | `0x2204` | (3,4) `GRAPHICS`; (3,7) `Y. MIZUSHIMA`; (3,10) `H. YAMAMOTO`; (3,13) `A. YAJIMA`; (3,16) `H. MIYAJIMA`; (3,19) `HARUO KON` |
| `02FE` | `110300` | `0x2204` | `0x22C6` | (3,4) `GRAPHICS`; (3,6) `ASSISTANCE`; (3,8) `DATA PLANNING`; (3,10) `CO., LTD.`; (3,12) `SATOSHI SAITO`; (3,14) `Y. NAKAGAWA`; (3,16) `T. SUKETOMO` |
| `030A` | `11030C` | `0x22C6` | `0x2356` | (2,4) `DATA PLANNING`; (2,7) `CO., LTD.`; (2,10) `HIROKO`; (2,13) `YAMAMOTO`; (2,16) `REI`; (2,19) `KEIICHI TANAKA` |
| `0316` | `110318` | `0x2356` | `0x239E` | (3,6) `TSUYOSHI`; (3,9) `NAGAI`; (3,12) `(HEAD OFFICE)` |
| `0332` | `110334` | `0x239E` | `0x2420` | (16,5) `PROGRAM`; (16,8) `M.YOSHITAKE`; (16,10) `T. ABE`; (16,12) `A. OBA`; (16,15) `TAKAHIDE`; (16,17) `YAMAKAWA` |
| `033E` | `110340` | `0x2420` | `0x2474` | (16,6) `DEV.`; (16,8) `SUPPORT`; (16,11) `M. TSURUTA`; (16,14) `S. TENMA` |
| `03C8` | `1103CA` | `0x2474` | `0x2518` | (3,4) `SOUND`; (3,6) `PRODUCTION`; (3,9) `T'S MUSIC`; (3,11) `CO., LTD.`; (3,14) `TOMOYUKI`; (3,16) `KIYOTA`; (3,18) `TSUYOSHI SATO` |
| `03D4` | `1103D6` | `0x2518` | `0x2596` | (3,4) `T'S MUSIC`; (3,7) `CO., LTD.`; (3,10) `KUNIO`; (3,13) `KOMATSU`; (3,16) `TAKUMI`; (3,19) `KUSANAGI` |
| `045E` | `110460` | `0x2596` | `0x25DE` | (3,6) `SPECIAL`; (3,9) `THANKS`; (3,12) `TAKASHI SAITO` |
| `04EE` | `1104F0` | `0x25DE` | `0x2654` | (2,11) `ARTS VISION`; (2,13) `CO., LTD.`; (2,15) `SAKUMI MATSUDA`; (2,17) `NORIKO AJIRO` |
| `04FA` | `1104FC` | `0x2654` | `0x26D4` | (2,11) `GEN CO., LTD.`; (2,13) `NORIYOSHI`; (2,15) `MATSUURA`; (2,17) `MITSUYOSHI`; (2,19) `MARUYAMA` |
| `0516` | `110518` | `0x26D4` | `0x2754` | (2,4) `SEGA FALCOM`; (2,7) `CO., LTD.`; (2,10) `KAZUTAKA YANO`; (2,13) `MITSUKI`; (2,16) `MORIMOTO` |
| `051E` | `110520` | `0x2754` | `0x27C4` | (2,4) `SEGA`; (2,7) `ENTERPRISES`; (2,10) `NAOKI AOKI`; (2,13) `KOTARO`; (2,16) `HAYASHIDA` |
| `0544` | `110546` | `0x27C4` | `0x2844` | (16,5) `THANK`; (16,7) `YOU FOR`; (16,9) `PLAYING!`; (16,12) `SEE YOU`; (16,14) `IN THE`; (16,16) `NEXT`; (16,18) `GAME!` |
| `0564` | `110566` | `0x2844` | `0x2872` | (11,8) `1994`; (4,12) `EARTHLY SOFT` |

---

## 5. Mockups y evidencia

- **Mockups ingleses finales:** `obs/outro42_en_final/`
  - `en_contact_b66.png`, `en_contact_b67.png`, `en_contact_b68.png` — hojas de contacto.
  - `en_b66_*.png`, `en_b67_*.png`, `en_b68_*.png` — 49 pantallas de texto + 11 pantallas solo-imagen (`_vNN`, sin texto OP19).
  - `outro42_final_plan.json` — plan final máquina-legible (offsets, targets, runs, códigos, MD5).
- **Renders originales japoneses de referencia:** `obs/outro42/` (`contact_b66.png`, `contact_b67.png`, `contact_b68.png`, `roll_b*.png`, transcripción `roll_transcript.txt/json`, `english_plan.json` inicial).
- **Informe de análisis:** `build/outro42_report.md` (formato de `SCEN42`, tilemaps, inventario de glifos, textos y riesgos iniciales; la sección final de este documento y `outro42_final_plan.json` son el estado aplicado).

> **Importante:** los mockups muestran el **fondo original de `SCEN42.CHR`** detrás del texto inglés. Por eso siguen viéndose en japonés el texto del brazo (página 0), el letrero `医務室` (página 6) y el periódico (página 11): son arte de fondo y **no se traducen**. No son texto pendiente del roll.

### Hojas de contacto

| Bloque 66 | Bloque 67 | Bloque 68 |
|---|---|---|
| ![Contacto EN bloque 66](../obs/outro42_en_final/en_contact_b66.png) | ![Contacto EN bloque 67](../obs/outro42_en_final/en_contact_b67.png) | ![Contacto EN bloque 68](../obs/outro42_en_final/en_contact_b68.png) |

Las hojas se regeneran con `python tools/outro42_patch.py` usando el VM simulado (ventana 256×224, scroll, flip horizontal, paletas y texto blanco/negro). No son capturas de emulador.

---

## 6. Verificación offline

Ejecutado el 23/12/2026 (estado actual):

```text
python tools/outro42_verify_stage.py  -> OK outro42: 69 bloques CNM, OP19 solo
                                         66/67/68, 49 llamadas, KANJI 31 glifos,
                                         KANJI2 36 glifos; SSTART OP19 dedup
                                         (<=32 unicos), MSTART DMA original 0x1000 B
                                         payloads: 66=0x26c6, 67=0x2648, 68=0x2872
                                         SCEN42 intacto dab6...
python tools/outro42_dedup_verify.py  -> OK dedup OP19: 49 llamadas ejecutadas
                                         con el codigo 68k real; max glifos unicos 22
                                         (<=32), max apariciones 75
python tools/fix_fonts_verify.py      -> OK (MSTART_stage c07d136f...; SSTART aa2d463a...)
python tools/verify_final_disc.py     -> OK final disc English 1.0
                                         Track 1 00049706..., CUE d2183a67...
                                         sectores EDC/ECC OK: 320
```

`tools/outro42_verify_stage.py` comprueba además:
- que solo cambian las palabras offset y las colas nuevas dentro de los bloques 66/67/68;
- que cada payload parsea exactamente con el mismo número de runs, coordenadas y códigos que `FINAL_LAYOUTS`;
- que todos los runs caben en `x>=2`, `x+len<=30`, `4<=y<=20`;
- que **cada llamada tiene <=32 glifos únicos** (límite del strip de 32 slots; el handler deduplica);
- que los glifos nuevos están en slots originalmente a cero, con tinta 0/E/F y mitad derecha vacía;
- que `SSTART_stage` tiene `54 4A` en `0xDAA6`, `JMP $13F50` en `0xDA50` y el código del handler dedup en `0x3F50` (zona libre; tabla en `0x4100` vacía en ROM);
- que `MSTART_stage` tiene en `0x5BAA` el descriptor original `94 08 ...` (DMA `0x1000` B), no el `94 10` del intento descartado.

---

## 7. Pendiente / próximos pasos

1. **Mockups/traducciones:** revisados y aprobados por el usuario el 18/12/2026; se mantiene el layout completo original (bloque 68 `0x02FE` con 75 apariciones y 22 glifos únicos, `ASSISTANCE` y `CO., LTD.` incluidos).
2. **Prueba en emulador/hardware:** el usuario probó el build `English 1.0` anterior (`a7026f55…`) y confirmó que el juego funciona; detectó el vídeo roto del outro y un fallo en hardware real en el segundo partido (EDC/ECC inválidos, R9). El 23/12/2026 confirmó en **EmuHawk** que el disco actual (`00049706713634e7b008ef025082723d`, R8 dedup + R9 ECC) **muestra el outro perfecto**. Queda pendiente la prueba en **hardware real** tras grabar el CUE/BIN corregido.
3. **Disco final — HECHO (23/12/2026):** `Captain Tsubasa (English 1.0).cue` + `(Track 1/2/3).bin` reconstruido con `tools/build_final_disc.py` (EDC/ECC recalculados en 320 sectores Mode 1; 0 inválidos en barrido completo); `SCEN42.CHR` intacto; builds anteriores archivados en `old/` (`English 1.0 pre-outro` y `English 1.0 outro-fail`); verificado con `tools/verify_final_disc.py`.
4. **Subtítulos de cinemáticas (análisis francés):** ver `docs/FR_SUBTITLES_ANALYSIS.md` (tablas `SUBT` en CNM 1–65 + motor en `SSTART`; 1.057 entradas). **Acordado el 23/12/2026: queda pendiente para una versión posterior (v1.1); no está incluido en la v1.0 publicada.** Cuidado con el espacio `0x13F50..0x141FF` ocupado por el dedup OP19.
5. **Publicación (pendiente):** repo con parche estilo PES GameCube/parche árabe, README del parche, CHANGELOG, capturas antes/después, créditos obligatorios (qatarat min alnnadaa `قطرات من الندى`, v1.0, 05/11/2015, romhacking.net/translations/2962 + modelo DeepSeek V4.1 Flash 1214) y subir el release a RetroGameTalk / RomHacking cuando esté probado.
