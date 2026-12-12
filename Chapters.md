A long lore book can be written as a file per chapter instead of one `text.md`. Name each chapter file with a
number, a hyphen, then a name, in the language folder beside (or instead of) `text.md`:

```
assets/mymod/books/tidewalkers_log/
├── book.md
└── en_us/
    ├── text.md               optional: the title, author and any foreword
    ├── 01-arrival.md
    ├── 02-the-storm.md
    └── 03-the-wreck.md
```

- **The name:** digits, `-`, then lowercase letters, digits, `-` or `_` (`01-arrival.md`, `2-the_storm.md`). Chapters
  are read in the order of their numbers, so `2-` comes before `10-` whether or not you pad with zeros; padding
  (`01-`, `02-`) keeps them in order in your file browser too. Give each chapter its own number: two with the same one
  are read in name order, and the [check](Checking-Books) points it out. Any other file in a lore book's language
  folder (`arrival.md`, `chapters/01-arrival.md`) is never shown, and the check says so.
- **The order:** `text.md` first, if there is one, then the chapters. Each chapter starts on a new page, in the book's
  [page style](Text-Formatting#page-styles) (`pages:` in book.md).
- **The title page:** the front matter (`title:`, `author:`) is `text.md`'s, or, in a book without one, the first
  chapter's. With two or more chapters, the title page lists them under *Contents*; a click on one turns to it, and
  **Contents** above the book comes back to the list.
- **Each chapter's title** is its first heading (`# The Storm`). That heading keeps its own `{#anchor}`, or gets the
  chapter's file name as one, so links can jump to it. A chapter with no heading gets one made from its file name
  (`02-the-storm` reads "The storm"); the check points that out too.
- **Links between chapters:** `[the storm](entry:02-the-storm)` jumps to that chapter, and
  `[the wreck](entry:02-the-storm#wreck)` to a heading in it; `entry:text#anchor` reaches a heading in `text.md`.
  **Back** (or Backspace) returns to where you were.
- **Bookmarks** work as in any book, across chapters.

A book of `text.md` alone reads exactly as it always has.

**Translating a book in chapters:** give each translated chapter the same file name as the `en_us` one
(`ko_kr/02-the-storm.md`, not `ko_kr/02-pokpung.md`); file names are never shown, the heading is. As with every file,
each chapter falls back to `en_us` on its own, so a translation that has only some chapters reads the rest in English,
each in its place in the order. A translated chapter with a name `en_us` doesn't have would be a chapter of its own in
every language (English readers would see it too), so the check points it out.
