## Files and languages

Everything lives under `assets/<namespace>/books/<book>/`. The book's id is `<namespace>:<book>`.

| File | Used by | Holds |
|---|---|---|
| `book.md` | both (optional for lore books) | `mode`, `icon`, `skin`: things that don't change with the language |
| `<locale>/text.md` | lore book | the whole text, or with [chapters](Chapters) the title, author and any foreword |
| `<locale>/NN-<name>.md` | lore book | one [chapter](Chapters) (`01-arrival.md`), read in the order of the numbers |
| `<locale>/_index.md` | manual | the manual's title and landing text |
| `<locale>/categories/<id>.md` | manual | one category |
| `<locale>/<entry>.md` | manual | one entry; `<entry>` may include folders (`items/widget.md` is entry `items/widget`) |

`<locale>` is the game's language code: `en_us`, `es_es`, `ko_kr`, and so on. **Each file falls back to `en_us`
on its own**, so a translation can cover only some files and the rest show in English. That goes for a lore book's
chapters too: a translation with fewer chapters reads the missing ones in English, in their place. Keep each
translated file's name the same as the `en_us` one, chapters included (see [Chapters](Chapters)).

Resource packs can replace or add any of these files, as with any other asset.

## Front matter

Every file can start with a block of `key: value` lines between `---` lines. It isn't full YAML: one value per
line, no lists. A value can be quoted (`title: "Ruby #1"`). Without quotes, ` # comment` at the end of a line is
ignored.

| Key | Where | Meaning |
|---|---|---|
| `mode` | book.md | `manual`; anything else (or no book.md) is a lore book |
| `icon` | book.md | the manual's icon on its contents page, when it isn't opened from an item |
| `lookup` | book.md | when the manual answers [item lookups](Item-Lookup): `carried` (the default) while the player carries it, `always`, or `never` |
| `lookup_from` | book.md, entries | what an entry answers [item lookups](Item-Lookup) for: `all` it shows (the default), only its `items`, or `none`. An entry's setting wins over book.md's |
| `skin` | book.md | a texture folder (`mymod:textures/gui/my_book`) holding `cover.png`, `page.png` and `ornament.png`; see [Skins](Skins) |
| `pages` | book.md, entries | the [page style](Text-Formatting#page-styles) the text starts in: `single` for one wide page, `spread` (the default) for two side by side. An entry's setting wins over book.md's |
| `title` | text.md, _index.md, categories, entries | the title. For a lore book, a leading `# Heading` in text.md works too; a lore book in chapters with no text.md takes its first chapter's `title:` |
| `author` | text.md | shown under the title as "by ..." (a lore book in chapters with no text.md: its first chapter's) |
| `icon` | categories, entries | the item shown next to it on the contents and on the entry's title |
| `sort` | categories, entries | a number; lower comes first. Ties, and anything without one, sort by title |
| `category` | entries | a category id (the file name under `categories/`). Entries without a known category are listed last |
| `advancement` | entries | `ns:id`: the entry stays hidden until the player has this advancement; see [Locked entries](Manual-Features#locked-entries) |
| `items` | entries | items the entry explains, for [item lookups](Item-Lookup): item ids (with components to pick out one kind) and `#ns:tag` item tags, separated by commas |

An `icon` (and a spotlight's item) is either an item id, `minecraft:diamond`, or a picture from an illustration
scheme, `scheme:namespace:id` (see [Pictures and blocks](Pictures-and-Recipes)). An item may carry components, as
in a `/give` command (see [Items with components](Pictures-and-Recipes#items-with-components)).
