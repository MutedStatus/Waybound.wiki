## Make a two-quest chapter

Use a test world with cheats enabled, or join a server where you have operator permission level 2. Open the Quest Book and turn on the **pencil**. All three layouts edit the same book.

1. Right-click in the chapter area to create a chapter called **First Camp**. On the Default canvas, right-click an empty spot and create a quest called **Gather Timber**.
2. Open the quest and use **+** beside **Objectives**. Choose an item objective, select oak logs and set the amount to four. Use an inventory check if you want players to keep the logs. Use a submission if you want them to hand the logs in.
3. Add a reward if you want one. For this example, choose an item reward and give the player a torch. Apply the changes in the editor.
4. Create **Build a Workbench** with an objective of its own. Right-click this second quest, choose **Add dependency**, then click **Gather Timber**. Players now have a reason to follow the line between the two quests.

The editor shows up to four objectives and four rewards at once. Each column has its own count and scrollbar. Scroll the column you want to inspect.

## Unlock a branch before the whole quest finishes

A prerequisite can point to an individual objective. For example, a long camp quest could ask for timber and shelter, while a carpentry branch unlocks as soon as the timber objective is complete. Select the source objective when editing the prerequisite. Leave the link at quest level when you want to wait for the entire quest.

## See what players will see

In **Preview as a player**, choose **Custom progress → Start at a quest** and find the quest by name or ID. Open an objective and use **Mark complete in preview** to check which branch appears. **Undo last preview step** lets you try another path. Simulated progress and rewards stay in the preview.

## Put the book into play

In the Quest Book, open **Settings → More options → Pack creator**. **Save draft** preserves your work. **Validate** checks definitions and references. **Activate** shows which quests will change and publishes the accepted draft to players. Back up a stopped world before changing a live book. Keep existing quest, objective and reward IDs when updating content that players have already started.

**Export** creates a portable copy of the definitions. To move player progress as well, use a full world backup or the applicable [FTB migration workflow](Importing-FTB-Quests).

[Maps, Recipes and Create](Maps-Recipes-and-Create) · [Wiki home](Home)