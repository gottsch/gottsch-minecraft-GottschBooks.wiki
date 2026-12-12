## Commands

| Command | Who | What it does |
|---|---|---|
| `/gottschbooks get <book>` | any player | puts a book in your inventory, if its [server entry](Server-Entries-and-Advancements) gives or announces it on first join |
| `/gottschbooks open <players> <book> [entry]` | operators | opens a book on those players' screens |
| `/gottschbooks check [book]` | any player | lists the mistakes in the books your game has loaded; see [Checking Books](Checking-Books) |
| `/gottschbooks lookup hint on` / `off` | any player | shows or hides the lookup line in item tooltips. The key works either way |

A `<book>` is an id such as `mymod:guide`.

To give any book, use the library's own item:

```
/give @p gottschbooks:book[gottschbooks:book="mymod:guide"]       (NeoForge)
/give @p gottschbooks:book{"gottschbooks:book":"mymod:guide"}     (Forge 1.20.1)
```

## Client config

`config/gottschbooks-client.toml`, for each player:

| Setting | Default | Meaning |
|---|---|---|
| `lookupHint` | `true` | show the lookup line in item tooltips |
| `lookupHintUntilRead` | `true` | hide the line for an item once you've opened the entry that explains it |
| `unlockToasts` | `true` | show a pop-up when an advancement unlocks entries in a manual you can read |

## Server config

`serverconfig/gottschbooks-server.toml`, in the world's folder:

| Setting | Default | Meaning |
|---|---|---|
| `announceBooks` | `true` | tell players about books marked `announce_on_first_join`. Books given on first join are still given when this is off |

To switch off one book, override its [server entry](Server-Entries-and-Advancements) in a datapack with `"disabled": true`.
