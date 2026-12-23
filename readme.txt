Captain Tsubasa - Mega CD (TECMO 1994) - English Translation v1.0
=================================================================

[English]
---------
This is a non-official English translation patch for Captain Tsubasa
(Mega CD, TECMO 1994, GM T-36014).

The patch applies to the data track (Track 1) of a clean Japanese CUE+BIN
dump. Audio tracks 2 and 3 are not modified and are kept from the original
disc.

What is translated:
- Copyright screen and intro character cards.
- Title logo subtitle "CAPTAIN TSUBASA" and PUSH START screen.
- Menus, options, help, confirmations and HUD.
- Player/team names (ALL_PSD, 672 active names).
- Full game script (ALL_DATA/ALL_DAT2): story, commentary and shouts.
- Match result labels (GOALS), level-up screen and all loading screens.
- SHOT_BG art overlays, ROSTER logo and collage/state8 subtitle.
- Outro credits (CNM blocks 66/67/68, 49 OP19 calls) with a deduplicated
  OP19 handler so the original 0x1000-byte DMA strip is preserved.

Known limitations / pending for a later version (v1.1):
- English subtitles for videos/cinematics are NOT included in v1.0. The
  French v0.9 subtitle architecture was analysed and documented for a future
  version (see docs/SUBTITULOS_PENDIENTES.md and
  docs/FR_SUBTITLES_ANALYSIS.md).
- EDC/ECC of all 320 modified Mode 1 sectors is recalculated and valid.
- SCEN42.CHR (outro background) is intentionally unchanged.
- The 原作 screen uses a condensed 3x9 font; outer outlines are limited by
  the engine's 32 px window.

How to patch:
1. Start from a clean Japanese CUE+BIN dump:
   - Track 1 MD5: 0b855e1f4d00e679e9d138c3e803ad15
   - Track 2 MD5: ce8ec0d0d9bc0eba31e13e6f4b79a17a
   - Track 3 MD5: 8bb95c9482f9e8d61ecf8bfb8bb5f1f9
2. Apply CaptainTsubasa_MegaCD_english_v1.0.xdelta to Track 1 using Delta
   Patcher or xdelta3:
   xdelta3 -d -s "Captain Tsubasa (Japan) (Track 1).bin" ^
     "CaptainTsubasa_MegaCD_english_v1.0.xdelta" ^
     "Captain Tsubasa (English 1.0) (Track 1).bin"
3. Copy/rename original Track 2 and Track 3 as
   "Captain Tsubasa (English 1.0) (Track 2).bin" and
   "Captain Tsubasa (English 1.0) (Track 3).bin" (byte-identical audio).
4. Use the included "Captain Tsubasa (English 1.0).cue".
5. Verify Track 1 MD5: 00049706713634e7b008ef025082723d
   CUE MD5: d2183a67202d1412c156821469890c4a
   Patch MD5: 25f22d1a56d2c86d6f12778bd3309a94

Repository: https://github.com/migueljerico/captain-tsubasa-megacd-english
RomHacking.net entry: https://www.romhacking.net/translations/8468/

A pre-patched CUE+BIN image is also available in the GitHub Releases assets:
https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0

Credits:
- qatarat min alnnadaa (قطرات من الندى) - Arabic reference translation,
  v1.0, 05/11/2015, https://www.romhacking.net/translations/2962/
- LG30 / Team Delta Island - French v0.9 translation/patch (subtitle table
  and engine reference for the planned English video subtitles in v1.1).
- @migueljerico - English translation, reverse engineering, patches and docs.
- TECMO - original game (1994).
- DeepSeek V4.1 Flash 1214 - AI assistance in analysis, code and docs.

License: MIT (see LICENSE). The original game and its assets belong to TECMO.
This is a non-commercial fan translation.

[Espanol]
---------
Traduccion no oficial al ingles de Captain Tsubasa (Mega CD, TECMO 1994,
GM T-36014).

El parche se aplica a la pista de datos (Track 1) de un volcado japones
limpio en CUE+BIN. Las pistas de audio 2 y 3 no se modifican y se conservan
del disco original.

Que se traduce:
- Copyright, tarjetas de la intro, titulo/PUSH START y menus.
- Nombres de jugadores y equipos (ALL_PSD, 672 nombres activos).
- Guion completo (ALL_DATA/ALL_DAT2): historia, comentarios y gritos.
- HUD, resultado (GOALS), LEVEL UP, 9 precargas, arte SHOT_BG, logo de
  ROSTER, collage/state8 y creditos del outro (49 llamadas OP19).
- El video del outro se corrige con un handler OP19 deduplicado que mantiene
  el DMA original de 0x1000 B.

Pendiente para una version posterior (v1.1):
- Subtitulos en ingles en videos/cinematicas: NO incluidos en la v1.0. Se
  analizo la arquitectura de la version francesa v0.9 y se documento en
  docs/SUBTITULOS_PENDIENTES.md y docs/FR_SUBTITLES_ANALYSIS.md.
- EDC/ECC de los 320 sectores Mode 1 modificados recalculados y validos.

Como aplicar el parche:
1. Parte de un CUE+BIN japones limpio (MD5 Track 1
   0b855e1f4d00e679e9d138c3e803ad15).
2. Aplica CaptainTsubasa_MegaCD_english_v1.0.xdelta al Track 1 con Delta
   Patcher o xdelta3 (ver comando en la seccion en ingles).
3. Copia/renombra las pistas 2 y 3 originales como "(English 1.0) (Track
   2/3).bin"; son audio identico byte a byte.
4. Usa el CUE incluido "Captain Tsubasa (English 1.0).cue".
5. Comprueba el MD5 del Track 1: 00049706713634e7b008ef025082723d
   CUE: d2183a67202d1412c156821469890c4a
   Parche: 25f22d1a56d2c86d6f12778bd3309a94

Imagen completa ya parcheada (CUE+BIN) en los assets de GitHub Releases:
https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0

Creditos:
- qatarat min alnnadaa (قطرات من الندى) - traduccion arabe de referencia,
  v1.0, 05/11/2015, https://www.romhacking.net/translations/2962/
- LG30 / Team Delta Island - version francesa v0.9 (traduccion, hack,
  conversion y patcher; tablas y motor de subtitulos de cinematicas),
  referencia para los subtitulos ingleses de una futura v1.1.
- @migueljerico - traduccion al ingles, ingenieria inversa, parches y docs.
- TECMO - juego original (1994).
- DeepSeek V4.1 Flash 1214 - asistencia de IA en analisis, codigo y docs.

Licencia: MIT (ver LICENSE). El juego original y sus recursos pertenecen a
TECMO. Traduccion fan no comercial.
