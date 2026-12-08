## Bring across the book

Quest **definitions** describe chapters, objectives and payouts. World **progress** records which players or teams completed them and which rewards they claimed. Keep both when replacing FTB Quests in an existing world.

1. Stop the game or server and back up the whole world and the pack's quest definitions. Work in a separate copy first. Preserve the original quest files and the world folders named `ftbquests/` and `ftbteams/`.
2. Start the server or open a singleplayer world once with Waybound installed. It creates `config/waybound/imports/` and `config/waybound/quests/`. Copy the source quest definitions into a named folder under `config/waybound/imports/` in that instance. Keep the book's folders together, including chapters, chapter groups, reward tables and translations where supplied. Keep any pack scripts, resource packs and content mods the quests rely on.
3. As an operator, press **J** and choose **Settings → Enable quest editing**. Then open **Pack creator → Import quests → Convert server import folder**. Select FTB Quests, the folder and the chapters you want. For fluid tasks, select the loader that **wrote the source book**. That determines how the source amounts convert to buckets.
4. Preview the conversion. Check chapter visibility, prerequisites, objectives, reward groups and artwork. Accept the preview to create a draft. To work privately, enable **Pack creator → Work in a draft**. Review the imported book and choose **Validate → Publish** when ready.
5. Choose **This world and new worlds** to publish the imported book and write `config/waybound/quests/pack.json`. Include that file and any custom artwork resource pack in your modpack. Each new world starts fresh. Choose **This world only** to update just the save you are playing.

## How imported quest shapes look

If you already imported a book, reopen it after updating Waybound. Standard FTB shapes keep their outlines and use your selected quest frame style. With the Minecraft theme, a rounded square follows your resource pack’s buttons. You can keep FTB Quests installed and use the existing import. A quest with custom frame artwork still shows it when its texture is available. [Quest frame settings](Themes-and-Portable-Packs#quest-frames-and-the-canvas)

## Bring across player and team progress

For migration in the same world, leave its original FTB progress folders in place. Waybound checks the active book on activation and server startup. If FTB Quests still owns the saves, stop normally so it can finish writing. Remove FTB Quests and its quest add-ons from the test instance, keep their saved data, and reopen the world. Offline players can be matched too.

Open **Pack creator → Player progress migration** and select an applied report. Look for matching completions, partial objectives and previous claims. Check a known player's journal before replacing the live installation. A missing source save cannot provide that player's history.

## Read the review report

- A missing item or empty item tag can leave a quest with its working objectives and no payout. If every objective was removed by that repair, a manual check lets the player finish and unlock the next quest. Hidden source chapters keep their visibility.
- For a custom scripted reward, keep the original server scripts with the instance. If a complete scan finds no matching or potentially matching handler, Waybound drops that payout and keeps the other rewards. In a weighted table, the missing prize keeps its original chance as an empty draw.
- A missing named reward table, an unavailable external provider, an incomplete script scan or a matching script that fails to register can still need review. Use the quest ID and reason in the report, correct the source or restore the dependency, then preview the chapter again.
- If a conversion looks wrong, include the source loader, exact message, quest ID and the smallest shareable task or reward entry in an [import report](https://github.com/MutedStatus/Waybound/issues/new/choose).

[Creating a Quest Book](Creating-a-Quest-Book) · [Wiki home](Home)
