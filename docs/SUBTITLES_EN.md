# English subtitles (v1.1)

Captain Tsubasa (Mega CD, TECMO 1994) now includes English subtitles for
cutscenes/cinematics and for the spoken narration of the intro.

## What is subtitled

- **Cutscenes / story and match cinematics (CNM blocks 1–65):** 53 blocks,
  **1,057 entries** and **1,932 subtitle records**. Subtitle timing and script
  PCs follow the French v0.9 reference translation; the text was translated
  and adapted to English (maximum 2 lines of 32 characters per record).
- **Intro narration (CNM block 0):** 8 spoken lines synchronized with the
  intro CD audio (Track 2) and the reference video cuts, from the opening
  line "Tsubasa, why is soccer so much fun?" to "You are Captain Tsubasa".
- **Not subtitled:** the intro cast/credit cards and other glyph-based scene
  text (`Original work: Yoichi Takahashi`, character cards, etc.) are already
  translated directly in the scene graphics.
- The ending credits/outro (CNM blocks 66–68) are translated in-scene with the
  deduplicated OP19 handler (49 calls) and are not part of the SUBT tables.

## How it works

- The French v0.9 subtitle architecture by **LG30 / Team Delta Island** was
  used as the technical reference: `SUBT` tables at the end of each CNM block
  and a subtitle engine in `SSTART`.
- The subtitle engine was relocated to `SSTART` file `0x4200..0x4C50`
  (runtime `0x14200..0x14C50`), preserving the v1.0 OP19 handler; hooks at
  `0x198`, `0x562` and `0xD582` (OP08).
- `SUBT` tables in CNM blocks 1–65 start at block offset `0x2D00`:
  `"SUBT"` header, `(script_pc, record_offset)` pairs, then records with
  `(delay, duration, n1, n2, text)` and `0xFFFF` chain terminators.
- A Main-CPU glyph generator was ported to `MSTART` (hook `0x54C4` ->
  `$FF2200`, code/fonts at `0x6300..0x7040`), consuming the glyph queue in
  WordRAM `$B9200`/`$239200`.
- **Cutscene image changes:** CNM OP `0x0C` reloads VRAM tiles `0x200..0x7FF`
  and can overwrite subtitle glyph tiles. The engine hooks the end of OP
  `0x0C` (`0xD750` -> `jsr $14D62`) and re-renders active cutscene subtitles
  after the new image/tilemap is loaded, reallocating glyphs against the new
  tilemaps.
- **Intro subtitles:** a wrapper in `SSTART 0x4D70` queues an 8-record chain
  at `0x4E00..0x4F72` and refreshes subtitle tilemap rows when CNM image
  loads clear `$B9800`.
- **Skipping the intro:** reset `0x14C50` detects the title/menu CNM wait and
  runs a one-shot cleanup (`0x14BC8`) that restores text rows 23–26 to the
  title/menu background (`E000`), clears subtitle state and cancels pending
  glyph generation, so subtitles never remain over the title or menus.
- **Pending queue validation:** `0x14C10` rejects stale/corrupt subtitle
  pointers outside `$72D00..$73FFF` or with implausible delays/durations.

## Verification

- Subtitle tables: 53 CNM blocks, 1,057 entries, 1,932 records; all lines
  <= 2x32 characters; CNM blocks 66–68 untouched.
- SSTART/MSTART/disc verifiers pass, including a minimal 68k simulation of
  the subtitle cleanup, image-reload handler, pending validation and OP19
  handler.
- Final Track 1 (v1.1): MD5 `a2caaea5413b32609736175482159dd3`,
  SHA-1 `57F454AEC79B0934DD70E0770B7ACB8206F55D6E`, CRC32 `0D3BDE38`.
- CUE: MD5 `aabf794d7497ad118835a2955d0927ba` (374 B).
- All 74,197 Mode 1 sectors have valid EDC/ECC (0 invalid); audio Tracks 2/3
  are byte-identical to the Japanese release.

## Credits

- **LG30 / Team Delta Island** — French v0.9 translation/patch; subtitle
  tables and engine architecture reference used for the English subtitles.
- **qatarat min alnnadaa (قطرات من الندى)** — Arabic reference translation,
  v1.0, 05/11/2015, https://www.romhacking.net/translations/2962/
- **@migueljerico** — English translation, reverse engineering, patches,
  testing and documentation.
- **TECMO** — original game (Mega CD, 1994).
- **DeepSeek V4.1 Flash 1214** — AI assistance in analysis, code, subtitle
  integration, verification and documentation.
