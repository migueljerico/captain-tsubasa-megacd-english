# ⚽ Captain Tsubasa (Mega CD) — English Translation

![Mega CD](https://img.shields.io/badge/Mega%20CD-T--36014-6E4CFF?style=for-the-badge&logo=sega&logoColor=white)
![Idioma](https://img.shields.io/badge/Idioma-Ingl%C3%A9s-1F6FEB?style=for-the-badge&logo=googletranslate&logoColor=white)
![Versión](https://img.shields.io/badge/Versi%C3%B3n-1.1-blue?style=for-the-badge&logo=git&logoColor=white)
![Formato](https://img.shields.io/badge/Parche-xdelta-orange?style=for-the-badge&logo=databricks&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Publicada-brightgreen?style=for-the-badge&logo=checkmarx&logoColor=white)
![Licencia](https://img.shields.io/badge/Licencia-MIT-yellow?style=for-the-badge&logo=open-source-initiative&logoColor=white)

![Track 1](https://img.shields.io/badge/Track%201%20final-a2caaea5-8957e5?style=for-the-badge&logo=archive&logoColor=white)
![xdelta](https://img.shields.io/badge/xdelta-193%20KB-2ea043?style=for-the-badge&logo=gitdiff&logoColor=white)
![Verificado](https://img.shields.io/badge/Parche-MATCH-brightgreen?style=for-the-badge&logo=checkmarx&logoColor=white)
![IA](https://img.shields.io/badge/IA-DeepSeek%20V4.1%20Flash%201214-412991?style=for-the-badge&logo=openai&logoColor=white)

*Traducción no oficial al inglés de **Captain Tsubasa** (Mega CD, TECMO 1994).*
*Parche xdelta contra la pista de datos japonesa original, verificado byte a byte.*

> 🎮 **Juego:** Captain Tsubasa (Mega CD, TECMO 1994, `GM T-36014`)
> 💾 **Formato:** xdelta sobre `(Japan) (Track 1).bin` + pistas de audio originales (CUE+BIN)
> 🎯 **Estado:** **v1.1 publicada (30/12/2026)** — v1.0 sigue disponible en su release histórico
> 📰 **Publicado en:** [ROMhacking.net](https://www.romhacking.net/translations/8468/)
> 📦 **Descargas:** [GitHub Releases](https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.1) — parche xdelta, CUE e imagen completa ya parcheada

---

## 📑 Índice

1. [Descripción](#-descripción)
2. [Características](#-características)
3. [Cómo se hizo](#-cómo-se-hizo)
4. [Capturas](#-capturas)
5. [Cómo aplicar el parche](#-cómo-aplicar-el-parche)
6. [Verificación](#-verificación)
7. [Limitaciones conocidas y pendientes](#-limitaciones-conocidas-y-pendientes)
8. [Créditos](#-créditos)
9. [Asistencia de IA](#-asistencia-de-ia)
10. [Changelog y licencia](#-changelog-y-licencia)

---

## 📖 Descripción

Este proyecto traduce al inglés **Captain Tsubasa** de Mega CD (TECMO, 1994): la
intro, las tarjetas de personajes, el copyright, los menús, el guion completo
del juego (diálogos, comentarios y gritos), los nombres, el HUD, las pantallas
de precarga, los subtítulos de cinemáticas e intro, y los créditos finales
(outro).

El parche **no incluye el juego original**: se aplica sobre una copia limpia del
Track 1 japonés. Las pistas 2 y 3 (audio) no se modifican y se conservan del
disco original. La versión completa ya parcheada (CUE+BIN) está disponible como
asset en [Releases](https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.1).

> ✅ **Subtítulos en vídeos/cinemáticas incluidos en v1.1:** cinemáticas
> (CNM bloques 1–65) e intro hablada (CNM bloque 0), con motor de subtítulos
> reubicado en `SSTART` y generador de glifos en `MSTART`. Ver
> [Características](#-características) y [CHANGELOG.md](CHANGELOG.md).

---

## ✨ Características

| Área | Estado |
| :--- | :--- |
| Copyright inicial (5 líneas) | ✅ Traducido |
| Tarjetas de la intro (Tsubasa, Misaki, Katagiri, Mikami, Roberto, Misugi, Matsuyama, Ishizaki, Sanae, Wakashimazu, Wakabayashi, Hyuga, `原作`) | ✅ Traducidas |
| Logo del título y PUSH START | ✅ **Versión propia basada en el logo de 2018**: se toma como referencia el logo inglés de 2018 (`CAPTAIN TSUBASA` con contorno) y se reinterpreta para Mega CD, añadiendo `CAPTAIN TSUBASA` bajo el logo japonés original con la paleta/colores del juego (negro + azul `(0,0,204)` en el título; letras propias `letras_v2` con contorno gris en PUSH START), sin pegar el logo de 2018 ni cambiar la paleta original. `PUSH START BUTTON` ya era inglés original. |
| Menús, opciones, ayuda y confirmaciones (SSTART/COMSEL) | ✅ Traducidos |
| Nombres de jugadores y equipos (`ALL_PSD`, 672 nombres activos) | ✅ Romanizados a 6 letras |
| Guion completo (`ALL_DATA`/`ALL_DAT2`): historia, comentarios y gritos | ✅ Traducido |
| Comentarios de defensa y jugadas | ✅ `CAME`, `BOXED`, `TO … CAME!`, `TAKE!`, `YAH!`, `TAKE THIS!` |
| HUD y etiquetas de acción | ✅ `CLEAR`, `TACKLE`, `PUNCH`, `CATCH`, `FOE`, `PASS`, `BLOCK`, `THRU` |
| Resultado de partido y nivel | ✅ `GOALS` (antes `POINT`), `GRABBED 1 GOAL!`, `LEVEL UP HERE!` |
| 9 pantallas de precarga + pantalla collage/state8 | ✅ Traducidas con subtítulo `CAPTAIN TSUBASA` |
| Arte de fondos `SHOT_BG` (bloques 2–7, 10, 36, 37) | ✅ Subtítulos e identificadores en inglés |
| ROSTER | ✅ Logo redibujado 80×24 + subtítulo `CAPTAIN TSUBASA` |
| Outro / créditos finales (bloques CNM 66/67/68) | ✅ 49 llamadas OP19 traducidas + vídeo corregido (handler OP19 deduplicado) |
| EDC/ECC de los sectores Mode 1 modificados | ✅ 320 sectores recalculados y validados |
| Audio | ✅ Pistas 2 y 3 originales sin modificar (CUE+BIN) |
| Subtítulos en vídeos/cinemáticas e intro | ✅ **Incluidos en v1.1** (motores SSTART/MSTART; 53 bloques CNM, 1932 registros + 8 líneas de intro) |

### English subtitles (v1.1)

English subtitles are included for cutscenes/cinematics (CNM blocks 1?65:
53 blocks, 1,057 entries, 1,932 records) and the 8 spoken narration lines of
the intro (CNM block 0). The subtitle engine is based on the French v0.9
architecture by LG30 / Team Delta Island and was adapted to English with a
Main-CPU glyph generator in MSTART. Intro cast/credit cards remain translated
in the scene glyphs and are not subtitled.

Technical details and credits: [docs/SUBTITLES_EN.md](docs/SUBTITLES_EN.md).

### Logo del título y PUSH START

El logo japonés original del juego no lleva subtítulo en inglés. Para la
traducción se partió como **referencia** del logo inglés de 2018
(`assets/captain_tsubasa_logo.png`, seeklogo 519841, con `CAPTAIN TSUBASA` y
contorno), pero **no se copió**: se hizo una **versión propia** adaptada al
Mega CD:

- **Pantalla de título:** conversión/reinterpretación del logo de 2018 para que
  aparezca `CAPTAIN TSUBASA` bajo el logo japonés, usando solo la paleta e
  índices existentes en la pantalla (letras negras con contorno azul
  `(0,0,204)`, fondo blanco sin grises ni dithering). El dibujo japonés,
  Tsubasa, la pared, `START/OPTION` y `TRANSLATED BY @MIGUELJERICO` quedan
  intactos.
- **PUSH START:** se conserva el logo japonés original y se añade debajo
  `CAPTAIN TSUBASA` con letras propias (`letras_v2`, contorno gris
  `170,170,170`, 120×16 px en x=67–186, y=73–88), sin tocar logo, brazo ni
  pelo. `PUSH START BUTTON` ya era inglés original.

---

## 🔬 Cómo se hizo

El trabajo se hizo con **Python**, ingeniería inversa del motor de Mega CD y
verificación offline contra los datos reales del disco:

| Técnica | Uso |
| :--- | :--- |
| **Python + Pillow** | Diseño y comparación de glifos, render de tilemaps y mockups sobre fondos reales, cálculo de bboxes y tintas. |
| **68k / Mega CD** | Análisis de `SSTART`/`MSTART`, handlers de scripting `OP08`/`OP19`, tilemaps, WordRAM y transferencias DMA a VRAM. |
| **Fuentes y glifos** | Fuente ASCII 8×16 con tinta `0xE`/`0xF`/`0xA`; glifos nuevos en slots libres de `KANJI`/`KANJI2`; Q/Z/I/W en tiles seguros de `USUAL0`/`MSTART`. |
| **Outro** | Handler `OP19` deduplicado en zona cero de `SSTART` (`JMP 0xDA50`→`0x13F50`): máximo 22 glifos únicos por llamada en un strip de 32 slots y DMA original de `0x1000` B. |
| **Mini-intérprete 68k** | Ejecución offline del código real del handler sobre las 49 llamadas OP19 para validar buffer, tilemap y flags. |
| **EDC/ECC Mode 1** | Implementación propia (`0xD8018001` + ECC P/Q) para recalcular y validar los sectores Mode 1 modificados (425 verificados; 320 difieren del Track 1 japonés original). |
| **xdelta3** | Generación y verificación del parche contra el Track 1 japonés limpio, con comprobación MD5 de la salida. |

---

## 📸 Capturas

### En juego (EmuHawk)

| Comentario de partido |
| :---: |
| ![SAKAI CAME](docs/screen_match_came.png) |

### Subt?tulos en cinem?ticas (v1.1)

| Pr?logo | Escena |
| :---: | :---: |
| ![Subt?tulo en el pr?logo](docs/screen_subtitle_prologue.png) | ![Subt?tulo en escena](docs/screen_subtitle_scene.png) |

### Copyright

| Copyright antes | Copyright después |
| :---: | :---: |
| ![Copyright original](docs/copyright_before.png) | ![Copyright inglés](docs/copyright_after.png) |

### Precargas y arte

| Pantallas de precarga (9) | Arte `SHOT_BG` (bloques 2–7, 10, 36, 37) |
| :---: | :---: |
| ![Precargas](docs/preload_screens.png) | ![Arte SHOT_BG](docs/shotbg_art.png) |

| Collage / state8 |
| :---: |
| ![State8](docs/state8_collage.png) |

### Outro / créditos finales

| Página 1 de créditos (render verificado) | Página 2 de créditos (render verificado) |
| :---: | :---: |
| ![Outro 1](docs/outro_b66.png) | ![Outro 2](docs/outro_b67.png) |

| Página 3 de créditos (render verificado) |
| :---: |
| ![Outro 3](docs/outro_b68.png) |

> La captura «En juego» es una captura real de EmuHawk del build con el
> contenido final; los renders de copyright/precargas/arte/outro están
> verificados contra los datos del disco.

---

## 🛠️ Cómo aplicar el parche

1. Parte de una **copia limpia japonesa en CUE+BIN** de *Captain Tsubasa*
   (Mega CD, TECMO 1994):
   - `Captain Tsubasa (Japan) (Track 1).bin` — MD5
     `0b855e1f4d00e679e9d138c3e803ad15`
   - `Captain Tsubasa (Japan) (Track 2).bin` — MD5
     `ce8ec0d0d9bc0eba31e13e6f4b79a17a`
   - `Captain Tsubasa (Japan) (Track 3).bin` — MD5
     `8bb95c9482f9e8d61ecf8bfb8bb5f1f9`
2. Aplica **`CaptainTsubasa_MegaCD_english_v1.1.xdelta`** al Track 1 japonés:
   - Con **Delta Patcher** (u otra herramienta xdelta3): archivo original =
     `(Japan) (Track 1).bin`, parche = `.xdelta`, salida =
     `(English 1.1) (Track 1).bin`.
   - O por línea de comandos:
     ```bat
     xdelta3 -d -s "Captain Tsubasa (Japan) (Track 1).bin" ^
       "CaptainTsubasa_MegaCD_english_v1.1.xdelta" ^
       "Captain Tsubasa (English 1.1) (Track 1).bin"
     ```
3. Copia las pistas 2 y 3 originales con los nombres que espera el CUE incluido
   (`Captain Tsubasa (English 1.1) (Track 2).bin` y
   `Captain Tsubasa (English 1.1) (Track 3).bin`). Son copias byte a byte del
   audio japonés.
4. Coloca el CUE **`Captain Tsubasa (English 1.1).cue`** junto a las tres pistas.
5. Comprueba el MD5 del Track 1 resultante (ver [Verificación](#-verificación)).
6. Carga el `.cue` en EmuHawk o graba el CUE+BIN en un CD-R para hardware real.

> ⚠️ No apliques el parche sobre una pista ya parcheada. Parte siempre del
> Track 1 japonés limpio. El parche **solo** modifica el Track 1; las pistas de
> audio no se tocan.

También puedes descargar de [Releases](https://github.com/migueljerico/captain-tsubasa-megacd-english/releases/tag/v1.1)
el ZIP con la imagen completa ya parcheada (CUE + Track 1/2/3).

---

## ✅ Verificación

| Elemento | Valor |
| :--- | :--- |
| Track 1 japonés limpio (MD5) | `0b855e1f4d00e679e9d138c3e803ad15` |
| **Track 1 parcheado (MD5)** | **`a2caaea5413b32609736175482159dd3`** |
| **CUE English 1.1 (MD5)** | **`aabf794d7497ad118835a2955d0927ba`** (374 B) |
| Track 2 / Track 3 (MD5) | `ce8ec0d0d9bc0eba31e13e6f4b79a17a` / `8bb95c9482f9e8d61ecf8bfb8bb5f1f9` |
| **Parche xdelta (MD5)** | **`40e65ef330d2b59862ff6bfc5e20d558`** (197.804 B) |
| Comprobación del parche | **MATCH** (xdelta3 reproduce el Track 1 byte a byte) |
| Ficheros ISO parcheados | 14 (de 174); `SCEN42.CHR` intacto |
| Sectores Mode 1 con EDC/ECC recalculado | 425 (todos válidos; 0 inválidos en el Track 1; 320 difieren del Track 1 japonés) |

---

## ⚠️ Limitaciones conocidas y pendientes

- **Subtítulos en vídeos/cinemáticas e intro:** incluidos en v1.1; los
  créditos/cast de la intro siguen en glifos traducidos (no se subtitulan).
- **Fondos originales del outro:** `SCEN42.CHR` se mantiene intacto por
  decisión del autor (letrero japonés `医務室`, periódico y dibujo del brazo).
- **Pantalla `原作`:** fuente condensada 3×9 con T y A separadas; los contornos
  exteriores quedan limitados por la ventana de 32 px del motor.

---

## 👏 Créditos

- **qatarat min alnnadaa (قطرات من الندى)** — traducción árabe de referencia,
  v1.0, 05/11/2015, <https://www.romhacking.net/translations/2962/>. Crédito
  obligatorio por su labor de referencia en la traducción de este juego.
- **LG30 / Team Delta Island** — versión francesa v0.9 (traducción, hack,
  conversión y patcher; tablas y motor de subtítulos de cinemáticas), base del
  motor de subtítulos inglés de v1.1.
- **@migueljerico** — traducción al inglés, ingeniería inversa, parches,
  verificación y documentación.
- **TECMO** — juego original *Captain Tsubasa* (Mega CD, 1994).
- **DeepSeek V4.1 Flash 1214** — asistencia de IA en análisis, código,
  verificación y documentación.

---

## 🤖 Asistencia de IA

| Fase | Modelo | Aportación |
| :--- | :--- | :--- |
| Análisis y traducción | **DeepSeek V4.1 Flash 1214** | Análisis binario del motor Mega CD, localización de textos/glifos, generación de parches, verificación offline, documentación y release. |

El trabajo de ingeniería inversa, las decisiones de diseño y la verificación
final fueron supervisados por **@migueljerico**. El juego original y sus
recursos pertenecen a **TECMO**.

---

## 📄 Changelog y licencia

- Historial completo: **[CHANGELOG.md](CHANGELOG.md)**
- Ficha en RomHacking.net: **[translations/8468](https://www.romhacking.net/translations/8468/)**
- Notas de publicación (RomHacking / RetroGameTalk): **[docs/PUBLICACION.md](docs/PUBLICACION.md)**
- Licencia: **MIT** (ver [LICENSE](LICENSE)). El juego original y sus recursos
  pertenecen a **TECMO**. Este repositorio distribuye el parche de traducción,
  documentación y material gráfico; la imagen completa ya parcheada se ofrece en
  Releases para comodidad de quien ya posea el disco original.
