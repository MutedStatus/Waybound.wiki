## Import workflow and review

Start in **Pack creator → Import quests**. Use the [FTB walkthrough](Importing-FTB-Quests#bring-across-the-book) for an installed FTB book, or choose [Waybound ZIP](Themes-and-Portable-Packs#import-a-waybound-zip) for a portable export. To move FTB players too, keep their [world and team saves](Importing-FTB-Quests#bring-across-player-and-team-progress).

### Convert another quest format

1. Back up the world and export the current draft.
2. Keep the chapters, language files, reward tables and source context together under `config/waybound/imports/<book>/` on the server. In singleplayer you can also drop an FTB folder or data ZIP onto the importer.
3. Open **Settings → Pack creator → Enable quest editing**. With editing and import access, choose **Import quests** in Pack creator. Use **Other books** to change sources. Check the format and original loader.
4. Choose the chapters and where to place them. Preview Story, Quests or a merge with an existing chapter. Check any prerequisites added to the selection. Waybound warns if incompatible chapters need to stay separate.
5. Inspect the **Ready**, **Adapted** and **Locked** groups. Compare **This import** with **Already in draft**. Search the details by title, ID or message. **Accept** saves the reviewed conversion to a draft. **View quests** shows the tree and **Copy path** gives the full report location on the server.

Preview and conversion run in the background. Cancel if you picked the wrong source. If a file, permission or draft changes during the preview, check access and start a new preview. Use **Draft mode** while you work. Choose **Check for problems**, then **Publish** for the current world or for new worlds too. Publication can start the [automatic FTB progress handover](Server-Administration#migrating-existing-ftb-progress).

### Review missing content

The FTB importer checks the current world’s installed items, tags, entities, blocks, biomes, structures, dimensions and advancements. Its preview names affected quests and records each correction.

- **Keep originals locked** is the default. Fix the missing mod, tag or rule and preview again. A usable item alternative can keep a task working. Inspect every reported change. If the FTB source was already a placeholder without a definition, obtain a corrected source.
- **Simplify missing tasks** is optional. Review the number of affected quests before accepting. This can replace a requirement with a tick box and withhold its rewards. Keep a copy of the original. After installing the missing content, save the draft and check **Pack creator** for the option to restore originals. Eligible withheld rewards can be rebuilt without clearing earlier claims.
- **Scripted rewards.** If a complete scan finds no matching or potentially matching server handler, Waybound omits just that payout. An incomplete scan or a matching script that fails to register still needs review. [Bring across an FTB book](Importing-FTB-Quests#read-the-review-report).
- **Unsupported rules or providers** leave a finding on the quest. Review the original requirement before mapping it to a Waybound stage, a supported GameStages integration, a scripted signal or a deliberate manual replacement. Read the payout and probability changes on reward tables too.

Invalid structure, cycles, permissions, identity conflicts and size limits still block activation. Cosmetic warnings can use a fallback icon while preserving gameplay. Read each preview before applying it.

### Reimport after a pack update

Compare the previous source, the updated source and your local edits. If you and the author changed the same field, choose **Keep my edit** or **Use source value**. Review placement, chapter names, groups, order, icons and pictures. For an old import, recording the starting comparison history can be a separate step with no change to your quests.

**Missing from source** lists removals even if no quests were added. Waybound keeps the local quests. Check artwork on merged chapters and review visibility changes. Use **Replace missing resources** to preview an intentional item, entity or namespace change. A moved quest can keep its local position when the source position is unchanged.

### Limits

The combined book can contain up to **8,192 quests** and **32 MiB of JSON**. The preview checks available memory and leaves 64 KiB for draft edits. Selecting smaller batches helps with review, but the final book must still fit. Keep all required content mods, scripts and resource packs in the destination.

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

Check the [import review](Import-Formats-and-Review#import-workflow-and-review) for locked tasks, changes to payouts and restoration. Any scripts that call FTB classes directly need updating if you remove FTB Quests.

### Inventory semantics stay explicit

FTB rules preserve the highest counts held by one eligible player. `ftb_main` uses main inventory and `ftb_all` includes supported equipment. `highest_all` also keeps the per-player maximum. `current_main` and `current_all` use current counts, with task latching only where configured. Counts remain per player.

Item components/NBT remain version-specific. A structural conversion pass does not prove the destination pack contains every resource or that every source quest is playable. Re-import into a disposable draft to test newer conversion support; existing live imports are not rewritten automatically.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
