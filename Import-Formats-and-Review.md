## Import workflow and review

Choose **Convert server import folder** for another mod’s quest definitions. If you already have a Waybound ZIP, use [Portable ZIP on this device](Themes-and-Portable-Packs#import-a-waybound-zip). To bring over existing FTB players too, keep their [world and team saves](Importing-FTB-Quests#bring-across-player-and-team-progress).

### Convert another quest format

1. Back up the world and export the current draft.
2. Copy the source definitions into a named folder under the server’s `config/waybound/imports/`. In singleplayer, use the game instance. Include the source language files, reward tables and relevant scripts.
3. As an operator, open **Settings → Enable quest editing** in the Quest Book. Open **Pack creator → Import quests → Convert server import folder** and choose the source format and folder.
4. Select all chapters or a smaller batch, then inspect the preview and diagnostics.
5. Apply the reviewed conversion to the draft and select **Validate**. When ready, choose **Publish**. Select **This world only** to use the book in this save, or **This world and new worlds** to also create `config/waybound/quests/pack.json` for your modpack.

Applying a conversion gives you an editable draft. **Publish** lets you choose its destination. Turn on **Work in a draft** to keep these edits private when you exit the editor with **Done**. Chapter selection brings in missing prerequisites, including those in other chapters. The original source files are retained. For an existing FTB world, activation can also start the [automatic progress handover](Server-Administration#migrating-existing-ftb-progress).

### Review missing content

The FTB importer checks the current world’s installed items, tags, entities, blocks, biomes, structures, dimensions and advancements. Its preview names affected quests and records each correction.

- **Missing rewards** are omitted while working rewards remain. Weighted tables preserve the missing prize’s chance as an empty outcome.
- **Missing objective targets** are removed during reviewed import, and the affected quest pays no rewards. Working objectives and valid item alternatives remain. If none survive, the quest receives a manual check so players can continue.
- **Scripted rewards.** If a complete scan finds no matching or potentially matching server handler, Waybound omits just that payout. An incomplete scan or a matching script that fails to register still needs review. [Bring across an FTB book](Importing-FTB-Quests#read-the-review-report).
- **Unsupported mechanics, commands or providers** keep an actionable diagnostic. A structurally valid book can activate with those individual quests unavailable. Their prerequisites remain in effect.

Invalid structure, cycles, permissions, identity conflicts and size limits still block activation. Cosmetic warnings can use a fallback icon while preserving gameplay. Read each preview before applying it.

### Reimport after a pack update

Preview the same source chapters again when missing content returns or the book changes. The importer can restore matching original objectives and rewards, add artwork and translations, and update chapter visibility from the source. Edits to objectives, payouts or artwork protect that content from replacement.

Use **Follow FTB visibility on reimport** to follow later chapter visibility changes. A manually edited **Show in player journal** setting takes precedence. **Replace missing resources** offers a preview of deliberate ID and namespace substitutions.

### Limits

A pack supports up to **8,192 quests**, with a **16 MiB** pack JSON limit and separate bounds on entries and transfer pages. Chapter batching divides review work while retaining the whole-book limits. Content mods, resource packs and scripts needed by the quests must be present in the destination installation.

[Format-by-format support](Import-Formats-and-Review#supported-import-formats) · [Portable Waybound ZIPs](Themes-and-Portable-Packs#portable-packs-and-artwork) · [FTB progress migration](Server-Administration#migrating-existing-ftb-progress)

## Supported import formats

See what each adapter preserves and which source-specific systems require review.

### Choose the source format, not the modpack name

| Format | Supported conversion and boundaries |
| --- | --- |
| FTB Quests | SNBT and JSON5 books, chapters/groups, stable identities, positions, supported visibility/dependencies, ordered tasks, native item/XP rewards and supported individual/team/automatic/table policies. Includes named visual presets, chapter artwork and item models, supported server reward scripts, Task Screen energy delivery and supported taskless milestones. Unsupported mechanics retain diagnostics. |
| Questlog | Supported text, chapters, item icons, crafting/kills/visits, prerequisites, highest full-inventory counts, item/XP rewards, command settings, automatic/single-choice/weighted rewards. Unknown activation, failure, repetition and complex matching rules require review. |
| Odyssey / Heracles | Supported inventory, XP, biome/structure, statistics, item/block interactions, dimension transitions, kill and advancement tasks, with item/XP and single-choice rewards. Supported one-of item composites and rich descriptions are preserved. Shared Heracles quests use Party progress with individual rewards. Automatic consumption and unsupported composite or repeat rules require review. Existing Heracles player progress is not migrated. |
| HQM (review) | Supported item/check/kill/advancement groups become sequential stages with Party ownership; supported item and single-choice rewards. **Hardcore lives, delivery blocks**, signed reputation and unmatched repeat/location rules remain blocked. Legacy binary files are unsupported. |
| MCA Quests (review) | Supported tasks and item/pool rewards are proposed. **NPC giver, relationship and offer systems** keep affected quests unavailable for review. Their original requirements stay recorded. |
| Boundless | Basic kill, advancement, checkmark, observation and item/XP definitions. Collection consumption, repetition, rejection, NPC and skill rules may need review. |
| Advancements / DarkQuesting | Follows the original installed advancement. **Keep its datapack/mod installed**. The importer does not duplicate or execute original reward functions. |

### Keep source context

Copy the complete FTB `lang/` folder, including split translation files, and any reward tables. The in-game journal uses the player’s selected language where translations are available. The browser map uses the default book text.

Select the original loader for fluid tasks. Forge and NeoForge source files use **1,000 units per bucket**; Fabric uses **81,000**. The source scale is needed to preserve quantities. Supported custom reward callbacks require the pack’s server scripting engine, dependencies and registered handler.

The [import review](Import-Formats-and-Review#import-workflow-and-review) explains missing objectives, omitted payouts and restoration on reimport. Pack scripts that directly load FTB classes need author updates when FTB is removed.

### Inventory semantics stay explicit

FTB rules preserve the highest counts held by one eligible player. `ftb_main` uses main inventory and `ftb_all` includes supported equipment. `highest_all` also keeps the per-player maximum. `current_main` and `current_all` use current counts, with task latching only where configured. Counts remain per player.

Item components/NBT remain version-specific. A structural conversion pass does not prove the destination pack contains every resource or that every source quest is playable. Re-import into a disposable draft to test newer conversion support; existing live imports are not rewritten automatically.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
