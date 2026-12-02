## Bring across the book

Quest **definitions** describe chapters, objectives and payouts. World **progress** records which players or teams completed them and which rewards they claimed. Keep both when replacing FTB Quests in an existing world.

1. Stop the game or server and back up the whole world and the pack's quest definitions. Work in a separate copy first. Preserve the original quest files and the world folders named `ftbquests/` and `ftbteams/`.
2. Copy the source quest definitions into a named folder under the server or instance's `config/waybound/imports/`. Keep the book's folders together, including chapters, chapter groups, reward tables and translations where supplied. Keep any pack scripts, resource packs and content mods the quests rely on.
3. As an operator, open the Quest Book and choose **Settings → More options → Pack creator → Import quests → Convert server import folder**. Select FTB Quests, the folder and the chapters you want. For fluid tasks, select the loader that **wrote the source book**. That determines how the source amounts convert to buckets.
4. Preview the conversion. Check chapter visibility, prerequisites, objectives, reward groups and artwork. Accept the preview to create a draft, then **Validate** and **Activate** when the book is ready for players.

## Bring across player and team progress

For migration in the same world, leave its original FTB progress folders in place. Waybound checks the active book on activation and server startup. If FTB Quests still owns the saves, stop normally so it can finish writing. Remove FTB Quests and its quest add-ons from the test instance, keep their saved data, and reopen the world. Offline players can be matched too.

Open **Pack creator → Player progress migration** and select an applied report. Look for matching completions, partial objectives and previous claims. Check a known player's journal before replacing the live installation. A missing source save cannot provide that player's history.

## Read the review report

- A missing item or empty item tag can leave a quest with its working objectives and no payout. If every objective was removed by that repair, a manual check lets the player finish and unlock the next quest. Hidden source chapters keep their visibility.
- For a custom scripted reward, keep the original server scripts with the instance. If a complete scan finds no matching or potentially matching handler, Waybound drops that payout and keeps the other rewards. In a weighted table, the missing prize keeps its original chance as an empty draw.
- A missing named reward table, an unavailable external provider, an incomplete script scan or a matching script that fails to register can still need review. Use the quest ID and reason in the report, correct the source or restore the dependency, then preview the chapter again.
- If a conversion looks wrong, include the source loader, exact message, quest ID and the smallest shareable task or reward entry in an [import report](https://github.com/MutedStatus/Waybound/issues/new/choose).

[Creating a Quest Book](Creating-a-Quest-Book) · [Wiki home](Home)