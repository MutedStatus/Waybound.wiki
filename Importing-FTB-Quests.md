## Bring across the book

Moving an FTB book to a new modpack? Start with the **quest definitions**. If people have played the world, keep its original **player and team saves** as well. Already playing on Waybound 1.1? [Upgrade the existing world](Server-Administration#upgrade-from-waybound-11-to-20) without importing the book again.

1. **Make a working copy.** Stop the game or server. Back up the whole world and the pack’s quest definitions. Keep the original `ftbquests/` and `ftbteams/` world folders.
2. **Find your book.** Waybound looks for `config/ftbquests/quests/` in the server instance. Keep chapter groups, reward tables, translations and chapters together. Leave the content mods, scripts and resource packs the quests need in the test instance.
3. **Open the importer.** With edit and import access, open **J → Settings → Pack creator → Enable quest editing**, then **Pack creator → Import quests**. Check the detected book and chapter count. Choose **Other books** for another source. Confirm the format and original loader, especially for fluids.
4. **Preview the chapters.** Choose Story, Quests or an existing chapter. Check any prerequisites brought in from other chapters and any that must stay separate. Leave **Keep originals locked** on unless you intend to change unavailable tasks. [Read the findings](Importing-FTB-Quests#read-the-review-report) before accepting.
5. **Accept the draft.** Choose **View quests** to inspect the tree, **See report** to return to the findings or **Copy path** for the full server report. Use **Check for problems**. **Publish now** opens the review if you have publish access. To keep working without going live, turn on **Draft mode**.
6. **Choose a destination.** **This world only** updates this save. **This world and new worlds** also writes `config/waybound/quests/pack.json`. Ship that file and any artwork resource pack to give new worlds the book with fresh progress.

**Using a copy?** In singleplayer, drop one FTB folder or data ZIP onto the importer, or use **Open import folder**. On a dedicated server, put a named folder under the server’s `config/waybound/imports/`. The enclosing `ftbquests` folder also works. A [portable Waybound ZIP](Themes-and-Portable-Packs#import-a-waybound-zip) has its own import option.

## Bring across player and team progress

For the **same world**, leave its original FTB progress folders in place. Waybound checks the published book on activation and server startup. If FTB Quests still owns the saves, stop the test instance normally so it finishes writing. Remove FTB Quests and its quest-specific addons from that copy, keep their saved data and reopen the world. Offline players can be matched too.

Open **Pack creator → Tools → Player progress migration** with import and admin access. Select an **applied** report. Check known players’ completed quests, partial counts, pins, team membership and previous claims against the source. A missing save cannot supply that player’s history. For a **different world**, use the [stopped-world transfer procedure](Server-Administration#manual-transfer-from-a-copied-world).

## Read the review report

Check the **Ready**, **Adapted** and **Locked** counts. Search by title, ID or message. **This import** and **Already in draft** separate new findings from work already in the book.

| What the report found | What to check |
| --- | --- |
| Missing objective target | **Keep originals locked** is the default. Restore the missing content before trying again. If one alternative is missing and another still works, check the usable alternatives and payout in the preview. |
| You choose **Simplify missing tasks** | Check the number of affected quests. Waybound can substitute a tick box and withhold rewards. After repairing the source, save the draft and restore eligible originals in Pack creator. Earlier claims stay recorded. |
| Custom scripted reward | Keep the original server scripts. If a complete scan finds no matching or potentially matching handler, Waybound drops that payout and keeps other rewards. In a weighted table, the missing prize keeps its chance as an empty draw. |
| Missing named reward table or external provider, incomplete script scan, or a matching script that fails to register | Use the quest ID and reason in the report. Restore the dependency or correct the source, then preview the affected chapter again. |

When the source changes, [compare it with your local edits](Import-Formats-and-Review#reimport-after-a-pack-update). If an older import offers to record comparison history, saving the history alone leaves the existing quests in place.

For an unexpected result, include the source loader, exact message, quest ID and smallest shareable task or reward entry. [Open an import report](https://github.com/MutedStatus/Waybound/issues/new/choose)

## How imported quest shapes look

Standard FTB shapes keep their outlines and follow the selected frame style. In the Minecraft theme, even a rounded square uses the active resource pack’s button texture. Reopen an existing import after updating Waybound to see the frames. FTB Quests can stay installed for this, and a quest with custom frame artwork still uses it when its texture is available. [Quest frame settings](Themes-and-Portable-Packs#quest-frames-and-the-canvas)

[Other import formats and reimports](Import-Formats-and-Review) · [Wiki home](Home)
