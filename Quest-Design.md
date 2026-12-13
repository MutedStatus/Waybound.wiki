## Create and activate your first quest

For a worked example, [make Gather Timber unlock Build a Workbench](Creating-a-Quest-Book#make-a-two-quest-chapter). Use this reference when you want to control quest order, reuse a design or change an existing book.

### Start editing

With editing access, open **J → Settings → Pack creator → Enable quest editing**. Editing starts off each time you join. All three layouts edit the same book. In **Pack creator**, choose **First quest guide** under Tools for an illustrated example.

1. Create a chapter using the chapter controls or its context menu.
2. In the tree, right-click empty space. Start with an item, crafting, kill, visit or tick box goal, or make a blank quest. Use **More** for additional actions.
3. Give the quest a title players will recognise. Use **+** beside **Objectives** to add the task. Add a reward if the quest should pay one.
4. Use Details to write the description, select progress sharing and configure visibility.
5. In live editing with publish access, press **Done** to check the edits and publish safe changes. Read the review before accepting any change that affects progress or rewards.
6. To share the book with future worlds, choose **Pack creator → Publish → This world and new worlds**. This writes the modpack’s starting book.

### From draft to active quests

Turn on **Draft mode** in the Publish group to save changes without making them live. **Leave draft saved** closes the journal. Under Tools, **Check for problems** lists issues and **Go to problem** takes you to the relevant field. When you publish, check the affected progress and reward decisions. Command and script payments need operator approval.

To show only **Quests**, open **Pack creator → Book → Sections and features**, switch **Story Journal** off and leave **Quest Journal** on. Apply and publish. You can [switch off guilds, villagers or boards separately](Creating-a-Quest-Book#choose-which-features-to-use). [Distribute the book with a modpack](Creating-a-Quest-Book#give-new-worlds-this-book).

Keep quest, objective and reward IDs stable. To retire a quest with player history, use **Archive**. Restoring it restores access to its history. Invalid structures, cycles and size errors block publication. A missing provider can leave just the affected quests locked with their requirements intact.

**Editing together?** Two authors can change different fields on a quest. If both change the same field, export your local work as a ZIP before resolving the conflict. A stale save cannot replace the newer draft. Undo and Redo cover the current session. Keep a backup for recovery.

### Copy content without taking inventory items

Drag an item from the editor tray, inventory or supported item browser onto the canvas to start a quest. Hold **Shift** to add it as a reward. To set an icon or add an objective, drop the stack on that part of the quest. Search the item picker by `@mod` or `#tag`. Hold **Shift** on the amount controls to step by 16.

Turn selected stacks from your inventory or last chest into a chapter, or use the chest for a reward table. The editor copies the item details and leaves the stacks in place.

### Preview and recover

Choose **Test as new player** to walk the chapter from the beginning. To check a later branch, use **Player preview → Custom progress → Start at a quest**. Mark an objective complete in preview, then use **Undo last preview step** to try the other route. The preview keeps progress and rewards separate from the live world. Exit preview to resume editing.

[Organize your pack](Quest-Design#chapters-groups-and-pack-structure) · [Import existing definitions](Import-Formats-and-Review#import-workflow-and-review)

## Chapters, groups and pack structure

Organize quests, reuse templates and make updates without losing their identities.

### Organization and progression are separate

Chapters, chapter folders and nested groups organize content. **Dependencies control progression**. A nested group is not a completable parent quest and does not gain objectives or rewards simply because quests appear inside it.

Right-click a quest and choose **Add dependency**, then select its prerequisite. Remove a link with the corresponding removal action. Hidden dependency lines change presentation only; the underlying prerequisite still applies. Keep sharing modes compatible and validate cross-owner requirements.

### Move and reuse

Moving quests between chapters or between Story and Quests keeps their IDs. Waybound checks the sharing rules first. **Show in another chapter** makes one quest appear in two places with the same progress and rewards. Copying a group instead creates new IDs and preserves links between the copies.

Select several quests to change visibility, shape, size, icon, repeat interval or item reward together. Check the warning before replacing custom frames. **Arrange selection** aligns centres, spaces three or more quests evenly or snaps positions to a 16-unit grid. Each arrangement is one undo step. New settings start with grid snapping on. Toggle it in the editor toolbar.

| Shortcut in the editor | Action |
| --- | --- |
| **Ctrl+A** | Select all quests in the chapter |
| **Ctrl+C**, **Ctrl+X**, **Ctrl+V** | Copy, cut or paste a selection |
| **Ctrl+D** | Duplicate a selection |
| **F2**, **Delete** | Rename or open the removal confirmation |
| **Arrows**, **Shift+Arrows** | Move the selection by 1 or 16 units |
| **Ctrl+S** | Save or publish in the current editing mode |

### Templates

**Save template and Apply template** reuse content, objectives and rewards with fresh provider identities. They do not copy quest identity, dependency links or player progress. Applying a template replaces its covered content fields and can be undone.

### Review the pack as a whole

In **Pack creator → Advanced creator tools**, open **Quest outline** to search titles, IDs and review notes. It flags disconnected quests, missing descriptions and unassigned groups. A standalone quest may be intentional. With admin access, **Book overview** shows unlocked quests with no recorded finish. Treat likely skips as estimates.

Use the formatting editor to preview linked items and quests, hover text, media and page breaks. Check translated titles and fallbacks in all three layouts. A ZIP export includes the book’s language resources under `assets/waybound/lang/`.

[Steps and branching](Quest-Design#steps-branches-and-discoveries) · [Icons and presentation](Themes-and-Portable-Packs#themes-icons-and-custom-appearance)

## Steps, branches and discoveries

Build ordered tasks and optional bonuses without blocking the main quest path.

### Steps and bonus objectives

In **Quest progression**, name the steps and assign each objective to a step. Every step needs **at least one main objective**. Only the active step progresses, and earlier steps remain completed. A bonus objective **never blocks the main step**; it must be earned before that step finishes, when its reward eligibility is frozen.

For an open choice, set a minimum number of regular objectives. With any two of three, fishing and trading can finish a quest while breeding stays incomplete. A bonus goal never fills one of those two slots.

### Order tasks within a step

The Advanced task-order control corresponds to `sequential_tasks: true`. Later main objectives cannot progress until preceding main objectives complete. Bonus objectives remain independent within their active step. A single craft, death or cast event cannot complete one main task and then count again for the newly activated next task.

### Limit branch completions

`max_completable_dependants` limits how many direct branches may be completed; **zero means unlimited**. Exclusion follows prerequisite paths and respects alternative requirements such as any-of and at-least. Already completed branches remain completed. Test every intended route in player preview and live disposable progress before using branch limits in a published pack.

### Discoveries and milestones

A Player quest can be revealed by a specified held item, block interaction, dimension, biome or area. Normal prerequisites still apply. A book-item trigger detects the item, not the act of reading arbitrary text.

Use **Region and story** to add a place and a recap. **Last time…** can show it after seven days away. A milestone counts distinct completions, so a repeat cannot push the count higher. Hidden quest names stay hidden.

Keep recorded choices and their dependent quests under compatible progress owners. A reputation group can give a one-time award or require a rank. Separately, a personal quest can require a guild rank. Set **Guild points** to 0–1,000 for a specific award or leave it blank to use the guild default.

**Planning a season?** Set a UTC start for the chapter and give each quest an opening week. Earlier weeks stay open for anyone joining late. You can also award personal quest points once and require a total to open a chapter of personal quests.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
