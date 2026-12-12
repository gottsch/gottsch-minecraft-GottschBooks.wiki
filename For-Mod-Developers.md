**Your books are part of the game** (the item must exist): nest the library in your jar and require it.

NeoForge 26.1.2 (ModDevGradle; for 1.21.1, `gottschbooks-neoforge-1.21.1`):

```groovy
jarJar(implementation("gottsch:gottschbooks-neoforge-26.1.2")) {
    version { strictly "[1.0,2.0)"; prefer "1.0.0" }
}
```

Forge 1.20.1 (ForgeGradle 6): `jarJar.enable()`, then

```groovy
implementation fg.deobf("gottsch:gottschbooks-forge-1.20.1:1.0.0")
jarJar(group: 'gottsch', name: 'gottschbooks-forge-1.20.1', version: '[1.0,2.0)') { jarJar.pin(it, '1.0.0') }
```

and ship the `jarJar` task's jar. Then declare the dependency in your mods.toml with the same range (`type="required"`
on NeoForge, `mandatory=true` on Forge).

**Only a manual** (the mod works without it): don't nest it. Compile against it (`compileOnly`), add a dev-only
runtime copy, and declare it optional with the same range. Register your manual item as a plain `Item`, and call
into Gottsch Books only after `ModList.get().isLoaded("gottschbooks")`, from a class that is loaded only then.

**Your own illustration scheme:** register it from your mod constructor:

```java
Illustrations.register("preset", id -> MyApi.createNamedStack(id));   // Optional<ItemStack>
```

Then `![](preset:mymod:some_id)`, ` ```spotlight preset:mymod:some_id ` and `icon: preset:mymod:some_id` all work.
An empty result leaves the picture out; an exception is logged and never breaks the book.
