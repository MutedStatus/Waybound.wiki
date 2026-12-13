## Update to Waybound 2.1

**From 2.0**, stop the game and server, then back up the world and configuration. On a copy, replace the JAR on the server and all clients, keeping the same Minecraft version and loader. Fabric also needs Fabric API. Open the existing book and check your chapters, party progress, pins and outstanding rewards. No reimport is needed.

The chapter list starts at **Default**. Choose **Settings → Look → Chapter size → Compact** for the spacing used in 2.0.

**From 1.1**, follow the backup and verification steps below. The one-way save upgrade introduced in 2.0 also applies to 2.1.

## Upgrade from Waybound 1.1 to 2.0

**Stop the game or server and back up the whole world first.** Waybound 2.0 upgrades the progress format to schema 6. Keep the complete 1.1 backup and mod set for rollback. Opening a converted world with 1.1 is unsafe.

1. Copy the stopped world, `config/waybound/`, client preferences, key bindings, artwork and mod list. Verify the backup and test on a separate copy.
2. Keep the same Minecraft version and loader. Replace the Waybound file on the server and every client. The 2.0 network protocol is 27. Fabric also needs the matching Fabric API.
3. Open the world’s existing book. **Skip the FTB importer** when upgrading a Waybound world. Compare a partially completed quest, party roster, pins, claimed and unclaimed rewards, board offers and any unpublished draft.
4. Restart the test server, rejoin and check those records again. Read the log before using the update on the live world. If you need to go back, restore the entire pre-upgrade backup together.

An older book starts with the guild, villagers and boards enabled unless it specifies otherwise. Existing boards keep their configured quests. [Choose which features players can use](Creating-a-Quest-Book#choose-which-features-to-use).

### Changing Minecraft versions

Changing Minecraft versions is a separate migration. On a **Fabric 1.21.1 to 26.1.2** move, the journal can open empty because the new server looks for the saved data in a different folder. Stop there. Do not publish an empty replacement.

For this Fabric move, begin with another verified copy of the stopped 1.21.1 world. Before the first 26.1.2 start, check that both source files exist and both destinations are absent. Create the destination folder in the copy and copy these two files, keeping the originals.

| Source inside the copied world | Destination inside the same copy |
| --- | --- |
| `data/waybound.dat` | `dimensions/minecraft/overworld/data/waybound/progress.dat` |
| `data/waybound_stages.dat` | `dimensions/minecraft/overworld/data/waybound/stages.dat` |

If a source is missing or either destination exists, stop and compare backups. Keep the rest of the world intact, including the reward and hand-in journals. Check stages as well as progress and claims on the working copy. This procedure covers that Fabric pair only.

## Migrating existing FTB progress

If you are taking over the **same world**, use the automatic handover below. For a **different world**, start with the [manual transfer procedure](Server-Administration#manual-transfer-from-a-copied-world). To give a new world quests and fresh player records, [supply a starting book](Server-Administration#supply-the-starting-book-for-a-modpack).

### Automatic handover in the same world

1. Stop the world and back up its complete directory.
2. Keep the original `ftbquests/` and `ftbteams/` world folders.
3. Import the matching quest book in Pack creator and choose **Publish**.
4. If FTB Quests is still installed, stop normally so it can finish saving, remove FTB Quests and its quest-specific addons, then reopen the same world with Waybound.

Waybound checks on activation and server startup, before player journals refresh. It reads saved teams, including offline players, and transfers matching completions, supported partial progress and existing personal/shared reward claims. Existing Waybound progress takes precedence when a conflict requires review. The original source saves are retained.

### Review the transfer

Open **Pack creator → Tools → Player progress migration** with import and admin access. Dated reports distinguish a preview from an applied transfer. Compare matched completions, partial objectives and reward claims. The review separates blocked quests and teams with uncertain ownership from eligible records. Reports are also saved under the world’s `data/waybound-import-previews/`.

Matching personal tracker pins and supported auto-pin preferences transfer. Hidden quests appear when their visibility rules allow it. A retry preserves personal tracking choices.

Supported repeatable quests retain their cycle, partial progress, cooldown and claim ownership. Ambiguous history holds the affected quest for review while unrelated quests continue. Keep the complete records when diagnosing a hold.

### Manual transfer from a copied world

The operator workflow below handles a different stopped source world or a blocked transfer. Use a separate working copy of the destination and activate its matching definitions first. Keep the same installed content and tag configuration for definition import and progress preview. This workflow supports version-1 SNBT and JSON5 team saves.

### Copy the stopped source bundle

```text
config/waybound/progress-imports/my_pack/
  quests/data.snbt
  quests/chapters/*.snbt
  quests/reward_tables/*.snbt
  ftbquests/*.snbt
  ftbteams/player/*.snbt
  ftbteams/party/*.snbt
```

Keep the original filenames, including their JSON5 equivalents where used. Include reward tables and party folders when present. For fluid tasks, record the original loader in `quests/waybound-source.snbt`, using `{loader:"fabric"}`, `{loader:"forge"}` or `{loader:"neoforge"}`, matching the definition import.

### Preview, inspect, apply

```text
/waybound progress-import preview my_pack
```

The manual commands require **operator level 4** by default. Check the destination report under `data/waybound-import-previews/`. If valid, use the **exact apply command and token** returned by preview. Changes to the source, definitions, destination progress or membership invalidate that token.

Supported partial/completed tasks, party ownership and claimed personal/shared rewards are preserved together. Reapplying the same history is refused. Unknown formats, missing identities, conflicting or locked teams, changed gameplay, existing destination progress and unrepresentable progressed-repeat histories remain blockers.

### Recovery

For recovery, restore the whole stopped-world backup. Never combine player records, reward receipts and hand-ins from different points in time. Keep the reports and failed-write logs for diagnosis.

## Server commands and permissions

Open **Quest administration** from Settings or the **Pack creator** settings page. Find the online player, party and quest. Check whose record will change before confirming a completion or reset. The world activity log records administrative progress changes. Resetting keeps pins and claims. Completing that attempt again cannot pay a second copy.

By default, operators at level 2 have these permissions. A server can delegate them individually through LuckPerms. Waybound checks access again when the action runs.

| Permission | What it allows |
| --- | --- |
| `waybound.edit` | Create and edit the quest draft. |
| `waybound.publish` | Publish with edit access. Changes to command or script payouts also need operator approval. |
| `waybound.import` | Import a book with edit access. The progress migration screen also checks admin access. |
| `waybound.admin` | Inspect progress, manage quests and review payments and submissions. |

The separate manual progress transfer commands use `waybound.progress-import` and default to level 4.

### Player and operator commands

| Command | Purpose / access |
| --- | --- |
| `/waybound` | Displays the journal entry-point help. |
| `/waybound validate <namespace:pack>` | Edit access. Checks the named JSON under `config/waybound/packs/` without applying it. |
| `/waybound quest complete <player> <quest_id>` | Admin access. Completes the applicable personal, party or community record for the online player. |
| `/waybound quest reset <player> <quest_id>` | Admin access. Review the affected record and use the single-use confirmation within 60 seconds. Existing pins and payments stay recorded. |
| `/waybound quest test <player> <quest_id> [percent]` | Admin access. Omit the percentage to check completion. Use 1–99 to test a progress threshold, for example to open a gate halfway through a community build. |
| `/waybound signal <player> <signal> <value>` | Admin access. Reports an absolute Custom-objective value, 0–1,000,000. |
| `/waybound stage grant\|revoke <player> <stage>` | Admin access. Changes a namespaced Waybound stage. |
| `/waybound web login` | Connected player. Issues a **short-lived, one-use code** for that player’s map. |
| `/waybound web revoke` | Connected player. Revokes their outstanding web codes and sessions. |
| `/waybound web status` / `reload` | Operator level 2. Reads status or reloads world-local configuration; reload revokes sessions. |

### Resolve delivery only after checking the actual result

```text
/waybound rewards review
/waybound rewards resolve <claim> delivered <reason>
/waybound rewards resolve <claim> confirmed-undelivered <reason>

/waybound submissions review
/waybound submissions resolve <id> confirmed-consumed <reason>
/waybound submissions resolve <id> confirmed-unconsumed <reason>
```

These commands need admin access. Inspect inventory, XP and external provider records before resolving an uncertain delivery. Record why you chose that outcome. If the records themselves are damaged, stop and back up all files together before using `/waybound rewards repair` or `/waybound submissions repair`. Keep the log. Repairing the files cannot establish whether an external reward reached a player.

**Give back reward** in Quest administration can replace one eligible personal item or XP payout once. The original stays claimed. Shared, repeatable, scripted, split or uncertain payments are excluded. Never mark a claim undelivered to generate a replacement.

### Progress migration

Supported FTB progress in the same world transfers automatically on activation or startup, with reports in Creator. For a separate stopped copy, `/waybound progress-import preview <folder>` and its token-bearing apply command default to operator level 4. Follow the [complete migration workflow](Server-Administration#migrating-existing-ftb-progress).

## Saving, backups and troubleshooting

To preserve ongoing play, back up the complete stopped world. To distribute just the quest book to new worlds, ship its published definition and any artwork resource pack.

### Supply the starting book for a modpack

With editing access, open **J → Settings → Pack creator → Enable quest editing**. With publish access, **Done** checks and publishes safe live edits to the current world. Use **Draft mode** to keep changes unpublished. Choose **Pack creator → Publish → This world and new worlds** to create `config/waybound/quests/pack.json`. Include that file and the artwork resource pack in the modpack. Dedicated servers use their own instance folder.

New worlds use the configured book and start with fresh progress. An existing Waybound world loads its own active book, objectives, party data and reward claims. To update just that save, use **Publish → This world only**.

### Save the right thing

| Data | Location / purpose |
| --- | --- |
| Saved creator draft | `<world>/waybound/creator/draft.json` |
| Definition export | `<world>/waybound/creator/exports/pack.json` |
| Default quest book for new worlds | `config/waybound/quests/pack.json` in the server or singleplayer instance |
| Active data, 1.20.1 / 1.21.1 | `<world>/data/waybound.dat` |
| Active data, 26.1.2 | `<world>/dimensions/minecraft/overworld/data/waybound/progress.dat` |
| Appearance preferences | `config/waybound-client.json` on each client |

A definition export is **not a progress backup**. **Save and stop the world**, then copy the **entire world directory** so player data, party membership, rewards and submission journals belong to the same moment. Keep a separate working copy for upgrades and migrations. Do not delete journals or mix files from different backups.

Include **every segment** of the reward and submission journals. A warning at 75% capacity gives you time to check them. Publication history keeps the latest 32 snapshots and all snapshots from the past seven days. Keep a full stopped-world backup as well.

### Common problems

**The journal is empty**

In a new world, check that the instance contains `config/waybound/quests/pack.json`. Waybound creates the `quests/` and `imports/` folders at startup. Publishing with **This world and new worlds** creates the book file. In an existing world, check its active book, the selected chapter or filter and any visibility rules.

**A converted pack will not activate**

Choose **Check for problems** in Pack creator. Resolve structural, cycle, permission and size errors first. A valid book can be published with individual quests locked. Review the missing provider or unsupported rule before changing those quests.

**Applying an FTB import fails on Windows**

Waybound retries brief file locks. If **Accept** still fails, keep the source and log, check that the draft and source are current and preview again. Use **Copy path** to find the server report when available.

**An image or icon is missing**

**Enable the required resource pack** on every client and verify the resource ID. Importing a reference does not supply another mod’s artwork.

**A reward or submission is held**

Ask an operator to inspect its review entry and reconcile actual delivery. Repeated clicks or partial save rollback are not recovery procedures.

**A browser login stops working**

Keep Minecraft connected and request a fresh code. Codes expire after two minutes; logout, membership/pack changes, reload and restart can revoke sessions.

**A client cannot join**

Check the Minecraft version, loader and required dependencies. Install matching Waybound versions on the client and server.

### Report a reproducible issue

Include the Waybound, Minecraft, loader, Java and relevant mod versions. Describe what you did, what you expected and what happened. Reproduce on a disposable copy when possible. Remove login codes, private addresses and unrelated player data from screenshots and logs.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)