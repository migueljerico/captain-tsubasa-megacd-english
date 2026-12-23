# Notas de publicación — v1.0 (23/12/2026)

Repositorio GitHub: <https://github.com/migueljerico/captain-tsubasa-megacd-english>  
Release: <https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0>

Este documento reúne los textos y datos listos para pegar en **RomHacking.net**
y **RetroGameTalk**. Ajusta los enlaces de descarga si subes la imagen completa
a otro alojamiento.

---

## 1. RomHacking.net — Translation submission

| Campo | Valor |
| :--- | :--- |
| Game title | Captain Tsubasa |
| Platform | Sega Mega CD / Sega CD |
| Genre | Sports |
| Language | English |
| Patch version | 1.0 |
| Release date | 2026-12-23 |
| Author | migueljerico |
| Patch file | `CaptainTsubasa_MegaCD_english_v1.0.xdelta` (xdelta3 / VCDIFF) |
| Source file | `Captain Tsubasa (Japan) (Track 1).bin` — MD5 `0b855e1f4d00e679e9d138c3e803ad15` |
| Patched Track 1 | MD5 `00049706713634e7b008ef025082723d` |
| CUE | `Captain Tsubasa (English 1.0).cue` — MD5 `d2183a67202d1412c156821469890c4a` |
| Patch MD5 | `25f22d1a56d2c86d6f12778bd3309a94` (130,230 bytes) |
| License | MIT |
| Repository | <https://github.com/migueljerico/captain-tsubasa-megacd-english> |
| Release / full image | <https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0> |

### Description (English)

> Non-official English translation of Captain Tsubasa (Mega CD, TECMO 1994).
> This xdelta3 patch translates the complete game text: copyright screen, intro
> character cards, title subtitle, menus, options, HUD, player/team names, full
> story script, match commentary, battle shouts, result labels, loading screens,
> SHOT_BG art overlays, ROSTER logo and the ending credits (outro). The outro
> video bug from previous builds is fixed with a deduplicated OP19 handler, and
> EDC/ECC is recalculated for all 320 modified Mode 1 sectors. The patch applies
> to the clean Japanese Track 1 only; audio tracks 2 and 3 are kept untouched
> (use the CUE+BIN release). Confirmed working in EmuHawk (full game and outro).
> Hardware real confirmation is pending by the author after burning the
> corrected CUE+BIN. English subtitles for video cutscenes are planned for a
> later version (v1.1) and are not included in v1.0.

### Credits

- **qatarat min alnnadaa (قطرات من الندى)** — Arabic reference translation,
  v1.0, 05/11/2015, <https://www.romhacking.net/translations/2962/>
- **@migueljerico** — English translation, reverse engineering, patches,
  verification and documentation.
- **TECMO** — original game (Mega CD, 1994).
- **DeepSeek V4.1 Flash 1214** — AI assistance in binary analysis, code,
  verification and documentation.

### Screenshots to attach

- `docs/screen_roster_logo.png` — ROSTER logo and team lineup (EmuHawk)
- `docs/screen_levelup.png` — LEVEL UP HERE! (EmuHawk)
- `docs/screen_match_came.png` — match commentary (EmuHawk)
- `docs/title_logo.png` — title logo before/after (render)
- `docs/preload_screens.png` — loading screens (render)
- `docs/shotbg_art.png` — SHOT_BG art overlays (render)
- `docs/outro_b66.png` — ending credits (render)
- `docs/copyright_before.png` / `docs/copyright_after.png` — copyright

### Known limitations (English)

- **Video cutscene subtitles:** not included in v1.0; pending for a future
  v1.1 using the analysed French v0.9 architecture (`SUBT` tables + SSTART
  engine).
- **Hardware real:** EDC/ECC fixed for all 320 modified Mode 1 sectors
  (previous builds had invalid EDC/ECC, causing failures only on real
  hardware). EmuHawk confirmed; hardware confirmation pending after burning.
- `SCEN42.CHR` outro background is intentionally unchanged.
- The 原作 screen uses a condensed 3×9 font; outer outlines are limited by the
  engine's 32 px window.

---

## 2. RetroGameTalk — Thread

**Title:** Captain Tsubasa (Sega Mega CD) — English Translation v1.0

**BBCode body:**

```bbcode
[b]Captain Tsubasa (Sega Mega CD, TECMO 1994) — English Translation v1.0[/b]

Non-official English translation of [i]Captain Tsubasa[/i] for Sega Mega CD / Sega CD.

[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/screen_roster_logo.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/screen_levelup.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/screen_match_came.png[/img]

[b]What is translated[/b]
[list]
[*]Copyright screen, intro character cards, title/PUSH START subtitle.
[*]Menus, options, help, confirmations and HUD.
[*]Player and team names (ALL_PSD, 672 active names).
[*]Full game script (ALL_DATA/ALL_DAT2): story, commentary and shouts.
[*]Match result labels (GOALS), LEVEL UP, 9 loading screens, SHOT_BG art overlays, ROSTER logo, collage/state8 and ending credits (outro, 49 OP19 calls).
[*]Outro video fixed with a deduplicated OP19 handler (original 0x1000-byte DMA strip preserved).
[*]EDC/ECC recalculated and valid on all 320 modified Mode 1 sectors.
[/list]

[b]Downloads[/b]
[list]
[*][url=https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0]GitHub Release v1.0[/url] — xdelta patch, CUE and pre-patched CUE+BIN image.
[*][url=https://github.com/migueljerico/captain-tsubasa-megacd-english]GitHub repository[/url] — README, changelog, docs and screenshots.
[/list]

[b]How to patch[/b]
[list=1]
[*]Use a clean Japanese CUE+BIN dump: Track 1 MD5 [code]0b855e1f4d00e679e9d138c3e803ad15[/code].
[*]Apply [code]CaptainTsubasa_MegaCD_english_v1.0.xdelta[/code] to Track 1 with Delta Patcher or xdelta3:
[code]xdelta3 -d -s "Captain Tsubasa (Japan) (Track 1).bin" "CaptainTsubasa_MegaCD_english_v1.0.xdelta" "Captain Tsubasa (English 1.0) (Track 1).bin"[/code]
[*]Keep original Track 2/3 (byte-identical audio) with the included CUE [code]Captain Tsubasa (English 1.0).cue[/code].
[*]Verify Track 1 MD5: [code]00049706713634e7b008ef025082723d[/code] — CUE MD5: [code]d2183a67202d1412c156821469890c4a[/code] — Patch MD5: [code]25f22d1a56d2c86d6f12778bd3309a94[/code].
[/list]

[b]Status / known limitations[/b]
[list]
[*]Tested in EmuHawk: full game and outro confirmed working by the author.
[*]Real hardware: EDC/ECC fixed (previous builds had invalid EDC/ECC); author will confirm after burning the corrected CUE+BIN.
[*]English subtitles for video cutscenes are [b]not included in v1.0[/b]; planned for a future v1.1 (French v0.9 subtitle architecture analysed and documented).
[*]SCEN42.CHR outro background intentionally unchanged; 原作 screen uses a condensed 3×9 font limited by the engine's 32 px window.
[/list]

[b]Credits[/b]
[list]
[*][b]qatarat min alnnadaa (قطرات من الندى)[/b] — Arabic reference translation, v1.0, 05/11/2015, https://www.romhacking.net/translations/2962/
[*][b]@migueljerico[/b] — English translation, reverse engineering, patches, verification and documentation.
[*][b]TECMO[/b] — original game (1994).
[*][b]DeepSeek V4.1 Flash 1214[/b] — AI assistance in analysis, code, verification and documentation.
[/list]

Non-commercial fan translation. The original game and its assets belong to TECMO. If you own the original disc, applying the xdelta patch to your own clean dump is the recommended way to play.
```
