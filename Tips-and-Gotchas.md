- **A manual's server entry should say `"track_reading": false`.** Otherwise reading the manual counts toward
  `all_in` and "read any book" advancements meant for your lore books. Without `give_on_first_join` or
  `announce_on_first_join` a manual needs no entry at all.
- **Item names are lang keys, not book text.** The server can't read assets, so a book's item name comes from
  `book.<namespace>.<path>` in a language file (or the stack's own name), not from the book's `title:`.
- **Skins:** a book's own cover, page and ornament textures; see [Skins](Skins).
- **Escaping:** text that starts a line with `#`, `>`, `-`, `1.` or `![`, or uses `*` or `{` literally, needs a `\`
  in front.
- **Lists carry on:** a plain line straight after a list item joins that item. Leave a blank line to start a new
  paragraph.
- **Reloading:** books load with the other assets, so F3+T reloads them in game while you write. Then run
  [`/gottschbooks check`](Checking-Books).
