## Your first steps

Installing the mod? Start with [the matching Minecraft version and loader](Journal-and-Installation#choose-a-matching-build). If you are already in a world, use the blue Quest Book or press **J**.

### Open your journal

A modpack can supply a starting book for new worlds. Open it with **J**, use the blue **Quest Book** or click the book button beside the inventory recipe book. In Creative, open Survival Inventory. The button shows the shortcut and waiting rewards. Right-click it to open **Rewards**. If JourneyMap also uses J, open the book and choose **Settings → Key Binds** to change either key.

The **Quest book button** setting is under **Settings → Look**. A pack can set or lock this option. The starting item and the inventory button are separate. Hold **Shift** over a Quest Book, Quest Board or Task Screen for help.

You can also open Waybound Settings through **Mod Menu on Fabric** or the **Forge or NeoForge mod list**, including Better Mods Button.

### Follow a quest

1. Choose a chapter and open an available quest.
2. Read its objectives, requirements and any acceptance dialogue.
3. Follow the verbs. A collection goal can remember items you have since used. A current possession check requires you to hold them. Neither takes the items. **Submit resources** hands them in.
4. Collect a quest’s payment with **Claim** on its page, or open **Rewards** for the whole book. Choose a prize when prompted. If an item does not fit, make room and collect the rest later.

A locked quest can explain its unmet requirements and link to visible prerequisites. Hidden prerequisites stay anonymous until revealed. When you rejoin the same world, completed quests, unfinished objective counts and reward claims carry over. If the book is empty, ask the author which book the world should use. [Set up a book for new worlds](Creating-a-Quest-Book#give-new-worlds-this-book).

**Find a quest from an item.** Check **Used in quests** in the tooltip. Hold **Shift** and press your journal key over the item. Select a match if several revealed quests use it. With a supported recipe browser, use **R** for recipes and **U** for uses.

### Keep your next goal visible

Pin a locked destination to follow the steps you can complete now. Open **Settings → Tracker and messages → Pinned quests** to organise your pins. Choose **Still needed** for the combined shopping list across your pins. Drag entries or use **Shift+Up/Down** to put them in order. Collapse a long entry to save space. The tracker remembers that order and hides while the F3 debug screen is open.

**Remember where you left off.** A private note stays on this device. For a party note, press **Done** to share it. **Story and discoveries** records people and places you have found. After seven days away, **Last time…** can show a recap written by the author. The **Journey record** shows your progress through the book.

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
2. **Back up the complete world and configuration** before upgrading. [Updating to 2.1](Server-Administration#update-to-waybound-21) keeps the 2.0 save format. Moving from 1.1 is a one-way upgrade.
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

In **Settings → Look → Chapter size**, choose how the chapter sidebar and top picker look. **Default** restores the 1.1 spacing, with 16-pixel icons and room for long names to wrap. **Compact** keeps the single-line rows and 12-pixel icons from 2.0. **Expanded** uses 20-pixel icons and more space. This preference leaves the menu scale, quest icons and saved sidebar widths alone.

### Pick the view that suits your pack

| Layout | How it works |
| --- | --- |
| **Quest tree** (Default) | Drag to pan and scroll to zoom. **Centre** or **Home** frames the whole chapter. Use **Ctrl+Tab** to switch chapters. |
| **Chapters and details** (MMORPG) | A chapter/collection view with a quest list and a separate detail area when the window has room. Default and Expanded entry styles control list density. |
| **List** (Simple) | Scan a list with icons, status and progress. Open a quest, then use Back or Escape to return to the same place. |

Choose **Settings → Look → Journal layout** to compare previews. You keep the same objectives, pins, rewards and progress when you change layout. The tree fits a chapter the first time you open it and remembers your view when you return. [Canvas background options](Themes-and-Portable-Packs#quest-frames-and-the-canvas).

### Scale and accessibility

Use **Text and menu size** to resize the journal without changing Minecraft’s GUI scale. Tracker size is separate. Under **Accessibility**, try outlined text, colour-safe quest states, reduced motion or progress announcements for Minecraft’s narrator. [Row backgrounds and themes](Themes-and-Portable-Packs#choose-a-theme).

Use **Tab** to focus controls. **Shift+F10** opens actions for a focused quest in creator mode. In Minecraft’s key bindings, you can assign keys to hand in or claim, open Party and guild, pin or unpin the followed quest, and show or hide the tracker. These four shortcuts start unassigned.

### Tracker and notifications

Select a quest and use the **pin** on the left of the footer to pin or unpin it. A gold pin means the quest is on your HUD. Hover over **Rewards** to see how many are ready. Your journal layout determines how pinned quests appear.

| Default | MMORPG | Simple |
| --- | --- | --- |
| Each pinned quest gets a card with a progress bar. | A Quest Log lists pinned quests with their completion percentages. | A compact checklist shows objective counts. |

Open **Settings → Tracker and messages → Tracker size** to choose **1–4**. The default is **2**. Choose **Tracker position** on the same screen. You can adjust reminders and sounds separately. Hiding the tracker keeps your pins.

**Also what comes next** can follow the next available quest in the chapter after you claim a reward. Your other pins stay in place. An empty tracker can suggest a quest without pinning it. If you dismiss an optional quest, use **Show hidden** to find it again.

[Themes and custom appearance](Themes-and-Portable-Packs#themes-icons-and-custom-appearance) · [Destinations and maps](Waypoints-and-the-Browser-Map#quest-destinations-and-terrain-maps)

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)