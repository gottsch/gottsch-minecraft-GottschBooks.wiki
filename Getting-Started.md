Pick the kind of book you want, then follow its quick start. Making a guide for a modpack, with no mod? See [Books Without Code](Books-Without-Code) too.

## Two kinds of book

| | Lore book | Manual |
|---|---|---|
| Text | one file (or a file per chapter), read front to back | many entries, in categories |
| Opens on | a title page: icon, title, author | the contents: landing text, then each category's entries |
| Getting around | turning pages, bookmarks; with chapters, the chapter list, links, Back, Contents | clicking entries, links, Back, Contents, Search, bookmarks |
| Extras | illustrations, spotlights, recipes, images, mobs | the same, plus entries locked behind advancements |

Both flow their text onto as many pages as the window needs, one or two pages at a time, so no text runs off a page
in any language or window size.

## Quick start: a lore book

Three things: the text, a server entry, and an item to read it with. (Without code, use `gottschbooks:book` instead of
your own item: see [No code needed](Books-Without-Code).)

**1. The text:** `assets/mymod/books/old_diary/en_us/text.md`

```markdown
---
title: An Old Diary
author: A Lost Traveller
---

The first day. The road was longer than the map said.

---

The second day. I found a ring in the river.

![](item:minecraft:gold_ingot)
```

**2. The server entry:** `data/mymod/gottschbooks/book/old_diary.json` containing just `{}`. It lets the server
count the book toward advancements (see [The book on the server](Server-Entries-and-Advancements)).

**3. The item:** a `BookItem`, with the book on the stack:

```java
public static final DeferredItem<BookItem> DIARY = ITEMS.registerItem("old_diary",
        properties -> new BookItem(properties, Identifier.fromNamespaceAndPath("mymod", "old_diary")));
```

(On 1.21.1, `ITEMS.register("old_diary", () -> new BookItem(new Item.Properties(), ...))` with a `ResourceLocation`.)

On 26.1.2 the item also needs a definition, `assets/mymod/items/old_diary.json`, or it shows as a missing model, with
nothing in the log:

```json
{"model": {"type": "minecraft:model", "model": "mymod:item/old_diary"}}
```

Right-click it and the book opens. One item can also stand for many books: register a plain
`new BookItem(properties)` and give each stack its book with `Books.of(item, bookId)`.

## Quick start: a manual

**1. Turn manual mode on:** `assets/mymod/books/guide/book.md`

```markdown
---
mode: manual
icon: mymod:guide
---
```

**2. The title and landing text:** `assets/mymod/books/guide/en_us/_index.md`

```markdown
---
title: My Mod Guide
---

Everything you need to know about My Mod.
```

**3. A category:** `assets/mymod/books/guide/en_us/categories/basics.md`

```markdown
---
title: Basics
icon: minecraft:crafting_table
sort: 1
---

Where to start.
```

**4. An entry:** `assets/mymod/books/guide/en_us/getting_started.md`

````markdown
---
title: Getting Started
category: basics
icon: mymod:widget
sort: 1
---

Craft a widget first. See [Widgets](entry:widgets#crafting).

## The Widget {#widget}

```spotlight mymod:widget
Your first widget. It does **everything**.
```
````

**5. An item:** a `BookItem` for `mymod:guide`, registered as in [the lore book's](#quick-start-a-lore-book), or no
code: `gottschbooks:book` with `"give_on_first_join": true` (see [No code needed](Books-Without-Code)).

A manual needs a server entry only to be given on first join, and then it should say `"track_reading": false` (see
[Tips and gotchas](Tips-and-Gotchas)).
