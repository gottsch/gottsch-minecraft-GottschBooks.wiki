A book is entirely data: a resource pack holds its text and art, and a datapack holds its server entry. To put it in
players' hands, use the library's own item, `gottschbooks:book`, which opens whatever book its stack names:

```
/give @p gottschbooks:book[gottschbooks:book="mymod:guide"]       (NeoForge: a data component)
/give @p gottschbooks:book{"gottschbooks:book":"mymod:guide"}     (Forge 1.20.1: stack NBT)
```

- **Give it on first join:** `"give_on_first_join": true` in the book's [server entry](Server-Entries-and-Advancements).
- **Announce it on first join:** `"announce_on_first_join": true` tells each player once, in chat, with a
  [Get it](Server-Entries-and-Advancements#announcing-a-book-instead-of-giving-it) link, instead of giving it.
- **Put it in loot:** a loot table entry for `gottschbooks:book` with a `set_components` function setting
  `"gottschbooks:book": "mymod:guide"` (on 1.20.1, `set_nbt` with `{"gottschbooks:book":"mymod:guide"}`).
- **Name it:** a lang line `"book.mymod.guide": "My Guide"` in your resource pack, or on the stack (`item_name` on
  NeoForge, a `display` name on Forge 1.20.1).
- **Open it from a command block or function:** `/gottschbooks open @p mymod:guide`.
- **Put it on a lectern:** use the book on an empty lectern, and anyone can right-click it to read it (see
  [On a lectern](Opening-Books-and-Lecterns#on-a-lectern)).

So a modpack can ship its own guide with no mod at all. A mod only needs code for an item of its own (its own
model, name and creative tab), which the [quick starts](Getting-Started#quick-start-a-lore-book) show.
