## Make a two-quest chapter

In this example, gathering four oak logs unlocks a quest to craft a crafting table. Work in a singleplayer test world with cheats on, or ask the server owner for [editing access](Server-Administration#server-commands-and-permissions).

1. Press **J** and choose **Settings → Pack creator → Enable quest editing**. Editing starts off each time you join. To revisit the illustrated guide, open **Pack creator** and look for **First quest guide** under **Tools**.
2. Use **+** beside **Chapters** in Story or Quests. Name your chapter **First Camp**. In the quest tree, right-click an empty spot and create **Gather Timber**.
3. Choose **+** beside **Objectives** and add a collection goal for four oak logs. A new collection goal remembers the four logs even if you use them. Choose a current inventory check if the player must still have them. Under **Rewards**, add a torch or leave the reward empty.
4. Create **Build a Workbench** and give it a crafting objective for one crafting table. Right-click **Build a Workbench**, choose **Add dependency**, then select **Gather Timber**. The line now leads from gathering logs to making the table.

All three layouts edit the same book. On the tree, drag an item from the tray or inventory onto empty space to start an item quest. Hold **Shift** to use the item as a reward. Your stack stays in your inventory. Click a title to rename it. Use **More** for the less frequent actions.

## Unlock a branch before the whole quest finishes

A prerequisite can also point to one objective. Suppose **First Camp** asks for both timber and shelter. Link a carpentry quest to the timber objective to unlock it while players are still building shelter. Link to the whole quest if both requirements should count.

## See what players will see

Choose **Test as new player** in the editor. Check that **Gather Timber** is available and **Build a Workbench** is locked. In **Preview as a player → Custom progress → Start at a quest**, find **Gather Timber** and use **Mark complete in preview**. The workbench should unlock. Use **Undo last preview step** to try again. Simulated progress and rewards stay separate from live play.

## Put the book into play

| What do you want to do? | In the editor |
| --- | --- |
| Let players use this edit now | In live editing with publish access, press **Done**. Review changes that could reset progress or affect rewards. Changing only the required count keeps the counter. |
| Keep working on a draft | Turn on **Draft mode** in the Publish group. **Leave draft saved** closes the journal. Choose **Check for problems** under Tools, then **Publish** when ready. |
| Show only Quests | In **Book → Sections and features**, turn **Story Journal** off and leave **Quest Journal** on. Apply and publish. Story chapters and their progress stay in the book. |

If removing a quest blocks publication, choose **Restore quest**. Use **Archive** to retire a quest with history. **Discard draft** asks before replacing unpublished edits with the live book. Choose **Settings → Pack creator → Disable quest editing** to return to player mode.

## Choose which features to use

Open **Pack creator → Book → Sections and features**. Each switch is independent. Apply the change and publish the book.

| Switch | What happens when it’s off |
| --- | --- |
| **Adventurers’ Guild** | Guild ranks, trials and perks are hidden. Parties still work. |
| **Questing Villagers** | Existing villagers remain in the world. Boards can post requests without a named giver. |
| **Quest Boards** | Placed boards still work as job sites. Players can no longer open them. |

With both sources off, players can still hand in or abandon accepted requests in the journal. In **Pack details**, set the starter book, hints, party size and request limits. To teach new players the controls, add the optional **How Waybound works** chapter.

## Give new worlds this book

Open **Pack creator → Publish** and choose where the book belongs.

- **This world only** updates the save you’re playing.
- **This world and new worlds** also writes `config/waybound/quests/pack.json` in the server or singleplayer instance. Include this file in your modpack and ship any custom artwork in its resource pack.

Authored and imported books both work this way. Each new world starts with fresh progress. Players returning to an existing Waybound world resume that world’s book, objectives and reward claims. To move an existing world with its history, use a full world backup. For FTB saves, follow the [player and team migration guide](Importing-FTB-Quests#bring-across-player-and-team-progress).

[More quest design tools](Quest-Design) · [Share a book with its artwork](Themes-and-Portable-Packs#portable-packs-and-artwork) · [Wiki home](Home)
