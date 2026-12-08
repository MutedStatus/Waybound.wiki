## Make a two-quest chapter

Open the blue Quest Book or press **J**, then choose **Settings → Enable quest editing**. Use a test world with cheats enabled or a server where you have operator permission level 2. Everyone starts in player mode when they join. Only operators see the editing switch.

The first time you enable editing, an illustrated guide walks you through making a quest. Reopen it from **Settings → Pack creator → First quest guide**. Default, MMORPG and Simple all edit the same book.

1. In **Story**, use **+** beside Chapters to create **First Camp**. For a quests-only book, create a quest type under **Quests** instead. On the Default canvas, right-click an empty spot and create a quest called **Gather Timber**.
2. Open the quest and use **+** beside **Objectives**. Choose an item objective, select oak logs and set the amount to four. Use an inventory check if you want players to keep the logs. Use a submission if you want them to hand the logs in.
3. Add a reward if you want one. For this example, choose an item reward and give the player a torch. Apply the changes in the editor.
4. Create **Build a Workbench** with an objective of its own. Right-click this second quest, choose **Add dependency**, then click **Gather Timber**. Players now have a reason to follow the line between the two quests.

The editor shows up to four objectives and four rewards at once. Each column has its own count and scrollbar. Scroll the column you want to inspect. You can edit the title, subtitle, description and hint together. Drag a node to place it, and use Undo or Redo to adjust a move.

## Unlock a branch before the whole quest finishes

A prerequisite can point to an individual objective. For example, a long camp quest could ask for timber and shelter, while a carpentry branch unlocks as soon as the timber objective is complete. Select the source objective when editing the prerequisite. Leave the link at quest level when you want to wait for the entire quest.

## See what players will see

In **Preview as a player**, choose **Custom progress → Start at a quest** and find the quest by name or ID. Open an objective and use **Mark complete in preview** to check which branch appears. **Undo last preview step** lets you try another path. Simulated progress and rewards stay in the preview.

## Put the book into play

Press **Done** in the journal editor to validate and publish safe edits to the current world. If changing a target would reset existing progress, review the affected quest before confirming. Changing only the required count keeps the counter.

For private work, open **Settings → Pack creator → Work in a draft**. **Done** now saves privately. **Validate** lists issues and **Publish** opens a review with the publication destination. If a removed quest blocks publication, use **Restore quest** to recover that entry. **Reset draft to live book** discards all unpublished edits after confirmation. Keep a backup of the stopped world before updating a live pack.

For a quests-only book, open **Journal sections**, turn **Story Journal** off, leave **Quest Journal** on and choose **Apply**. Publish the change to share it across all three layouts. Existing story chapters and their progress are preserved. Choose **Settings → Disable quest editing** when you want to play again.

## Give new worlds this book

- **This world and new worlds** publishes the book to the current world and writes `config/waybound/quests/pack.json` in the server or singleplayer instance. Ship that file with your modpack. If the book uses custom artwork, include its resource pack too.
- **This world only** publishes to the current save and keeps the existing default for future worlds.

These choices work with both authored and imported books. A new world starts with the supplied quests and fresh progress. Returning players resume from their world save, including unfinished objectives and claimed rewards. To move an existing world's progress, use a full world backup or the applicable [FTB migration workflow](Importing-FTB-Quests).

[Maps, Recipes and Create](Maps-Recipes-and-Create) · [Wiki home](Home)
