# Subtítulos en vídeos/cinemáticas — implementados en v1.1

**Estado (30/12/2026):** los subtítulos en inglés de cinemáticas e intro están
**incluidos en la v1.1 publicada**. Este documento era la nota de pendientes de
la v1.0 y se conserva actualizado como resumen.

## Incluido en v1.1

- **Cinemáticas / escenas de historia (bloques CNM 1–65):** 53 bloques,
  **1.057 entradas** y **1.932 registros** de subtítulos, con los tiempos y PCs
  de la versión francesa v0.9 como referencia y texto en inglés (máximo 2
  líneas de 32 caracteres).
- **Narración de la intro (bloque CNM 0):** 8 líneas habladas sincronizadas
  con el audio de la intro (Track 2) y los cortes del vídeo de referencia.
- **No se subtitulan:** las tarjetas de reparto/créditos de la intro ni el
  texto integrado en gráficos de escena (ya están traducidos en los propios
  gráficos). El outro (bloques 66–68) sigue traducido con el handler OP19
  deduplicado de la v1.0.
- **Créditos de referencia:** LG30 / Team Delta Island (arquitectura de
  tablas `SUBT` y motor de subtítulos de la versión francesa v0.9) y
  qatarat min alnnadaa (traducción árabe de referencia).

## Documentación técnica

El detalle en inglés del motor, tablas `SUBT`, generador de glifos en MSTART,
re-render tras OP `0x0C`, limpieza al saltar la intro y verificación está en
[`SUBTITLES_EN.md`](SUBTITLES_EN.md). El análisis original de la versión
francesa v0.9 se conserva en [`FR_SUBTITLES_ANALYSIS.md`](FR_SUBTITLES_ANALYSIS.md).
