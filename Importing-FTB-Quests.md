## Bring across the book

For a new modpack, import the **quest definitions**. For a world people have already played, keep the original **player and team saves** as well. Those files tell Waybound how far each player got and which rewards they already claimed.

1. **Make a working copy.** Stop the game or server. Back up the whole world and the pack’s quest definitions. Keep the original `ftbquests/` and `ftbteams/` world folders.
2. **Put the definitions where Waybound reads them.** Open a world once with Waybound installed. It creates `config/waybound/imports/` and `config/waybound/quests/`. Inside `imports/`, make a folder for your book, for example `config/waybound/imports/my_pack/`. Copy the definitions there with their chapters, chapter groups, reward tables and translations together. On multiplayer, use the **server’s instance**. Keep the content mods, resource packs and scripts the book uses.
3. **Choose the source.** As an operator, open the journal with **J** and choose **Settings → Enable quest editing**. Then open **Pack creator → Import quests → Convert server import folder**. Choose **FTB Quests**, your folder and the chapters to import. For fluid tasks, select the loader that wrote the original book so the bucket amounts convert correctly.
4. **Review before publishing.** Preview the conversion. Check locked and hidden quests, objectives, reward groups and artwork. Accept the preview to create an editable draft. Turn on **Pack creator → Work in a draft** if you want **Done** to keep later edits private. Choose **Validate**, resolve any blocking issues, then **Publish**.
5. **Choose a destination.** **This world only** updates the current save. **This world and new worlds** also writes `config/waybound/quests/pack.json`. Ship that file and any custom artwork resource pack to give new worlds this book with fresh progress.

Already have a Waybound ZIP? It has its own import button and can carry artwork. [Import a portable Waybound book](Themes-and-Portable-Packs#import-a-waybound-zip)

## Bring across player and team progress

For the **same world**, leave its original FTB progress folders in place. Waybound checks the published book on activation and server startup. If FTB Quests still owns the saves, stop the test instance normally so it finishes writing. Remove FTB Quests and its quest-specific addons from that copy, keep their saved data and reopen the world. Offline players can be matched too.

Open **Pack creator → Player progress migration** and select an **applied** report. Compare a known player’s completed quests, partial objectives and earlier reward claims with their journal before replacing the live installation. A missing source save cannot supply that player’s history. If the progress comes from a **different world**, use the [stopped-world transfer procedure](Server-Administration#manual-transfer-from-a-copied-world).

## Read the review report

| What the report found | What to check |
| --- | --- |
| Missing item or empty item tag in an objective | The quest keeps its working objectives and loses its payout. If none survive, a manual check allows players to finish the quest and unlock the next one. Hidden source chapters keep their visibility. |
| Custom scripted reward | Keep the original server scripts. If a complete scan finds no matching or potentially matching handler, Waybound drops that payout and keeps other rewards. In a weighted table, the missing prize keeps its chance as an empty draw. |
| Missing named reward table or external provider, incomplete script scan, or a matching script that fails to register | Use the quest ID and reason in the report. Restore the dependency or correct the source, then preview the affected chapter again. |

For an unexpected result, include the source loader, exact message, quest ID and smallest shareable task or reward entry. [Open an import report](https://github.com/MutedStatus/Waybound/issues/new/choose)

## How imported quest shapes look

Standard FTB shapes keep their outlines and follow the selected frame style. In the Minecraft theme, even a rounded square uses the active resource pack’s button texture. Reopen an existing import after updating Waybound to see the frames. FTB Quests can stay installed for this, and a quest with custom frame artwork still uses it when its texture is available. [Quest frame settings](Themes-and-Portable-Packs#quest-frames-and-the-canvas)

[Other import formats and reimports](Import-Formats-and-Review) · [Wiki home](Home)
