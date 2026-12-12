Have docs, a wiki or a README already? An AI can turn them into a whole manual, or write a lore book from your notes. Any chat AI will do, free plans included.

**What you need:** the **AI kit** (`gottschbooks-ai-kit-<version>.zip`), an additional file under each release on CurseForge and Modrinth. It holds `AI-INSTRUCTIONS.md`, the scripts and a how-to. The instructions are also [in the repository](https://github.com/gottsch/gottsch-minecraft-GottschBooks/blob/26.1.2-main/AI-INSTRUCTIONS.md).

1. **Start a chat.** Attach `AI-INSTRUCTIONS.md`, your docs, and a list of your item and recipe ids (your `en_us.json` lang file and recipe folder will do). Say what you want, and for which version: "a manual for my mod, for NeoForge 26.1.2". The version matters, because item data is written differently in each.
2. **Ask for the outline first:** the categories and entries. Fix it before any files are written. Then ask for one category per reply, so no reply gets cut off.
3. **Save each reply** as a text file, then let the script write the files into place:

   ```
   python split-book.py answer1.txt answer2.txt --out path/to/src/main/resources
   ```

   On Windows without Python:

   ```
   powershell -ExecutionPolicy Bypass -File split-book.ps1 answer1.txt answer2.txt -Out path\to\src\main\resources
   ```

   Add `--dry-run` (`-DryRun`) to see the list of files first. For a modpack without a mod, point it at your resource pack, then move the `data/` folder into your datapack.
4. **Check it in game:** press F3+T and run `/gottschbooks check`. Click **[Copy]** and paste the report back into the chat for the AI to fix. See [Checking Books](Checking-Books).

The AI lists every place it needed an id it didn't have, instead of making one up. Read what it wrote before you ship it: it can still get your mod's facts wrong.
