How to write the words: emphasis, colours, headings, lists, tables, page breaks, fonts and links.

## Text

| Write | Get |
|---|---|
| a blank line | a new paragraph |
| a line ending in `\` or two spaces | a line break inside the paragraph |
| `*italic*`, `**bold**`, `***both***` | emphasis |
| `{gold}text{}` | colour, by any of vanilla's 16 names: `black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white` |
| `{#d4a017}text{}` | colour, by hex |
| `{font:mypack:icons}text{}` | a font from a resource pack (see [Fonts](#fonts)) |
| `# Title`, `## Section`, `### Smaller` | headings. `#` and `##` are drawn larger with a rule under them; `###` and below are bold. Add `{#anchor}` at the end to make a link target |
| `---` | an ornament between sections |
| `> text` | an editor's note, in grey italics |
| `- item` or `1. item` | a list (one level). Indented lines continue the item |
| `{page}` | start a new page here (a line of its own). `{page:single}` and `{page:spread}` also switch the page style; see [Page styles](#page-styles) |
| `\| a \| b \|` | a table (see [Tables](#tables)) |
| `\*`, `\{`, `\[`, `\-`, `\|` ... | the character itself, not formatting |

A colour stays on until `{}`. Colours don't nest: a second colour replaces the first. A marker that is never
closed (a lone `*`, a `{gold}` with no `{}`) is shown as plain text, so a stray character never breaks a page.
Anything not listed here (HTML, nested lists) is shown as plain text too.

Prefer the darker colours. Light ones (`yellow`, `white`, `aqua`) are hard to read on the page, and a hex colour
under 3:1 contrast with the paper logs a warning when the book loads.

### Tables

Tables are written as on GitHub: a header row, a row of dashes, then the rows. Colons in the dash row align a
column: `:---` (or `---`) left, `:---:` centred, `---:` right. The pipes at either end of a row are optional.

```markdown
| Ore | Found | Mine with |
|---|:---:|---|
| ![](item:minecraft:coal_ore) Coal | above y 0 | ![](item:minecraft:wooden_pickaxe) any pickaxe |
| ![](item:minecraft:diamond_ore) **Diamond** | y -64 to 16 | ![](item:minecraft:iron_pickaxe) iron or better |
```

- **Cells** hold book text: bold, italics, colours, fonts and links all work. Write `\|` for a pipe inside a cell.
- **Icons:** a cell may *start* with one or more items, written like illustrations (`![](item:ns:id)`, components
  allowed). They are drawn at 16 px with their tooltips, beside the cell's text, or above it when the column is too
  narrow. An icon after the cell's text isn't drawn; it shows as text.
- **No header:** leave every header cell empty (`| | |`) and no header is drawn, which suits a grid of pictures.
- **Fitting:** a table is only as wide as it needs to be. When it is too wide for the page, the columns with the most
  text give way first and their cells wrap; a short column keeps its width. A row is never split across pages, and
  a table that carries on to the next page repeats its header there.
- **Width:** two pages side by side leave a table about 200 px. Keep tables there to two or three short columns, or
  put the table on a single wide page with `{page:single}` (see [Page styles](#page-styles)).
- A row with too few cells is padded with empty ones, and extra cells are left out. `/gottschbooks check` reports
  both.
- Not supported: cells spanning rows or columns, several paragraphs in a cell, and blocks (lists, spotlights) inside
  a cell. Tables work in lore books and manuals, and inside fenced blocks.

### Page styles

A book shows two pages side by side (a *spread*), or one *single* page as wide as the book, which gives tables and
long lines room. A page break can switch between them, and the style lasts until the next break that names one:

```markdown
Two pages of prose...

{page:single}

| a wide | table | with | room |
|---|---|---|---|

{page:spread}

Back to two pages.
```

- `{page}` only starts a new page; `{page:single}` and `{page:spread}` start one and switch the style. Each goes on a
  line of its own; anywhere else it is shown as text.
- The text starts in the style from `pages:` in the entry's front matter, else book.md's, else `spread`.
- Each of a lore book's [chapters](Chapters) starts in book.md's style again, whatever the chapter before it
  switched to.
- After a switch, pages pair up afresh, so a spread page never faces a single one. A spread with one page left
  shows a blank page beside it, as at the end of a book.
- In a window too narrow for two pages, every page is shown one at a time, and a single page is no wider.
- The 1.0 page break, `<!-- page -->`, still works the same as `{page}`.

### Fonts

`{font:<namespace>:<name>}` draws text in a font from `assets/<namespace>/font/<name>.json`, from your mod or any
resource pack. A font only changes how the text looks; the book still lays it out and wraps it as text. A font stays
on until `{}`, which ends a colour too, so a colour and a font can be set together.

A font of pictures, where each character is a small image, puts icons in a line of text. Text is drawn in the
page's ink, which darkens a picture the way it would a letter, so set the colour to `white` to keep the picture's
own colours:

```markdown
You'll need {white}{font:mypack:icons}abc{} to craft it.
```

- A picture taller than a line (`"height"` over 8 in a `bitmap` provider, or `"ascent"` over 7) is fine in a
  paragraph or a list: its line grows to fit it, so it doesn't overlap the lines around it. In a heading, keep
  pictures to `"height": 8`; heading lines keep their height.
- A character the font doesn't have is drawn as a box. Give the font a `space` provider if the run has spaces.
- An id that isn't a font draws every character as a box.
- Vanilla's fonts work too: `{font:minecraft:alt}` is the enchanting table's script, `{font:minecraft:illageralt}`
  the illagers'.

## Links

```markdown
See [the gems](entry:gems) or [rubies](entry:gems#ruby).
Read more [on the wiki](https://example.com/wiki).
```

- `entry:<entry>` opens another entry of the same manual. `#anchor` jumps to the heading with `{#anchor}`.
- In a lore book in [chapters](Chapters), `entry:<chapter>` (`entry:02-the-storm`) turns to that chapter, and
  `entry:<chapter>#anchor` or `entry:text#anchor` to a heading. A lore book has no other entries to link to.
- `https://` links ask the player before opening the browser (and follow the game's Chat Links setting).
- Links are underlined and blue. **Back** (or Backspace) returns to where you were, and **Contents** goes to the
  contents page.
- A `[text]` that isn't followed by a link target is just text, so `[brackets]` in prose are safe.
