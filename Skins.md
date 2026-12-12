Every book can have its own look: a leather cover for a field manual, sea-blue for a ship's log, black and silver for
a necromancer's grimoire. Put three textures in a folder of your resource pack and name the folder in book.md:

```markdown
---
mode: manual
skin: mymod:textures/gui/my_book
---
```

| File | Size | What it draws |
|---|---|---|
| `cover.png` | 32x32 | the cover around the pages, and the gutter between them |
| `page.png` | 32x32 | each page |
| `ornament.png` | 21x5 | the flourish between `---` sections |

`cover.png` and `page.png` are nine-slices: the corners are drawn as they are, and the edges and middle are tiled (never
stretched) to fit any window. The cover keeps an 8-pixel border and the page a 5-pixel one, so draw the frame within
those borders and keep the middle a pattern that tiles. The text keeps its own ink colours, so keep the pages light.

The easiest start is a copy of the default skin, `assets/gottschbooks/textures/gui/book/` in the Gottsch Books jar,
recoloured. The example *Lighthouse Keeper's Journal* does just that, in sea blue
(`src/example/resources/assets/example/textures/gui/sea_book/`). Without `skin:` the default is drawn. A skin needs
all three files: a missing one shows as Minecraft's purple-and-black missing texture, and `/gottschbooks check` names
it.
