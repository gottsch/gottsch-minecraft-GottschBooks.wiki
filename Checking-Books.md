`/gottschbooks check` reads every book the game has loaded, your resource packs' included, and lists what is wrong
in chat, file by file. `/gottschbooks check mymod:guide` checks one book. Anyone can run it: books are client
assets, so it checks what your game has loaded, and changes nothing. Press F3+T after fixing a file, then check
again.

It finds:

- items, pictures, recipes, images and mobs that don't exist, and components that don't parse
- recipes with nothing to draw (their ingredients are worked out in code)
- `entry:` links to entries that aren't there, or to a `{#anchor}` the entry doesn't have, and a lore book's links
  to anything but its chapters and `text.md`
- fonts that aren't there
- entries whose `category` has no `categories/<id>.md`
- `items:` values that aren't items or item tags, a `lookup` other than `carried`, `always` or `never`, a
  `lookup_from` other than `all`, `items` or `none`, and `lookup_from: items` with no `items:`
- a vanilla `icon` in a manual about a mod's items, when the entry shows that item nowhere else, since it answers
  lookups for every one of that item
- fenced blocks the reader doesn't know (` ```chart `), which show as plain lines
- table rows with too few or too many cells, icons after a cell's text, and empty tables
- a `pages` value, or a `{page:...}` style, other than `single` or `spread`
- a manual with no `_index.md`, a lore book with no `text.md` and no chapters, and a `skin` missing any of its three
  textures
- a lore book's files that aren't `text.md` or a [chapter](Chapters), chapters sharing a number, chapters with no
  heading, a translated chapter whose name `en_us` doesn't have, and a book in chapters with no `title:`

It checks every language a book has. The first 10 problems are shown in chat; click a file to copy its path. Every
problem goes to the log and to a report, `logs/gottschbooks-check.txt` in the game folder, grouped by file.
**[Open report]** after the summary opens it in your text editor, and **[Copy]** copies the whole report, ready
to paste into an AI chat or an issue. Each check replaces the report.

## In your build

The checks that need no game also run in your Gradle build or CI, so a broken link or a bad table fails the build
instead of waiting for someone to open the book. The checker ships in the Gottsch Books jar; give it one or more
resource roots (folders holding `assets/`, a later one replacing an earlier one's files as a resource pack does):

```groovy
// gradlew checkBooks (and gradlew check, or build) checks every book under src/main/resources
tasks.register('checkBooks', JavaExec) {
    group = 'verification'
    description = 'Checks the Gottsch Books books for mistakes the parser can see'
    // holds the Gottsch Books jar (implementation or compileOnly) and the Minecraft classes its parser uses
    classpath = sourceSets.main.compileClasspath
    mainClass = 'mod.gottsch.neo.gottschbooks.core.lint.BookLint'
    args file('src/main/resources').absolutePath
}
tasks.named('check') { dependsOn 'checkBooks' }
```

On Forge 1.20.1 the class is `mod.gottsch.forge.gottschbooks.core.lint.BookLint`. It prints each problem as
`file: message`, as the in-game check logs them, then how many it found, and fails the task (exit code 1) if there
are any.

It finds what the files alone show: unknown `pages`, `lookup` and `lookup_from` values and `lookup_from: items`
without `items:`; `entry:` links to entries, chapters or anchors that aren't there; entries whose `category` has no
`categories/<id>.md`; unknown fenced blocks; table rows with the wrong number of cells, icons after a cell's text and
empty tables; `{page:...}` styles; a manual with no `_index.md` or a lore book with no `text.md` and no chapters; a
lore book's chapter problems (bad file names, shared numbers, no heading, names `en_us` lacks, no title); item
references, tags and ids that aren't written right; and file names the game won't load (capitals,
spaces). Whether an item, recipe, image, mob, font or skin texture exists needs the game: run
`/gottschbooks check` for those.
