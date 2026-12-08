## Make a two-quest chapter

In this example, gathering four oak logs unlocks a quest to craft a crafting table. Work in a singleplayer test world with cheats enabled or on a server where you have operator permission level 2.

1. Open the blue Quest Book or press **J**, then choose **Settings → Enable quest editing**. Editing starts off each time you join. On your first visit, the illustrated guide walks you through the editor. Reopen it under **Settings → Pack creator → First quest guide**.
2. In **Story**, use **+** beside Chapters and name the chapter **First Camp**. For a quests-only book, create a quest type under **Quests** instead. In the Quest tree layout, right-click an empty spot and create **Gather Timber**.
3. Open **Gather Timber** and choose **+** beside **Objectives**. Add an inventory check for four oak logs so players can keep them. To make it a delivery quest instead, use a submission. Under **Rewards**, you can add a torch or leave the quest without a reward.
4. Create **Build a Workbench** and give it a crafting objective for one crafting table. Right-click **Build a Workbench**, choose **Add dependency**, then select **Gather Timber**. The line now leads from gathering logs to making the table.

All three layouts edit the same book. In the tree, drag quests into place and use Undo or Redo to adjust a move. In a quest’s editor, you can update its title, subtitle, description and hint together. Objectives and rewards each show up to four entries at once and scroll independently.

## Unlock a branch before the whole quest finishes

A prerequisite can also point to one objective. Suppose **First Camp** asks for both timber and shelter. Link a carpentry quest to the timber objective to unlock it while players are still building shelter. Link to the whole quest if both requirements should count.

## See what players will see

Open **Preview as a player → Custom progress → Start at a quest** and find **Gather Timber** by name or ID. Use **Mark complete in preview** on its objective. **Build a Workbench** should unlock. Use **Undo last preview step** to try again. The preview has its own simulated progress and rewards.

## Put the book into play

| What do you want to do? | In the editor |
| --- | --- |
| Let players use this edit now | Press **Done**. Waybound validates the edit and publishes safe changes to this world. If a change would reset progress, review the affected quest before confirming. Changing only the required count keeps the counter. |
| Keep working privately | Turn on **Settings → Pack creator → Work in a draft**. **Done** now saves privately. **Validate** lists issues, and **Publish** lets you pick a destination when you’re ready. |
| Show only the Quests tab | Under **Pack creator → Journal sections**, turn **Story Journal** off, leave **Quest Journal** on and choose **Apply**. Publish the change. Story chapters and their progress are preserved. |

If removing a quest blocks publication, choose **Restore quest** to recover it. **Reset draft to live book** discards all unpublished edits after confirmation. Back up the stopped world before updating a live pack. Choose **Settings → Disable quest editing** to return to player mode.

## Give new worlds this book

Open **Pack creator → Publish** and choose where the book belongs.

- **This world only** updates the save you’re playing.
- **This world and new worlds** also writes `config/waybound/quests/pack.json` in the server or singleplayer instance. Include this file in your modpack and ship any custom artwork in its resource pack.

Authored and imported books both work this way. Each new world starts with fresh progress. Players returning to an existing Waybound world resume that world’s book, objectives and reward claims. To move an existing world with its history, use a full world backup. For FTB saves, follow the [player and team migration guide](Importing-FTB-Quests#bring-across-player-and-team-progress).

[More quest design tools](Quest-Design) · [Share a book with its artwork](Themes-and-Portable-Packs#portable-packs-and-artwork) · [Wiki home](Home)
