## Create and activate your first quest

For a worked example, [make Gather Timber unlock Build a Workbench](Creating-a-Quest-Book#make-a-two-quest-chapter). Use this reference when you want to control quest order, reuse a design or change an existing book.

### Start editing

Operators (permission level 2) open **J → Settings → Enable quest editing**. Editing starts off each time you join. All three layouts edit the same book. **Settings → Pack creator → First quest guide** walks you through creating a quest with illustrated examples.

1. Create a chapter using the chapter controls or its context menu.
2. Right-click empty canvas or the quest collection and choose New quest.
3. Give the quest a title players will recognise. Use **+** beside **Objectives** to add the task. Add a reward if the quest should pay one.
4. Use Details to write the description, select progress sharing and configure visibility.
5. Press **Done** to validate and publish safe edits to the current world. If a change affects progress, review it before confirming.
6. To share the book with future worlds, choose **Pack creator → Publish → This world and new worlds**. This writes the modpack’s starting book.

### From draft to active quests

Switch on **Pack creator → Work in a draft** to save privately when you press Done. Use **Publish** when ready. Keep quest, objective and reward IDs stable. If players have progress or rewards on a quest you want to retire, use **Archive**. Restoring the quest restores access to its history.

To offer just **Quests**, open **Pack creator → Journal sections**, switch **Story Journal** off, leave **Quest Journal** on, then apply and publish. [Distribute the book with a modpack](Creating-a-Quest-Book#give-new-worlds-this-book).

A structurally valid book can activate while individual quests await a missing provider or author review. Players see why those quests are unavailable, and their dependants retain their requirements. Invalid structure, cycles, permissions and size limits still prevent activation.

### Copy content without taking inventory items

The editor’s Inventory tray provides copy sources. Drag a stack onto objectives, rewards or a quest icon. Objective and reward drops open staged forms so you can review the amount and data before Apply. Cancel leaves the quest unchanged. These operations copy configuration and do not remove the source stack.

### Preview and recover

In **Preview as a player**, choose the fresh-player or all-completed view, or use **Custom progress → Start at a quest** to test the middle of a questline. Mark an objective complete in preview to check which branch unlocks, then use **Undo last preview step** to try the other route. The preview keeps test progress and rewards separate from the live world. Exit preview to resume editing. Undo/Redo is session history, not a permanent backup; save deliberately and export a separate copy. Recovery prompts let you restore locally recovered work or keep the server draft without silently overwriting newer server edits.

[Organize your pack](Quest-Design#chapters-groups-and-pack-structure) · [Import existing definitions](Import-Formats-and-Review#import-workflow-and-review)

## Chapters, groups and pack structure

Organize quests, reuse templates and make updates without losing their identities.

### Organization and progression are separate

Chapters, chapter folders and nested groups organize content. **Dependencies control progression**. A nested group is not a completable parent quest and does not gain objectives or rewards simply because quests appear inside it.

Right-click a quest and choose **Add dependency**, then select its prerequisite. Remove a link with the corresponding removal action. Hidden dependency lines change presentation only; the underlying prerequisite still applies. Keep sharing modes compatible and validate cross-owner requirements.

### Move and reuse

Move nodes on the Default canvas or reorder entries in MMORPG/Simple. Ctrl-click multiple quests to move, duplicate, delete or adjust shared fields together. Duplicated selections get new identities and preserve links within the copied selection.

Arrange selection can align centres, evenly space at least three quests or snap positions to a 16-unit grid. Each arrangement is one undo step. Automatic grid snapping is also available in Accessibility and controls.

### Templates

**Save template and Apply template** reuse content, objectives and rewards with fresh provider identities. They do not copy quest identity, dependency links or player progress. Applying a template replaces its covered content fields and can be undone.

### Review the pack as a whole

Pack creator → Advanced → Quest outline searches titles, IDs and review notes. It can flag disconnected quests, missing descriptions or unassigned groups. A disconnected quest can be intentional. Use these notes to check whether its placement matches your design. Validation handles blocking definition and installed-resource problems.

Author readable fallback text for translation keys, check all three layouts and use a fresh-player preview to find accidental dead ends. Keep the complete pack within its supported transfer limits; importing in chapters does not raise those limits.

[Steps and branching](Quest-Design#steps-branches-and-discoveries) · [Icons and presentation](Themes-and-Portable-Packs#themes-icons-and-custom-appearance)

## Steps, branches and discoveries

Build ordered tasks and optional bonuses without blocking the main quest path.

### Steps and bonus objectives

In **Quest progression**, name the steps and assign each objective to a step. Every step needs **at least one main objective**. Only the active step progresses, and earlier steps remain completed. A bonus objective **never blocks the main step**; it must be earned before that step finishes, when its reward eligibility is frozen.

### Order tasks within a step

The Advanced task-order control corresponds to `sequential_tasks: true`. Later main objectives cannot progress until preceding main objectives complete. Bonus objectives remain independent within their active step. A single craft, death or cast event cannot complete one main task and then count again for the newly activated next task.

### Limit branch completions

`max_completable_dependants` limits how many direct branches may be completed; **zero means unlimited**. Exclusion follows prerequisite paths and respects alternative requirements such as any-of and at-least. Already completed branches remain completed. Test every intended route in player preview and live disposable progress before using branch limits in a published pack.

### Discoveries and milestones

A Player quest can be revealed by a specified held item, block interaction, dimension, biome or area. Normal prerequisites still apply. A book-item trigger detects the item, not the act of reading arbitrary text.

Chapter/type Region and story settings add region discovery and an authored recap. Milestones can require a count or specific set of distinct completed quests and award rewards once per player. Repetition **does not inflate the distinct-completion count**. Hidden quest names stay hidden in the overview.

Recorded dialogue requirements must have compatible ownership. MMORPG reputation groups can supply rank thresholds and one-time point awards; switching layout does not bypass server-enforced rank rules.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
