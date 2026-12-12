The text is a client asset, so the server only knows a book exists if it has a **server entry**, a datapack file at
`data/<ns>/gottschbooks/book/<book>.json`. `{}` is a whole entry; every field is optional:

```json
{
  "disabled": false,
  "track_reading": true,
  "give_on_first_join": false,
  "announce_on_first_join": false,
  "item": "gottschbooks:book"
}
```

| Field | Default | Meaning |
|---|---|---|
| `disabled` | `false` | switch the book off: it's no longer tracked, counted or given (a pack can do this to your book) |
| `track_reading` | `true` | reading it is recorded and counts for the advancement trigger below. Set `false` for a manual |
| `give_on_first_join` | `false` | each player gets the book once, the first time they join after the entry exists (so a book added to a running world reaches existing players too) |
| `announce_on_first_join` | `false` | instead of giving the book, tell each player about it once, in chat, with a **[Get it]** link (see below). Ignored when `give_on_first_join` is on |
| `item` | `gottschbooks:book` | the item given: any `BookItem`, such as your mod's own manual item |

## Announcing a book instead of giving it

Many players don't want a stack of manuals pushed into their inventory, but they can't use a manual they don't know
about. `"announce_on_first_join": true` tells each player once, on their first join after the entry exists:

> **A Field Guide to the Overworld** is available. **[Get it]**

Clicking **[Get it]** runs `/gottschbooks get <book>`, which any player may use, operator or not, for a book whose
entry gives or announces it on first join (so a player who lost a given book can get another). A player who
already carries the book isn't told. To word the line yourself, say where else the book comes from, add a lang line
`book.<namespace>.<path>.announce`, with `%s` for the book's name; the link is added after it:

```json
"book.mymod.manual.announce": "%s is in the Tools tab, or craft one from a book and a bone."
```

A server owner can turn every announcement off with `announceBooks = false` in the world's
`serverconfig/gottschbooks-server.toml`. That only silences announcements; books given on first join are still
given.

With an entry, reading the book from a `BookItem` or a lectern records it for the player and fires the
`gottschbooks:book_read` advancement trigger:

```json
{
  "criteria": {
    "read": {
      "trigger": "gottschbooks:book_read",
      "conditions": { "books": "#mymod:diaries" }
    }
  }
}
```

| Condition | Matches when the player has read |
|---|---|
| (none) | any book |
| `"book": "mymod:old_diary"` | that book |
| `"books": "#mymod:diaries"` | every enabled book in that tag |
| `"all_in": "mymod"` | every enabled book in that namespace |

Book tags live at `data/<ns>/tags/gottschbooks/book/<tag>.json` (`{"values": ["mymod:old_diary", ...]}`).
