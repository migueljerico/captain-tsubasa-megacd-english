# Notas de publicación — v1.0 (23/12/2026)

Repositorio GitHub: <https://github.com/migueljerico/captain-tsubasa-megacd-english>  
Release: <https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0>  
RomHacking.net: <https://www.romhacking.net/translations/8468/> (publicada)

Este documento reúne los textos y datos listos para pegar en **RomHacking.net**
y **RetroGameTalk**. Ajusta los enlaces de descarga si subes la imagen completa
a otro alojamiento.

---

## 1. RomHacking.net — Translation submission

URL: <https://www.romhacking.net/submissions/> → **New Translation**
(requiere sesión iniciada; ficha del juego en RHDN: `games/2736`, *Captain
Tsubasa*, Sega CD).

| Campo | Valor |
| :--- | :--- |
| Title | Captain Tsubasa |
| Platform | Sega CD (Mega CD) |
| Category | Fully Playable |
| Genre | Sports |
| Language | English |
| Version | 1.0 |
| Release date | 23 December 2026 |
| Author | migueljerico |
| Patch format | xdelta (Delta Patcher / xdelta3) |
| Patch file | `CaptainTsubasa_MegaCD_english_v1.0.xdelta` |
| Source file | `Captain Tsubasa (Japan) (Track 1).bin` (174,511,344 B) |
| File/ROM SHA-1 (source) | `F2D3094E34D1492066F7AE5A08E22675C9064BD8` |
| File/ROM CRC32 (source) | `BFB3238B` |
| Source MD5 | `0b855e1f4d00e679e9d138c3e803ad15` |
| Patched Track 1 | MD5 `00049706713634e7b008ef025082723d` / SHA-1 `8FA08F24BEFE2E82F0C72C83D8C25557C39BBA94` / CRC32 `1FA64AB5` |
| CUE | `Captain Tsubasa (English 1.0).cue` — MD5 `d2183a67202d1412c156821469890c4a` |
| Patch MD5 | `25f22d1a56d2c86d6f12778bd3309a94` (130,230 B) |
| Patch SHA-1 / CRC32 | `0ECF5990BF745B628B87E92A6AA982E7E89512F8` / `3EB6B243` |
| Repository | <https://github.com/migueljerico/captain-tsubasa-megacd-english> |
| Release / full image | <https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0> |
| Delta Patcher (RHDN) | <https://www.romhacking.net/utilities/704/> |

> **ROM / ISO Information:** usar los checksums del **Track 1 BIN japonés**
> (es el fichero fuente del xdelta): SHA-1
> `F2D3094E34D1492066F7AE5A08E22675C9064BD8`, CRC32 `BFB3238B`.
> Si el formulario pidiera el ISO de datos de 2048 B
> (`Captain Tsubasa (Japan).iso`, no es la fuente del parche): SHA-1
> `98D2A194A11B22015DE1722A30F07B30352E4472`, CRC32 `28305EFD`, MD5
> `a55db87aa1c3e2117c1771b1d45a771b`.

### Description (English) — pegar en el campo Description

```text
Full English translation of Captain Tsubasa (Sega CD / Mega CD, TECMO 1994), based on the original Japanese release. The Arabic translation by qatarat min alnnadaa (v1.0) was used as a reference.

What is translated:

- Complete story script (ALL_DATA/ALL_DAT2): dialogues, match commentary and battle shouts (PASS, BLOCK, THRU, CAME/BOXED, TAKE!/YAH!/TAKE THIS!).
- Menus, options, help, confirmations and match HUD (SSTART/COMSEL).
- Player and team names (ALL_PSD, 672 active names).
- Copyright screen and intro character cards.
- Title logo subtitle CAPTAIN TSUBASA and PUSH START screen (own reinterpretation based on the 2018 English logo reference, adapted to the original Mega CD palette).
- Match result labels (GOALS, GRABBED 1 GOAL!), LEVEL UP HERE!, 9 loading screens, SHOT_BG art overlays, ROSTER logo and collage/state8 subtitle.
- Ending credits (outro, CNM blocks 66/67/68, 49 OP19 calls) with a deduplicated OP19 handler that preserves the original 0x1000-byte DMA strip.

How to apply:

- Use a clean Japanese CUE+BIN dump of Captain Tsubasa (Sega CD) (Track 1 BIN: MD5 0b855e1f4d00e679e9d138c3e803ad15 / SHA-1 F2D3094E34D1492066F7AE5A08E22675C9064BD8 / CRC32 BFB3238B).
- Apply CaptainTsubasa_MegaCD_english_v1.0.xdelta to Track 1 with Delta Patcher or xdelta3:
  xdelta3 -d -s "Captain Tsubasa (Japan) (Track 1).bin" "CaptainTsubasa_MegaCD_english_v1.0.xdelta" "Captain Tsubasa (English 1.0) (Track 1).bin"
- Keep/rename the original Track 2/3 (byte-identical audio) and use the included Captain Tsubasa (English 1.0).cue.
- Result Track 1 MD5: 00049706713634e7b008ef025082723d (SHA-1 8FA08F24BEFE2E82F0C72C83D8C25557C39BBA94, CRC32 1FA64AB5).
- CUE MD5: d2183a67202d1412c156821469890c4a. Patch MD5: 25f22d1a56d2c86d6f12778bd3309a94.
- A full pre-patched CUE+BIN image is also available on GitHub Releases.

Known limitations:

- English subtitles for video cutscenes are not included in v1.0; planned for a future v1.1 based on the analysed French v0.9 subtitle architecture (SUBT tables + SSTART engine).
- The SCEN42.CHR outro background is intentionally unchanged.
- The 原作 screen uses a condensed 3x9 font; outer outlines are limited by the engine's 32 px window.

Credits: qatarat min alnnadaa (قطرات من الندى) (Arabic reference translation, v1.0, 05/11/2015, https://www.romhacking.net/translations/2962/), LG30 / Team Delta Island (French v0.9 translation/patch, subtitle architecture reference for future English subtitles), @migueljerico (English translation, reverse engineering, patches and research), TECMO (original game), and DeepSeek V4.1 Flash 1214 (AI assistance).

AI assistance: This fan translation was developed with AI assistance (DeepSeek V4.1 Flash 1214) under human direction, with offline verification, byte-level checks of every patch, a 68k handler simulation and EDC/ECC validation of all 320 modified Mode 1 sectors.
```

### Credits (campo/estructura de créditos de RHDN)

- **qatarat min alnnadaa (قطرات من الندى)** — Arabic reference translation,
  v1.0, 05/11/2015, <https://www.romhacking.net/translations/2962/>
- **LG30 / Team Delta Island** — French v0.9 translation, hack, conversion
  and patcher (subtitle tables and engine reference for future English
  video subtitles).
- **@migueljerico** — English translation, reverse engineering, patches,
  verification and documentation.
- **TECMO** — original game (Mega CD, 1994).
- **DeepSeek V4.1 Flash 1214** — AI assistance in binary analysis, code,
  verification and documentation.

### Screenshots to attach

- `docs/screen_match_came.png` — match commentary (captura real de EmuHawk;
  única captura «en juego» validada para publicación)
- `docs/preload_screens.png` — loading screens (render verificado)
- `docs/shotbg_art.png` — SHOT_BG art overlays (render verificado)
- `docs/outro_b66.png` — ending credits (render verificado)
- `docs/copyright_before.png` / `docs/copyright_after.png` — copyright

> No subir capturas antiguas retiradas: `screen_levelup.png` (error en las I),
> `screen_roster_logo.png` (Z sin corregir), `title_logo.png`/`push_start.png`
> (comparativas con la traducción previa), `cast_after`/`support_after`
> (mockups v9 no inyectados) ni `roster_logo.png` (mockup con error).

### Known limitations (English)

- **Video cutscene subtitles:** not included in v1.0; pending for a future
  v1.1 using the analysed French v0.9 architecture (`SUBT` tables + SSTART
  engine).
- `SCEN42.CHR` outro background is intentionally unchanged.
- The 原作 screen uses a condensed 3×9 font; outer outlines are limited by the
  engine's 32 px window.

---

## 2. RetroGameTalk — Thread

**Sección:** *Fan Made Projects & Releases > Fan Translations > AI Assisted*
(la misma que se usó para el hilo de PES GameCube).

**Title:** `[Sega CD] Captain Tsubasa (English 1.0)`

**BBCode body:**

```bbcode
[b]Captain Tsubasa (Sega Mega CD, TECMO 1994) — English Translation v1.0[/b]

Non-official English translation of [i]Captain Tsubasa[/i] for Sega Mega CD / Sega CD.

[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/title_screen.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/screen_match_came.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/copyright_after.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/state8_collage.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/outro_page1.png[/img]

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
[*][url=https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0]GitHub Release v1.0[/url] — xdelta patch, CUE and pre-patched CUE+BIN image (ZIP, 106 MB, MD5 [code]bb590cd37ef264cc0b9ac9a41d732cee[/code]).
[*][url=https://github.com/migueljerico/captain-tsubasa-megacd-english]GitHub repository[/url] — README, changelog, docs and screenshots.
[*][url=https://www.romhacking.net/translations/8468/]ROMhacking.net entry[/url] — approved translation entry (download the xdelta patch).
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
[*]English subtitles for video cutscenes are [b]not included in v1.0[/b]; planned for a future v1.1 (French v0.9 subtitle architecture analysed and documented).
[*]SCEN42.CHR outro background intentionally unchanged; 原作 screen uses a condensed 3×9 font limited by the engine's 32 px window.
[/list]

[b]Credits[/b]
[list]
[*][b]qatarat min alnnadaa (قطرات من الندى)[/b] — Arabic reference translation, v1.0, 05/11/2015, https://www.romhacking.net/translations/2962/
[*][b]LG30 / Team Delta Island[/b] — French v0.9 translation/patch (subtitle tables and engine reference for the planned English video subtitles in a future v1.1).
[*][b]@migueljerico[/b] — English translation, reverse engineering, patches, verification and documentation.
[*][b]TECMO[/b] — original game (1994).
[*][b]DeepSeek V4.1 Flash 1214[/b] — AI assistance in analysis, code, verification and documentation.
[/list]

Non-commercial fan translation. The original game and its assets belong to TECMO. If you own the original disc, applying the xdelta patch to your own clean dump is the recommended way to play.
```
