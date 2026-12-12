While a player carries a manual, hovering over an item in any inventory adds a line to its tooltip naming the key
and the manual, *[B] A Field Guide to the Overworld*, and pressing the key opens the manual at that entry, on the page
that shows the item. Closing the book goes back to the inventory. The key is **Look Up Item in a Manual** under
Controls; the line shows whatever it is bound to, and unbinding it removes the line. The line is one line at most (a
long title is cut short), and is left out while SHIFT is held, which many mods use for a long detail view; the key
works either way.
Once a player has opened the entry that explains an item, the line goes away for that item, since they know where
to look; the key still works (`lookupHintUntilRead = false` in `config/gottschbooks-client.toml` keeps the line).
Players who no longer need the line can hide it with `/gottschbooks lookup hint off` (or `lookupHint = false` in
`config/gottschbooks-client.toml`) and still press the key; `/gottschbooks lookup hint on` brings it back.

An entry explains an item when it has:

1. a `spotlight` of the item, or
2. a `recipe` that makes it, or
3. the item as its `icon`, or
4. the item in its `items:` front matter.

When several entries could answer, that is also the order of preference; after that, the first in the contents
wins. `items:` is for things explained in plain text, and takes tags too:

```markdown
---
title: Tools
icon: minecraft:iron_pickaxe
items: #minecraft:pickaxes, #minecraft:axes, minecraft:shears
---
```

**An icon only for show.** An entry's icon and spotlights answer lookups too, so a torch on a "Bring Light" entry
sends every torch in the game to it. `lookup_from: items` makes the entry answer only for what its `items:` lists;
`lookup_from: none`, for nothing. Put either in book.md to make it every entry's default, and let an entry say
`lookup_from: all` to answer for everything it shows again:

```markdown
---
title: Bring Light
icon: minecraft:torch
lookup_from: items
items: dungeons2:wall_lantern, dungeons2:brazier
---
```

`/gottschbooks check` points out a vanilla icon in a manual about a mod's items, when the entry shows that item
nowhere else.

**One kind of an item.** An id written with components answers only for stacks that have them, and comes before any
entry for the plain item, whatever its rank. So a general *Maps* entry can spotlight `minecraft:filled_map` while a
*Dungeon Maps* entry answers for the maps a mod marks:

```markdown
items: minecraft:filled_map[custom_data={D2DungeonMap:{}}]
```

To match, each component written must be on the hovered stack with the same value, except `custom_data`, which
need only *contain* what is written: the tags listed, with the same values, any others ignored (nested compounds
the same way; a list matches when the stack's list holds each listed element). `!component` means the stack must
not have it. A plain id answers for every stack of the item. The same goes for icons and spotlights written with
components, and the key opens the entry at the spotlight of that very kind when it has one.

Locked entries never answer, so a lookup can't give away an entry before its advancement. `lookup: always` in
book.md answers without the manual in the inventory, which suits a manual opened by a plain item or a command;
`lookup: never` turns lookups off for a book. Only manuals answer, never lore books.
