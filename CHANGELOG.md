# Changelog

All notable changes to the Captain Tsubasa (Mega CD) English translation.

## 1.0 — 2026-12-23 (public release)

### Release

- Public release **v1.0** as an xdelta3 patch for the clean Japanese Track 1:
  - Clean Japanese Track 1: MD5 `0b855e1f4d00e679e9d138c3e803ad15`
  - Patched English Track 1: MD5 `00049706713634e7b008ef025082723d`
  - CUE `Captain Tsubasa (English 1.0).cue`: MD5 `d2183a67202d1412c156821469890c4a` (351 B)
  - xdelta patch `CaptainTsubasa_MegaCD_english_v1.0.xdelta`: MD5 `25f22d1a56d2c86d6f12778bd3309a94` (130,230 B)
- Full pre-patched CUE+BIN image available as release asset:
  `Captain Tsubasa (English 1.0) (Mega CD).zip` — MD5 `bb590cd37ef264cc0b9ac9a41d732cee` (see release assets).
- **Published on RomHacking.net:** <https://www.romhacking.net/translations/8468/> (approved 23/12/2026).

### Translation

- Copyright screen and intro character cards.
- Title logo subtitle `CAPTAIN TSUBASA` and PUSH START screen.
- Menus, options, help, confirmations and HUD.
- Player and team names (`ALL_PSD`, 672 active names).
- Full game script (`ALL_DATA`/`ALL_DAT2`): story, match commentary and battle shouts.
- Match results (`GOALS`, `GRABBED 1 GOAL!`), `LEVEL UP HERE!`, 9 loading screens, `SHOT_BG` art overlays, ROSTER logo, collage/state8.
- Ending credits (outro, CNM blocks 66/67/68, 49 OP19 calls).

### Fixes

- **Outro video fixed:** deduplicated `OP19` handler in `SSTART` (`JMP 0xDA50` → `0x13F50`); maximum 22 unique glyphs per call in the original 32-slot / `0x1000`-byte DMA strip.
- **EDC/ECC:** recalculated and validated for all 320 modified Mode 1 sectors; 0 invalid sectors in Track 1.
- Q/Z/I/W glyphs on safe tiles; table-2 backgrounds restored; `PASS`, `BLOCK`, `THRU`, `CAME`, `BOXED`, `TAKE!`, `YAH!`, `TAKE THIS!`, `GOALS`; black-screen-after-steal fix (shared RTS `0x222A`); ROSTER logo and art overlays.

### Known limitations / roadmap

- **English subtitles for videos/cinematics are not included in v1.0.**
  Pending for a future version (v1.1); the French v0.9 subtitle architecture
  (`SUBT` tables + SSTART engine) was analysed and documented in
  `docs/SUBTITULOS_PENDIENTES.md` and `docs/FR_SUBTITLES_ANALYSIS.md`.
- `SCEN42.CHR` outro background is intentionally unchanged.
- The `原作` screen uses a condensed 3×9 font; outer outlines are limited by the
  engine's 32 px window.

## Development history (summary)

- **17–18/12/2026:** menus, names, script and ending credits integrated; first full disc build.
- **19–20/12/2026:** Q/Z and HUD/result fixes; 9 loading screens + collage/state8 subtitle; disc rebuilt.
- **21/12/2026:** `SHOT_BG` art overlays, redrawn ROSTER logo; fixes for `PASS`, `BLOCK`, `THRU`, table-2 backgrounds, Z/W glyphs; defense commentary (`CAME`, `BOXED`, `TO … CAME!`) and entry shouts (`TAKE!`, `YAH!`, `TAKE THIS!`); shared RTS `0x222A` fix.
- **22/12/2026:** result label `GOALS` (was `POINT`), `GRABBED 1 GOAL!`; output renamed to `English 1.0`.
- **23/12/2026:** outro video fixed (deduplicated OP19 handler); EDC/ECC recalculated for all modified Mode 1 sectors; v1.0 released.
