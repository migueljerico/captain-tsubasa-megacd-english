# Subtítulos en vídeos/cinemáticas — pendiente para una versión posterior

**Estado (23/12/2026):** la **v1.0 publicada NO incluye subtítulos en inglés en
los vídeos/cinemáticas**. Queda documentado como pendiente para una versión
posterior (**v1.1** o siguiente). En v1.0 los vídeos conservan su imagen y audio
originales.

## Qué se ha analizado

Se estudió la versión francesa v0.9 (`Captain Tsubasa (Traduit en FR v0.9).chd`
y su parche `CTFR`) como referencia de arquitectura. El detalle completo está en
[`FR_SUBTITLES_ANALYSIS.md`](FR_SUBTITLES_ANALYSIS.md); resumen:

- El parche francés añade tablas `"SUBT"` en los bloques CNM 1–65 a partir de
  `0x2d00` (53 bloques, **1.057 entradas**), indexadas por el PC de las
  instrucciones `OP08` del script CNM.
- Cada entrada referencia un registro con duración, retardo, dos longitudes de
  línea y texto (fuente propia con acentos).
- El motor de subtítulos ocupa la zona cero de `SSTART`
  (`0x13F50..0x144C7`), con hooks en `OP08` (`0xD582`), en el tick
  (`0x198`/`0x562`) y render en los tilemaps de texto (`$B9800`, `$B8000`,
  `$BA000`), hasta 25 columnas en una línea o 23 en dos.
- El parche francés **no** traduce el outro (bloques 66–68 sin `SUBT`) y su
  texto es solo francés; no hay texto inglés reutilizable.

## Consideraciones para la v1.1

- Hay que traducir/adaptar las 1.057 entradas al inglés (o generarlas desde el
  guion `ALL_DATA`/`ALL_DAT2` si coinciden las escenas).
- **Espacio en `SSTART`:** el handler `OP19` deduplicado de la v1.0 ocupa
  `0x13F50..0x14036` (tabla de 256 B en `$14100..$141FF`). El motor de
  subtítulos debe colocarse a partir de `0x14200` o en otra zona libre, sin
  pisar esas direcciones ni el resto de parches.
- La fuente inglesa 8×16 existente (o una fuente ASCII propia) puede servir
  para el render; conviene validar el motor offline con un mini-intérprete 68k
  similar a `tools/outro42_dedup_verify.py`.
- No forma parte de la v1.0 publicada; cualquier implementación futura se
  documentará y verificará antes de publicar una nueva versión.
