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

**Sección:** *Fan Made Projects & Releases > Fan Translations*  
**Prefijo recomendado:** `AI Assisted` (el mismo foro tiene prefijos `AI Assisted`, `MTL` y `AI + MTL`; usar `AI Assisted` si no se quiere etiquetar como MTL puro).

**Thread title:** `[Sega CD] Captain Tsubasa (English 1.0)`  
(**Display title con prefijo:** `AI Assisted [Sega CD] Captain Tsubasa (English 1.0)`)

**Thread fields:**

| Campo | Valor |
| :--- | :--- |
| Platform | Sega CD (Mega CD) |
| Language | English |
| Made by | migueljerico |
| Source | https://github.com/migueljerico/captain-tsubasa-megacd-english |
| AI / MTL | AI assisted (translation, code, tools and verification) |
| Repo | Available on repo |
| Initial Version | v1.0 |
| Current Version | v1.0 |
| Author | migueljerico |
| Initial Date | 2026-12-23 |
| Game | Captain Tsubasa (Japan) |

### Post 1 — Message from the Author

```text
Full English translation of Captain Tsubasa for the Sega Mega CD / Sega CD
(TECMO, 1994), built from the original Japanese release. The Arabic translation
by qatarat min alnnadaa (v1.0) was used as a reference; the French v0.9 patch
by LG30 / Team Delta Island was analysed as the reference for future English
video subtitles.

The whole game has been translated: story script (dialogues, match commentary
and battle shouts), menus, options, help, match HUD, 672 player/team names,
copyright screen, intro character cards, title logo/PUSH START, result labels,
LEVEL UP, 9 loading screens, SHOT_BG art overlays, ROSTER logo, collage/state8
and the ending credits (outro, 49 OP19 calls). The outro video is fixed with a
deduplicated OP19 handler that preserves the original 0x1000-byte DMA strip,
and EDC/ECC was recalculated and validated for all 320 modified Mode 1 sectors.
The patch was verified byte by byte against the clean Japanese Track 1 and
tested in-game.

How to patch:
⚠ Apply the xdelta patch to the original Japanese Track 1 BIN
(MD5: 0b855e1f4d00e679e9d138c3e803ad15 / SHA-1:
F2D3094E34D1492066F7AE5A08E22675C9064BD8 / CRC32: BFB3238B).

Download patch

## Download

- **Full pre-patched CUE+BIN (ZIP, GitHub):**
  https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/download/v1.0/Captain.Tsubasa.English.1.0.Mega.CD.zip
- **ZIP MD5:** bb590cd37ef264cc0b9ac9a41d732cee (106,010,376 B; CUE + Track 1/2/3)
- **Track 1 MD5 (patched):** 00049706713634e7b008ef025082723d
- **CUE MD5:** d2183a67202d1412c156821469890c4a
- **xdelta patch (GitHub):**
  https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.0
- **ROMhacking.net entry:** https://www.romhacking.net/translations/8468/

The CUE+BIN is already patched (v1.0). If you prefer to patch your own copy,
apply the xdelta to the clean Japanese Track 1 BIN with Delta Patcher or
xdelta3; keep/rename the original Track 2/3 (byte-identical original audio)
and use the included Captain Tsubasa (English 1.0).cue.

💾 Game Files & Data Processing Overview

The patch required reverse-engineering the Mega CD disc files, script engine
and graphics pipeline, always keeping the original slots and palette
constraints.

- SSTART / MSTART: menus, HUD, string pools, text renderer and OP08/OP19 handlers.
- ALL_DATA / ALL_DAT2: full story script, match commentary, battle shouts and result text.
- ALL_PSD: 672 active player/team names romanized to 6 letters.
- CNM_ALL blocks 66/67/68 + KANJI/KANJI2: ending credits roll in 49 OP19 calls, new ASCII glyphs in free slots.
- OP19 deduplication: new 68k handler in SSTART zero free space (JMP 0xDA50 → 0x13F50; 256-byte table at 0x14100), max 22 unique glyphs/call in the original 32-slot/0x1000-byte DMA strip.
- USUAL0/1/2 + MSTART: Q/Z/I/W on safe tiles (table 1 flat, table 2 board D/0 + fill E + shadow F), apostrophe, 1/2/H.
- SSTART/COMSEL: menu screens, HUD labels, result labels, ROSTER logo routines.
- SHOT_BG: 9 loading screens, collage/state8 subtitle, art overlays (blocks 2–7, 10, 36, 37), copyright and title/PUSH START logo.
- MT_FACE: ROSTER logo 80×24 (10×3 tiles) + CAPTAIN TSUBASA subtitle in free tiles (54 tiles).
- SCEN00.CHR: intro character cards and PUSH START subtitle.
- EDC/ECC Mode 1: own implementation of EDC (CRC-32 poly 0xD8018001) and ECC P/Q; 320 modified Mode 1 sectors recalculated and validated.
- Offline verification: Python tools, a minimal 68k interpreter for the OP19 handler (49 calls), and a full-disc verifier (174 ISO files, 14 patched, SCEN42 intact).

✅ Translation status: 100% of text and names

- Story script/dialogues/commentary/shouts: complete.
- Menus, options, help, confirmations and HUD: complete.
- Player/team names: 672 active names.
- Copyright, intro cards, title/PUSH START: translated.
- Loading screens, SHOT_BG art, ROSTER logo, collage/state8: translated.
- Ending credits/outro: 49 OP19 calls; video fixed.
- Patch: 14 ISO files modified; 320 Mode 1 sectors with valid EDC/ECC; 0 invalid sectors in Track 1.

Left as is / known limitations:

- English subtitles for video cutscenes are not included in v1.0; planned for a future v1.1 using the analysed French v0.9 architecture (SUBT tables in CNM blocks 1–65 + SSTART engine, 1,057 entries).
- SCEN42.CHR outro background is intentionally unchanged (Japanese 医務室 sign, newspaper and arm artwork).
- The 原作 screen uses a condensed 3×9 font; outer outlines are limited by the engine's 32 px window.

Credits:
qatarat min alnnadaa (قطرات من الندى) (Arabic reference translation, v1.0, 05/11/2015, https://www.romhacking.net/translations/2962/), LG30 / Team Delta Island (French v0.9 translation/patch, subtitle architecture reference for future English subtitles), @migueljerico (English translation, reverse engineering, patches and research), TECMO (original game).

AI assistance:
DeepSeek V4.1 Flash 1214 (analysis, translation assistance, code, verification and documentation) under human direction, with offline verification and byte-level checks of every patch.

Also on ROMhacking.net: https://www.romhacking.net/translations/8468/
Source and xdelta patch: https://github.com/migueljerico/captain-tsubasa-megacd-english
```

### Post 2 — Reply asking for repo inclusion (merged post)

```text
Hi! This thread is a complete English translation of Captain Tsubasa
(Sega Mega CD / Sega CD), v1.0, AI-assisted with human review and verification.

Could it be added to the repo? Full CUE+BIN ZIP MD5:
bb590cd37ef264cc0b9ac9a41d732cee (106,010,376 B). The xdelta patch is also on
GitHub and ROMhacking.net (translations/8468).
```

### Imágenes para el hilo (URLs raw verificadas, 256×224)

```bbcode
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/title_screen.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/screen_match_came.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/copyright_after.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/state8_collage.png[/img]
[img]https://raw.githubusercontent.com/migueljerico/captain-tsubasa-megacd-english/main/docs/outro_page1.png[/img]
```
