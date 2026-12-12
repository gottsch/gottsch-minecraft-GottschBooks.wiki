- **An item:** `gottschbooks:book` (no code), or your own `BookItem` (see the [quick starts](Getting-Started#quick-start-a-lore-book)). Its client side opens
  the reader; its server side records the read. Any `BookItem` takes its name from the lang key
  `book.<namespace>.<path>` (a `/` in the path becomes `.`) when a language file has it.
- **Client code:** `GottschBooksClient.open(book)`, `open(book, iconStack)`, `open(book, "entry#anchor")` for a
  manual, or `open(book, "entry", stack)` to open an entry on the page that shows the stack (closing it returns to
  the screen that was open). Client only: call it from a screen, a keybind or the client branch of `Item#use`.
- **A command:** `/gottschbooks open <players> <book> [entry]` (operators). Handy for tutorials and command
  blocks.

## On a lectern

Any `BookItem` stack that names a book, `gottschbooks:book` or a mod's own book item, goes on a vanilla lectern,
like a written book: use it on an empty lectern. No tag is needed.

- **Reading:** right-clicking the lectern opens the book for that player in the reader, instead of vanilla's lectern
  screen. A manual opens where that player left it. It counts as reading the book, for the `gottschbooks:book_read`
  trigger (when the book's entry tracks reading), and for the vanilla "Interactions with Lectern" statistic.
- **Taking it off:** sneak and right-click the lectern with both hands empty. The book goes into your inventory, or
  drops at your feet when it's full. (The reader has no Take Book button, so this stands in for vanilla's.) Sneaking
  with something in hand does what it does on any lectern: nothing to the book.
- **Breaking the lectern** drops the book, still the same book.
- **Redstone:** vanilla's comparator signal follows a written book's page, but the server doesn't know which page a
  player is reading, so a lectern holding a Gottsch Books book gives a steady signal instead, the same however far
  anyone reads. There is no page-turn pulse.
