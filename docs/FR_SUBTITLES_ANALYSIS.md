# Análisis de la versión francesa v0.9 (subtítulos de cinemáticas) — 23/12/2026

> **Estado (23/12/2026): documento de referencia. La v1.0 publicada NO incluye
> subtítulos en inglés en los vídeos/cinemáticas; añadirlos queda pendiente
> para una versión posterior (v1.1).**

**Fuentes analizadas (offline):**
- `Captain Tsubasa (Traduit en FR v0.9).chd` (raíz) y
  `Downloads/[TRAD]_Captain Tsubasa (Traduit en FR v0.9).zip` (mismo CHD).
- `Downloads/Captain Tsubasa Patcher V0.9 BETA.zip` → `README.txt` y
  `Captain Tsubasa Patcher V0.9 BETA.jar` (`patch.bin` 446.926 B + clases Java).
- Datos derivados en `obs/french_analysis/` (`patch.bin`, `README.txt`,
  `fr_japan/` con los 28 ficheros parcheados reconstruidos, desensamblados).

**Modelo de trabajo:** DeepSeek V4.1 Flash 1214.

---

## 1. Formato del parche francés (`patch.bin`, magic `CTFR`)

Cabecera (big-endian):

| Offset | Campo |
|---:|---|
| 0x00 | `CTFR` |
| 0x04 | versión = 1 |
| 0x08 | nº de sectores del Track 1 = 74197 (`0x121d5`) |
| 0x0C | int ignorado (`0x28305efd`) |
| 0x10 | 3 × CRC32 de salida: `0x55176497` (Japón), `0x1284eba3` (USA), `0xb6686bd3` (Europa) |
| 0x1C | `base`: lista de runs (3028 runs, 354.457 B) |
| … | 3 listas `region`: Japón (4 runs, 18.679 B), USA (6, 24.697), Europa (6, 24.697) |

`readRuns`: `u32 count`; por run: `u32 off`, `u32 len`, `len` bytes. Los
offsets son **offsets en el flujo de user data de 2048 B** (`sector*2048+pos`,
saltando sync/header/ECC). Aplicando `base + region[0]` al Track 1 japonés y
recalculando EDC/ECC se obtiene la versión francesa Japón (CRC32 del flujo de
datos = `0x55176497`, coincide con la cabecera). `region[1]`/`[2]` son las
conversiones USA/Europa (`ConvSCD`): byte `0x55`/`0x45` en IP.BIN `0x1f0` y
boot code distinto. El parche recalcula EDC/ECC con `fixSector()` (nuestro
`tools/cd_ecc.py` implementa el mismo algoritmo).

**28 ficheros ISO modificados** respecto al original: `ALL_DAT2`, `ALL_DATA`,
`ALL_PSD`, `CNM_ALL`, `COMSEL`, `KANJI`, `MSTART`, `MT_FACE`, 20 ×
`SCENxx.CHR` (`00,01,03,08,0E,11,12,13,14,15,19,1A,1C,21,22,23,2F`…),
`SHOT_BG`, `SSTART`, `USUAL0`.

---

## 2. Subtítulos de cinemáticas: cómo lo hace la versión francesa

No modifica fotogramas de vídeo para subtitular: añade una **tabla de
subtítulos en cada bloque CNM** y un **motor de subtítulos en SSTART**.

### 2.1 Tabla `SUBT` en CNM_ALL

- Bloques CNM 1–65: la cola libre a partir de **`0x2d00`** del bloque se usa
  para la tabla `SUBT` (el script original termina antes; los bytes del script
  <0x2d00 no cambian).
- **53 bloques** tienen tabla (1.057 entradas en total). Sin tabla: 0, 10, 12,
  31, 32, 36, 50, 51, 54, 56, 59, 60, 63 y 66–68 (outro).
- Cabecera en `bloque+0x2d00`: `"SUBT"` + `u16 count`; después `count` pares
  `(u16 script_pc, u16 record_offset)` donde `record_offset` es relativo a
  `bloque+0x2d06`.
- Cada **registro** (en `bloque+0x2d06+record_offset`):
  - `u16 duración` (aprox. fin = inicio + w0 + w2)
  - `u16 retardo/inicio`
  - `u8 n1`, `u8 n2` (nº de caracteres por línea; `n1+n2` = longitud del texto;
    el render usa 25 columnas si `n2==0`, 23 si hay 2 líneas)
  - texto de `n1+n2` bytes (fuente propia con acentos 0x80+), relleno a par;
  - el siguiente registro va justo después; `0xFFFF` marca fin de la cadena.
- Las entradas se indexan por **PC del script CNM**: se disparan en las
  instrucciones `OP 0x08` (4 B: `08 xx yy`; p.ej. bloque 1 `pc=0x78` →
  `b1 00`). Esas instrucciones ya existían en el juego original (escenas
  habladas); el handler original `OP08` llamaba a `$113b4` con el byte de
  parámetro (sonido/animación) y avanzaba 4 B.

### 2.2 Motor nuevo en SSTART (zona cero libre)

- **Hook OP08**: en `SSTART` fichero `0xD582` (runtime `$1D582`) se sustituye
  el cuerpo original (`move.b 2(a0),d0; jsr $113b4; addq.l #4,$1e246; rts`)
  por `jsr $13F50; rts`. El wrapper `$13F50`:
  1. ejecuta el `$113b4` original con el byte de `2(a0)`;
  2. llama a `$13FC2`: calcula `pc_offset = a0 - $70000` y busca ese PC en
     `"SUBT"` de `$72D00`; si lo encuentra, guarda puntero al registro y
     arma el subtítulo pendiente con el reloj `$16E02`.
- **Hooks de tick**: `$10198` (yield de scheduler, fichero `0x198`) pasa a
  `jmp $13F6C`; el `jsr $11308` de `0x562` pasa a `jsr $13F82`. Ambos
  llaman a `$13F96`/`$14060` para avanzar el temporizador, dibujar cuando toca
  y borrar al terminar.
- **Render** (`$13F50..$144C7`, usando variables `$14504..$1453A`, buffers
  `$14740..$148xx`): limpia/escanea los tilemaps (`$B9800`, `$B8000`,
  `$BA000`), asigna tiles libres desde `0x7FE` hacia abajo, construye los
  glifos del texto (tabla de fuente en SSTART) y los pinta en el plano de
  texto; máximo 25 columnas (1 línea) o 23 (2 líneas); al acabar restaura los
  tiles usados.
- También traduce textos/imágenes incrustados en escenas y burbujas en 20
  `SCENxx.CHR` (diffs de gráficos/paletas; no es el mecanismo de subtítulos).
- **Coste/espacio**: el motor ocupa ~1,4 KB en la zona cero de SSTART
  (`0x13F50..0x144C7`) y las tablas `SUBT` caben en `0x2d00..0x3xxx` de cada
  bloque CNM (límite 0x4000).

### 2.3 Implicaciones para nuestra versión inglesa (pendiente)

- Se puede replicar la misma arquitectura: tablas `SUBT` en bloques 1–65
  (1.057 entradas; texto inglés a traducir) + motor en zona libre de SSTART.
- **Ojo con el espacio**: nuestro handler OP19 deduplicado ocupa
  `SSTART 0x13F50..0x14036` y su tabla `0x14100..0x141FF`; la zona libre
  restante llega hasta ~`0x18000` (amplia), pero el motor de subtítulos debe
  colocarse sin pisar esas direcciones (p.ej. desde `0x14200`).
- El motor francés usa glifos/tabla de fuente propia y variables en
  `$145xx`/`$14740+`; para inglés conviene adaptar nuestro generador de
  fuente 8×16 o una fuente ASCII propia y verificar offline con mini-emulación
  68k como en `tools/outro42_dedup_verify.py`.
- Los subtítulos franceses son solo francés; no hay texto inglés reutilizable.
  Las 1.057 entradas habría que traducirlas/adaptarlas (o generar inglés desde
  el guion existente `ALL_DATA`/`ALL_DAT2` si coinciden las escenas).

---

## 3. Relación con el fallo de hardware real

El parche francés recalcula EDC/ECC (`fixSector`) en cada sector tocado. Nuestro
`build_final_disc.py` anterior **no lo hacía**: los 213/215 sectores parcheados
(y 107 heredados de `Save Select 2`) tenían EDC/ECC inválidos. Corregido el
23/12 con `tools/cd_ecc.py` (ver `docs/REGRESIONES.md` R9).
