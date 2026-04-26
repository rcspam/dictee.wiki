# Voice Commands

dictée maps spoken keywords to typed text via post-processing rules. This page lists every voice command available, per language, with the resulting output and known ASR variants.

The rules live in `/usr/share/dictee/rules.conf.default` (system) and `~/.config/dictee/rules.conf` (user). Behavior is implemented in `dictee-postprocess.py`.

**See also:**
- [Rules and Dictionary](Rules-and-Dictionary) — how rules are loaded and applied
- [Numbers-Dates-Continuation](Numbers-Dates-Continuation) — number conversion and continuation context
- [Post-Processing-Overview](Post-Processing-Overview) — pipeline overview

## Languages

- [French (fr)](#french-fr)
- [English (en)](#english-en)
- [German (de)](#german-de)
- [Spanish (es)](#spanish-es)
- [Italian (it)](#italian-it)
- [Portuguese (pt)](#portuguese-pt)
- [Ukrainian (uk)](#ukrainian-uk)

## Configurable values

Two values inside voice commands are user-configurable via `dictee-setup`:

| Value | Where stored | Default per language |
|---|---|---|
| `DICTEE_COMMAND_SUFFIX_<LANG>` | `~/.config/dictee.conf` | fr=`finale?s?`, en=`done`, de=`weiter`, es=`listo`, it=`seguito`, pt=`pronto`, uk=`далі` |
| Continuation keyword (`[keyword:<lang>]`) | `~/.config/dictee/continuation.conf` | fr=`minuscule`, en=`lowercase`, de=`kleinschreibung`, es=`minúscula`, it=`minuscola`, pt=`minúscula`, uk=`рядкова` |

Commands using these values are flagged below with `{suffix}` or `{cont}`. The FR suffix (`finale?s?`) is a regex matching `final`, `finale`, `finals`, `finales` — so saying "point final" or "point finale" both work.

The continuation keyword can have **aliases** (comma-separated in the `[keyword:xx]` line) to tolerate ASR variants. Example: `[keyword:fr] minuscule, miniscule` accepts both spellings.

---

## Floating cheatsheet

A small always-on-top window listing every command available in your current source language. Useful when you're learning the commands or just want a quick reminder while dictating.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/plasmoid-cheat-highlight.png" alt="Plasmoid popup — cheatsheet button highlighted" width="720">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/cheatsheet.png" alt="Floating voice-commands cheatsheet" width="360">
</p>

**How to open it:**

- **Keyboard shortcut** — defaults to `Ctrl+Alt+<your dictation key>` (for example `Ctrl+Alt+F9` if your dictation key is `F9`). Configurable in `dictee-setup` → *Keyboard shortcut*, see [Keyboard-Shortcuts](Keyboard-Shortcuts).
- **Plasmoid** — click the 🗒 (list-text) button in the popup.
- **Tray icon** — right-click → *Toggle voice commands cheatsheet*.
- **Command line** — `dictee-cheatsheet --toggle` (also `--open` / `--close`).

**Layout:**

The card has a header with the title and four buttons: `−` / `+` zoom, `◐` opacity, `×` close. Below the header, every command category (Punctuation, Line breaks, Markdown…) is collapsible. The list automatically follows your **source language** and your configured continuation keyword and command suffix.

**Window controls:**

| Action | How |
|---|---|
| Move the window | Drag the header (anywhere except the buttons) |
| Resize | Drag any of the four window edges |
| Zoom the text only | `Ctrl++` / `Ctrl+-` (or the header `−` / `+` buttons). The window keeps its size; the content scrolls if needed. |
| Reset zoom | `Ctrl+0` |
| Change opacity | Click the `◐` button (cycles 100 % → 10 %), or scroll the mouse wheel **on the `◐` button** for finer control |
| Close | `Esc` or the `×` button |

The window remembers its position, size, zoom and opened categories between sessions.

---

## French (fr)

### 1. Continuation and reset

| Spoken | Result | Notes |
|---|---|---|
| `{cont}` (default: `minuscule`, alias: `miniscule`) | continues previous sentence | Configurable + aliases |
| `nouvelle phrase` / `nouvelles phrases` | resets continuation context | Anchored at start of dictation only |

### 2. Line breaks

| Spoken | Result | Variants |
|---|---|---|
| `à la ligne` | `\n` | also `la ligne` (Parakeet drops "à") |
| `retour à la ligne` / `saut de ligne` | `\n` | |
| `nouveau paragraphe` / `nouvel paragraphe` / `nouveaux paragraphes` / `nouvelle alinéa` | `\n\n` | |
| `point à la ligne` | `.\n` | |
| `virgule à la ligne` | `,\n` | |
| `point virgule à la ligne` | `;\n` | |
| `deux points à la ligne` | `:\n` | |
| `point d'interrogation à la ligne` | `?\n` | |
| `point d'exclamation à la ligne` | `!\n` | |
| `points de suspension à la ligne` | `…\n` | |

### 3. Punctuation

| Spoken | Result | Notes |
|---|---|---|
| `virgule` | `,` | Variants: `vergulle`, `virgule` (capital) |
| `point {suffix}` (default: `point final` / `point finale`) | `.` | Suffix configurable to disambiguate from word "point" |
| `deux points {suffix}` | `: ` | |
| `point virgule` | `; ` | |
| `point d'interrogation` | `?` | |
| `point d'exclamation` | `!` | |
| `points de suspension` / `point de suspension` / `trois petits points` / `3 petits points` | `…` | |
| `apostrophe` | `'` | |

### 4. Quotes and brackets

| Spoken | Result |
|---|---|
| `ouvrir guillemets` / `ouvrez guillemets` / `ouvrir les guillemets` (also imperative `ouvre`) | `« ` |
| `fermer guillemets` / `fermez guillemets` / `fermer les guillemets` (also imperative `ferme`) | ` »` |
| `ouvrir parenthèse` / `ouvrez parenthèse` / `ouvrir une parenthèse` / `ouvrir la parenthèse` | ` (` |
| `fermer parenthèse` / `fermez parenthèse` / `fermer la parenthèse` | `) ` |

### 5. Markdown formatting

| Spoken | Result |
|---|---|
| `dièse espace` / `# espace` | `# ` (h1) |
| `double dièse` (with optional `espace`) / `dièse dièse espace` | `## ` (h2) |
| `triple dièse` (with optional `espace`) / `dièse dièse dièse espace` | `### ` (h3) |

The word "dièse" is matched with phonetic tolerance (`di[èeéa][sz]?e?`) to accept ASR variants like `dièz`, `disée`, etc.

### 6. Special characters

| Spoken | Result |
|---|---|
| `tabulation` | `\t` |
| `tiret` / `tirez` / `tirets` | `- ` |
| `tiret bas` / `tire-et-bas` / `tiret du huit` | `_` |
| `tiret du six` | `-` |

### 7. Voice keyboard shortcuts

| Spoken | Result |
|---|---|
| `contrôle j` / `controle j` / `ctrl j` / `control j` | Ctrl+J (newline without submit) |

### ASR misdetection workarounds (fr)

Parakeet sometimes transcribes short FR audio as Cyrillic. The following Cyrillic patterns are also mapped to `\n` ("à la ligne") as a recovery:

- patterns containing `лин` or `ляни` (broad)
- isolated `Карень`, `Аровин(я|и)`, `Олю...` — common misdetections
- `[àÀaA] la vigne`, `[Ll]a ligne`, `[Aa]llez ligne` — French phonetic confusions

For "virgule", similar Cyrillic patterns (`Вергюль`, `Вергуля`, `Вердюль`) are mapped to `,`.

---

## English (en)

### 1. Continuation and reset

| Spoken | Result | Notes |
|---|---|---|
| `{cont}` (default: `lowercase`, alias: `lower case`) | continues previous sentence | Configurable + aliases |
| `new sentence` / `new sentences` | resets continuation context | Anchored at start of dictation only |

### 2. Line breaks

| Spoken | Result |
|---|---|
| `new line` / `next line` / `line break` | `\n` |
| `new paragraph` / `next paragraph` | `\n\n` |
| `period new line` / `full stop new line` | `.\n` |
| `comma new line` | `,\n` |
| `colon new line` | `:\n` |
| `semicolon new line` | `;\n` |
| `question mark new line` | `?\n` |
| `exclamation mark new line` / `exclamation point new line` | `!\n` |

### 3. Punctuation

| Spoken | Result | Notes |
|---|---|---|
| `comma` | `, ` | |
| `period {suffix}` / `full stop {suffix}` (default: `period done`) | `.` | Suffix configurable |
| `colon {suffix}` | `: ` | |
| `semicolon` | `; ` | |
| `question mark` | `? ` | |
| `exclamation mark` / `exclamation point` | `! ` | |
| `ellipsis` / `dot dot dot` / `three dots` | `… ` | |

### 4. Quotes and brackets

| Spoken | Result |
|---|---|
| `open quote` / `start quote` / `open quotation marks` / `open quotation mark` | `"` |
| `close quote` / `end quote` / `close quotation marks` / `close quotation mark` | `"` |
| `open paren` / `open parens` / `open parenthesis` / `open parentheses` | ` (` |
| `close paren` / `close parens` / `close parenthesis` / `close parentheses` | `) ` |

### 5. Markdown formatting

| Spoken | Result |
|---|---|
| `hash space` | `# ` |
| `hash hash space` | `## ` |
| `hash hash hash space` | `### ` |

### 6. Special characters

| Spoken | Result |
|---|---|
| `tab` | `\t` |
| `hyphen` / `dash` | `- ` |

---

## German (de)

### 1. Continuation and reset

| Spoken | Result | Notes |
|---|---|---|
| `{cont}` (default: `kleinschreibung`) | continues previous sentence | Configurable |
| `neuer Satz` / `neue Sätze` | resets continuation context | Anchored at start of dictation only |

### 2. Line breaks

| Spoken | Result |
|---|---|
| `neue Zeile` / `Zeilenumbruch` | `\n` |
| `neuer Absatz` | `\n\n` |
| `Punkt neue Zeile` | `.\n` |
| `Komma neue Zeile` | `,\n` |
| `Doppelpunkt neue Zeile` | `:\n` |
| `Semikolon neue Zeile` | `;\n` |
| `Fragezeichen neue Zeile` | `?\n` |
| `Ausrufezeichen neue Zeile` | `!\n` |

### 3. Punctuation

| Spoken | Result | Notes |
|---|---|---|
| `Komma` | `, ` | |
| `Punkt {suffix}` (default: `Punkt weiter`) | `.` | Suffix configurable |
| `Doppelpunkt` | `: ` | |
| `Semikolon` | `; ` | |
| `Fragezeichen` | `?` | |
| `Ausrufezeichen` | `!` | |
| `Auslassungspunkte` / `drei Punkte` / `3 Punkte` | `…` | |

### 4. Quotes and brackets

| Spoken | Result |
|---|---|
| `Anführungszeichen auf` | `"` |
| `Anführungszeichen zu` | `"` |
| `Klammer auf` | `(` |
| `Klammer zu` | `)` |

### 5. Special characters

| Spoken | Result |
|---|---|
| `Tabulator` | `\t` |
| `Bindestrich` / `Strich` | `- ` |

---

## Spanish (es)

### 1. Continuation and reset

| Spoken | Result | Notes |
|---|---|---|
| `{cont}` (default: `minúscula`) | continues previous sentence | Configurable |
| `nueva frase` / `nuevas frases` | resets continuation context | Anchored at start of dictation only |

### 2. Line breaks

| Spoken | Result |
|---|---|
| `nueva línea` | `\n` |
| `nuevo párrafo` / `punto y aparte` | `\n\n` |
| `signo de interrogación nueva línea` | `?\n` |
| `signo de exclamación nueva línea` | `!\n` |
| `dos puntos nueva línea` | `:\n` |
| `punto y coma nueva línea` | `;\n` |
| `coma nueva línea` | `,\n` |

### 3. Punctuation

| Spoken | Result | Notes |
|---|---|---|
| `coma {suffix}` (default: `coma listo`) | `, ` | Suffix configurable |
| `punto {suffix}` / `punto final {suffix}` | `.` | Suffix configurable |
| `dos puntos` | `: ` | |
| `punto y coma` | `; ` | |
| `signo de interrogación` / `interrogación` | `?` | |
| `signo de exclamación` / `exclamación` | `!` | |
| `puntos suspensivos` / `tres puntos` | `…` | |

### 4. Quotes and brackets

| Spoken | Result |
|---|---|
| `abrir comillas` | `"` |
| `cerrar comillas` | `"` |
| `abrir paréntesis` / `abrir el paréntesis` / `abrir los paréntesis` / `abrir la paréntesis` / `abrir las paréntesis` | `(` |
| `cerrar paréntesis` (same article variants) | `)` |

### 5. Special characters

| Spoken | Result |
|---|---|
| `tabulación` | `\t` |
| `guión` | `- ` |

---

## Italian (it)

### 1. Continuation and reset

| Spoken | Result | Notes |
|---|---|---|
| `{cont}` (default: `minuscola`) | continues previous sentence | Configurable |
| `nuova frase` / `nuove frasi` | resets continuation context | Plural changes vowel: `frase` → `frasi` |

### 2. Line breaks

| Spoken | Result |
|---|---|
| `nuova riga` / `a capo` | `\n` |
| `nuovo paragrafo` | `\n\n` |
| `punto interrogativo a capo` | `?\n` |
| `punto esclamativo a capo` | `!\n` |
| `due punti a capo` | `:\n` |
| `punto e virgola a capo` | `;\n` |
| `virgola a capo` | `,\n` |

### 3. Punctuation

| Spoken | Result | Notes |
|---|---|---|
| `virgola` | `, ` | |
| `punto {suffix}` (default: `punto seguito`) | `.` | Suffix configurable |
| `due punti` | `: ` | |
| `punto e virgola` | `; ` | |
| `punto interrogativo` / `interrogativo` | `?` | |
| `punto esclamativo` / `esclamativo` | `!` | |
| `puntini di sospensione` / `tre puntini` / `puntini` | `…` | |

### 4. Quotes and brackets

| Spoken | Result |
|---|---|
| `apri virgolette` | `"` |
| `chiudi virgolette` | `"` |
| `apri parentesi` / `apri la parentesi` / `apri le parentesi` | `(` |
| `chiudi parentesi` (same article variants) | `)` |

### 5. Special characters

| Spoken | Result |
|---|---|
| `tabulazione` | `\t` |
| `trattino` | `- ` |

---

## Portuguese (pt)

### 1. Continuation and reset

| Spoken | Result | Notes |
|---|---|---|
| `{cont}` (default: `minúscula`) | continues previous sentence | Configurable |
| `nova frase` / `novas frases` | resets continuation context | Anchored at start of dictation only |

### 2. Line breaks

| Spoken | Result |
|---|---|
| `nova linha` | `\n` |
| `novo parágrafo` | `\n\n` |
| `ponto de interrogação nova linha` | `?\n` |
| `ponto de exclamação nova linha` | `!\n` |
| `dois pontos nova linha` | `:\n` |
| `ponto e vírgula nova linha` | `;\n` |
| `vírgula nova linha` | `,\n` |

### 3. Punctuation

| Spoken | Result | Notes |
|---|---|---|
| `vírgula` | `, ` | |
| `ponto {suffix}` / `ponto final {suffix}` (default: `ponto pronto`) | `.` | Suffix configurable |
| `dois pontos` | `: ` | |
| `ponto e vírgula` | `; ` | |
| `ponto de interrogação` | `?` | |
| `ponto de exclamação` | `!` | |
| `reticências` / `três pontos` | `…` | |

### 4. Quotes and brackets

| Spoken | Result |
|---|---|
| `abrir aspas` | `"` |
| `fechar aspas` | `"` |
| `abrir parênteses` / `abrir os parênteses` / `abrir as parênteses` / `abrir o parêntese` / `abrir a parêntese` | `(` |
| `fechar parênteses` (same article variants) | `)` |

### 5. Special characters

| Spoken | Result |
|---|---|
| `tabulação` | `\t` |
| `hífen` | `- ` |

---

## Ukrainian (uk)

### 1. Continuation and reset

| Spoken | Result | Notes |
|---|---|---|
| `{cont}` (default: `рядкова`) | continues previous sentence | Configurable |
| `нове речення` / `нові речення` | resets continuation context | Anchored at start of dictation only |

### 2. Line breaks

| Spoken | Result |
|---|---|
| `новий рядок` | `\n` |
| `новий абзац` | `\n\n` |
| `знак питання новий рядок` | `?\n` |
| `знак оклику новий рядок` | `!\n` |
| `двокрапка новий рядок` | `:\n` |
| `крапка з комою новий рядок` | `;\n` |
| `кома новий рядок` | `,\n` |

### 3. Punctuation

| Spoken | Result | Notes |
|---|---|---|
| `кома {suffix}` (default: `кома далі`) | `, ` | Suffix configurable |
| `крапка {suffix}` (default: `крапка далі`) | `.` | Suffix configurable |
| `двокрапка` | `: ` | |
| `крапка з комою` | `; ` | |
| `знак питання` | `?` | |
| `знак оклику` | `!` | |
| `три крапки` | `…` | |

### 4. Quotes and brackets

| Spoken | Result |
|---|---|
| `відкрити лапки` | `"` |
| `закрити лапки` | `"` |
| `відкрити дужки` | `(` |
| `закрити дужки` | `)` |

### 5. Special characters

| Spoken | Result |
|---|---|
| `табуляція` | `\t` |
| `дефіс` | `- ` |

> Note: number conversion (cardinals, decimals) is **not** supported for Ukrainian — text_to_num has no Ukrainian backend.
