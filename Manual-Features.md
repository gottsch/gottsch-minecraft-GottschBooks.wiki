What every book and manual does for its readers, and what you can set.

## Search

Every manual has **Search** above the book (or Ctrl+F). The player types, and the search page lists the entries
that mention every word typed, ignoring case, each with a line of its text around the word. Entries whose title has
the words come first, then those that mention them most. A click (or Enter, for the first) opens the entry on the
page where the word is, and **Back** returns to the results.

Search reads titles, paragraphs, headings, list items, table cells, captions, and the names of spotlighted and
illustrated items, in the player's language. Locked entries are never found. There is nothing to write for it, but
the words players will search for (an item's name, a mob's) are worth having in the text.

## New entries

An entry the player hasn't opened yet has a small red dot after its name on the contents, and so does its
category; search results show it too. Under the manual's title, *New entries: 5* counts them, with a **Mark all
read** link for a player who already knows the mod. An entry added in a mod's update shows as new, so players find
what changed. What a player has opened is kept on their computer, in `gottschbooks/reading.json` in the game
folder, for every world alike; deleting the file makes every entry new again. There is nothing to write for it.

## Locked entries

`advancement: ns:id` in an entry's front matter hides the entry until the player has that advancement: it isn't on
the contents, search never finds it, the item lookup never answers with it, and an `entry:` link to it does nothing
yet. The advancement must be one the client is told about, which means one with a `display` (vanilla
sends the client nothing about advancements without one, such as recipe unlocks).

When the player earns the advancement, a toast says so, drawn like an advancement's: the book's icon, *New in A
Field Guide to the Overworld*, and the entry's title (cut short to fit). When several entries of one book unlock at
once, one toast counts them, *3 new entries*. While it shows, its second line takes turns with *Press B to read*, and
pressing the item lookup key (**Look Up Item in a Manual**, B by default) with no screen open opens the manual at
the entry, the first in contents order when there are several. Toasts only come for manuals the player can read: in
their inventory, or `lookup: always` in book.md. Advancements the player already has when they join a world
show no toasts. Players who don't want them set `unlockToasts = false` in `config/gottschbooks-client.toml`. There
is nothing to write for them beyond `advancement:`.

## Bookmarks

Any page of a lore book or a manual entry can be bookmarked: **Bookmark** above the book (or Ctrl+D) marks the pages
showing, and **Remove bookmark** takes it off again. Each bookmark is a coloured ribbon out of the book's right
edge; hovering shows where it goes (the entry, and the first words of its page), a click opens it, and a right-click
removes it. A book keeps up to 10. Pages reflow with the window's size, so a bookmark remembers the paragraph (or
picture, or table) its page starts with, not a page number. Bookmarks are kept with the "new" marks, in
`gottschbooks/reading.json`. There is nothing to write for them.
