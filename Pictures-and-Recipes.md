![Recipes as a manual draws them](https://raw.githubusercontent.com/wiki/gottsch/gottsch-minecraft-GottschBooks/images/recipes.png)

## Illustrations

```markdown
![caption](item:minecraft:diamond)
```

A picture on a line of its own: an item drawn at about 1.5x, with the caption under it (with no caption, the
item's own name, so it translates by itself). Hover over it for the item's tooltip. Works in lore books and manuals.

The part before the first `:` is the **illustration scheme**. `item` is built in. A mod can add its own for stacks
that aren't just an item id, such as Magic Treasures' named jewelry (`preset:magictreasures:ring_of_life_death`).
See [Depending on Gottsch Books](For-Mod-Developers).

If the item doesn't exist, the page shows `[item ns:id?]` in its place and the log says why.

## Items with components

An item reference (an illustration, a spotlight, an `icon`) may end with the item's data in `/give` syntax, for items
that differ by more than their id: potions, enchanted books, dyed leather, player heads, a mod's item variants. On
NeoForge that's components in `[...]`; on Forge 1.20.1 it's NBT in `{...}`. Minecraft has changed how some components
are written, so a book moved from 1.21.1 may need a few rewritten; `/gottschbooks check` finds them.

```markdown
![Healing](item:minecraft:potion[potion_contents={potion:"minecraft:healing"}])     (NeoForge)
![Healing](item:minecraft:potion{Potion:"minecraft:healing"})                       (Forge 1.20.1)
```

NeoForge 26.1.2, then 1.21.1, then Forge 1.20.1:

````markdown
```spotlight minecraft:enchanted_book[stored_enchantments={"minecraft:mending":1}]
```
````

````markdown
```spotlight minecraft:enchanted_book[stored_enchantments={levels:{"minecraft:mending":1}}]
```
````

````markdown
```spotlight minecraft:enchanted_book{StoredEnchantments:[{id:"minecraft:mending",lvl:1s}]}
```
````

```markdown
icon: minecraft:leather_chestplate[dyed_color=11546150]                             (NeoForge 26.1.2)
icon: minecraft:leather_chestplate[dyed_color={rgb:11546150}]                       (NeoForge 1.21.1)
icon: minecraft:leather_chestplate{display:{color:11546150}}                        (Forge 1.20.1)
```

Anything `/give` accepts works, so the easiest way to write one is to get a `/give` command working in game and copy
the part after the player name. Hover over the picture to check the result: the tooltip is the item's own. A book
that uses them needs its own text for each version, since the two syntaxes differ.

They work on plain item ids and `item:`. A mod's own scheme, such as `preset:`, ignores them and logs a warning. If
they don't parse, the page shows `[item ...?]` and the log gives the game's own error message.

## Fenced blocks

A fenced block names the kind and its argument on the first line. Its body is ordinary book text, drawn under it.
Fenced blocks work in lore books and manuals.

````markdown
```spotlight magictreasures:topaz
The most common gem.

**Tier:** {dark_red}1{}
```
````

| Block | Argument | Shows |
|---|---|---|
| `spotlight` | an item (components allowed), or `scheme:ns:id` | the item at 2x in a frame, with a tooltip |
| `recipe` | a recipe id | the recipe laid out for its block (below), and the result. Ingredients that accept several items cycle through them |
| `image` | `ns:textures/....png`, then optionally `width height` | the image, scaled to fit the page (256x256 assumed without a size) |
| `entity` | an entity id, then optionally a scale above 0 up to 1: `mymod:golem 0.7` | the mob, slowly turning |

An `entity` block sizes the mob by its model, not its hitbox, so antlers, branches or a tall hat fit. A scale, such as
`0.7`, draws it smaller still, with its feet on the same floor.

Put a `## Heading` right before a block to give it a title: the heading and the block are kept on the same page. If
the item, recipe, image or mob doesn't exist, the page shows `[recipe ns:id?]` in its place and the log says why.
`/gottschbooks check` finds all of them at once (see [Checking a book](Checking-Books)).

A `recipe` block draws each kind of recipe the way its block does:

| Recipe | Shows |
|---|---|
| crafting (shaped or shapeless) | a 3x3 grid |
| smelting, blasting, smoking, campfire | the input with the furnace, blast furnace, smoker or campfire under it, and the cooking time under the arrow |
| stonecutting | the input with the stonecutter under it |
| smithing | template, base and addition, with the smithing table under them |
| anything else, a mod's machine included | its ingredients, three to a row, with the block the mod names as its station under them |

A recipe that works out its ingredients in code, such as dyeing armour or cloning a book, has nothing to draw and
shows as missing.
