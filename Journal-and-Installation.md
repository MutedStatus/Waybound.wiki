## Your first steps

Installing the mod? Start with [the matching Minecraft version and loader](Journal-and-Installation#choose-a-matching-build). If you are already in a world, use the blue Quest Book or press **J**.

### Open your journal

Waybound is a quest and story framework for Minecraft Java Edition. A new world opens with its modpack’s quest book if the author supplies one. Otherwise the journal starts empty. Use the **Quest Book** received on first spawn, or press `J`. When JourneyMap uses the same key, open the book and choose **Settings → Key Binds** to change either binding.

On first opening, the journal takes you straight to the book. Choose **Customize** when you want to change the theme or layout. **Minecraft** is the initial theme. Quests, rewards and server progress carry across all three layouts.

You can also open Waybound Settings through **Mod Menu on Fabric** or the **Forge or NeoForge mod list**, including Better Mods Button.

### Follow a quest

1. Choose a chapter and open an available quest.
2. Read its objectives, requirements and any acceptance dialogue.
3. Complete the specified actions. Possession checks leave your items and XP intact. Use **Submit resources** when the quest asks for a hand-in.
4. Collect a quest’s payment with **Claim** on its page, or open **Rewards** for the whole book. Choose a prize when prompted. If an item does not fit, make room and collect the rest later.

A locked quest can explain its unmet requirements and link to visible prerequisites. Hidden prerequisites stay anonymous until revealed. When you rejoin the same world, completed quests, unfinished objective counts and reward claims carry over. If the book is empty, ask the author which book the world should use. [Set up a book for new worlds](Creating-a-Quest-Book#give-new-worlds-this-book).

### Keep your next goal visible

Pin quests to the tracker or enable smart tracking to suggest eligible nearby goals. Hiding the tracker keeps your pins. **Settings → Notifications and tracker** controls the tracker’s size and position, completion toasts and sound volume. Completed pins show when a reward is ready and clear when you claim it. Several quests completed together share a notification.

Continue with [the three journal layouts](Journal-and-Installation#layouts-tracking-and-controls), [objective rules](Objectives-and-Rewards#objectives-and-resource-submissions) or [reward claims](Objectives-and-Rewards#rewards-choices-and-delivery).

## Installation and supported versions

Choose the correct Minecraft build, loader and Java version before installing.

### Choose a matching build

The **Waybound mod** has one JAR per Minecraft version, containing both supported loaders for that version. Install only that matching JAR in each instance. A multiplayer server and its clients need **matching Waybound versions**.

| Minecraft | Java | Supported loaders |
| --- | --- | --- |
| 1.20.1 | 17 | Forge, or Fabric with Fabric API |
| 1.21.1 | 21 | NeoForge, or Fabric with Fabric API |
| 26.1.2 | 25 | NeoForge, or Fabric with Fabric API |

### Install safely

1. Close Minecraft and stop the server.
2. **Back up the complete world** before upgrading.
3. Put the matching JAR in the instance’s `mods` folder. Install **Fabric API** when using Fabric.
4. Start a disposable world first, then check the journal and required pack integrations.

Recipe browsers, terrain maps and skill/spell providers are optional. They are needed only when your pack uses their features. Their exact supported versions matter; installing a similarly named or newer release does not establish compatibility.

### Create integration

Create quests and Ponder lessons are supported on **Forge 1.20.1, Fabric 1.20.1 and NeoForge 1.21.1**. Install Create or Create Fabric and its matching dependencies on both client and server. Choose the same optional addon content on both sides. [Read the Create guide](Create-Machines-and-Ponder#create-machines-and-ponder-lessons).

### Downloads

Choose the file for your Minecraft version, then check its loader and dependencies. [Download Waybound on CurseForge](https://www.curseforge.com/minecraft/mc-mods/waybound-quests-story)

[Installation guide](Getting-Started#install-waybound) · [Backups and recovery](Server-Administration#saving-backups-and-troubleshooting)

## Layouts, tracking and controls

Default, MMORPG and Simple show the same quests in three different ways.

### Pick the view that suits your pack

| Layout | How it works |
| --- | --- |
| **Quest tree** (Default) | A draggable quest tree with dependency connections. Drag to pan, scroll to zoom, and use Centre to return to your quests. |
| **Chapters and details** (MMORPG) | A chapter/collection view with a quest list and a separate detail area when the window has room. Default and Expanded entry styles control list density. |
| **List** (Simple) | A single list with icons, status and progress. Select a quest to open details; Back or Escape returns to the list with its scroll position retained. Page Up/Down scrolls the list. |

Change the layout in **Settings → Appearance → Journal layout**. Each layout keeps its own chapter navigation, nesting and scenery preferences. Layouts are independent of colour themes and share the same objectives, rewards and creator forms. In the quest tree, **Fit chapter** brings the whole chapter into view. The journal remembers the last chapter, and the tree background can show the world through the active theme. [Canvas background options](Themes-and-Portable-Packs#quest-frames-and-the-canvas).

### Scale and accessibility

Waybound’s menu size and HUD size are independent of Minecraft’s GUI Scale. Fresh defaults are menu size 3 and HUD size 2. Short or narrow windows use compact detail pages so controls remain reachable. For optional shading behind entries, see [Row backgrounds under Appearance](Themes-and-Portable-Packs#choose-a-theme). High contrast and keyboard-control options are under Accessibility and controls.

Tab focuses available controls. In creator mode, Shift+F10 opens actions for a focused quest. These shortcuts work alongside the mouse. Some creator actions still require a pointer.

### Tracker and notifications

Pin a quest from its details. The pin fills gold when the quest is on your HUD. Your journal layout determines how pinned quests appear.

| Default | MMORPG | Simple |
| --- | --- | --- |
| Each pinned quest gets a card with a progress bar. | A Quest Log lists pinned quests with their completion percentages. | A compact checklist shows objective counts. |

Open **Settings → Notifications and tracker → Pinned quest size** to choose **1–4**. The default is **2**. This changes the HUD independently of the journal menus. Use **Tracker position** on the same screen to choose a corner.

**Manual pins stay pinned** when smart tracking is enabled. Smart tracking uses known destinations; it does not find unloaded mobs or invent boss locations. Set a manual tracker corner when a modpack moves its minimap away from the usual positions. Re-enabling completion toasts does not replay completions received while muted.

[Themes and custom appearance](Themes-and-Portable-Packs#themes-icons-and-custom-appearance) · [Destinations and maps](Waypoints-and-the-Browser-Map#quest-destinations-and-terrain-maps)

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
