## Migrating existing FTB progress

If you are taking over the **same world**, use the automatic handover below. For a **different world**, start with the [manual transfer procedure](Server-Administration#manual-transfer-from-a-copied-world). To give a new world quests and fresh player records, [supply a starting book](Server-Administration#supply-the-starting-book-for-a-modpack).

### Automatic handover in the same world

1. Stop the world and back up its complete directory.
2. Keep the original `ftbquests/` and `ftbteams/` world folders.
3. Import the matching quest book in Pack creator and choose **Publish**.
4. If FTB Quests is still installed, stop normally so it can finish saving, remove FTB Quests and its quest-specific addons, then reopen the same world with Waybound.

Waybound checks on activation and server startup, before player journals refresh. It reads saved teams, including offline players, and transfers matching completions, supported partial progress and existing personal/shared reward claims. Existing Waybound progress takes precedence when a conflict requires review. The original source saves are retained.

### Review the transfer

Open **Pack creator → Player progress migration**. Dated reports show matched quests, completions, partial objectives, claimed rewards and entries requiring review. A preview describes the proposed transfer. An applied report records a committed transfer. Reports are also saved under the world’s `data/waybound-import-previews/`.

Matching personal tracker pins and supported auto-pin preferences transfer. Hidden quests appear when they become visible. Players can change **Auto-pin available quests** under Accessibility and controls; retries preserve those choices.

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

The manual commands require **operator level 4**. Review the destination report under `data/waybound-import-previews/`. If valid, use the **exact apply command and token** returned by preview. Changes to source input, definitions, destination progress or membership invalidate that token.

Supported partial/completed tasks, party ownership and claimed personal/shared rewards are preserved together. Reapplying the same history is refused. Unknown formats, missing identities, conflicting or locked teams, changed gameplay, existing destination progress and unrepresentable progressed-repeat histories remain blockers.

### Recovery

Migrated saves use schema 5 and cannot be safely opened by older builds. **Restore the whole stopped-world backup** if needed, not only a progress file or reward journal. Preserve reports and unsuccessful-write evidence for diagnosis.

## Server commands and permissions

To complete or reset a quest, use the commands below with an online player and the quest ID. The reset command shows which personal, party or community record it would affect and asks for confirmation. A reset keeps existing pins and reward records. Completing the reset quest again does not issue a second copy of a reward already paid for that attempt.

### Player and operator commands

| Command | Purpose / access |
| --- | --- |
| `/waybound` | Displays the journal entry-point help. |
| `/waybound validate <namespace:pack>` | Operator level 2. Validates the named JSON under `config/waybound/packs/`; **applies nothing to the world**. |
| `/waybound quest complete <player> <quest_id>` | Operator level 2. Completes the quest for the online player and its applicable personal, party or community record. |
| `/waybound quest reset <player> <quest_id>` | Operator level 2. Shows the affected scope and a confirmation command. Use its single-use token within 60 seconds. A reset preserves existing pins and reward records. |
| `/waybound signal <player> <signal> <value>` | Operator level 2. Reports an absolute Custom-objective value, 0–1,000,000. |
| `/waybound stage grant\|revoke <player> <stage>` | Operator level 2. Changes a namespaced Waybound stage. |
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

These recovery commands require **operator level 2**. **Inspect player inventory/XP and any external provider state** before choosing a resolution. A recorded reason is part of the recovery action. **Do not mark a claim undelivered** merely to issue a replacement when it may already have taken effect.

### Progress migration

Supported FTB progress in the same world transfers automatically on activation or startup, with reports in Creator. For a separate stopped copy, `/waybound progress-import preview <folder>` and its token-bearing apply command require operator level 4. Follow the [complete migration workflow](Server-Administration#migrating-existing-ftb-progress).

## Saving, backups and troubleshooting

To preserve ongoing play, back up the complete stopped world. To distribute just the quest book to new worlds, ship its published definition and any artwork resource pack.

### Supply the starting book for a modpack

An operator can open **J → Settings → Enable quest editing** and use **Pack creator** to build or import a book. **Done** validates and publishes safe changes in the current world. Choose **Work in a draft** to edit privately. To distribute the book, choose **Pack creator → Publish → This world and new worlds**. Include `config/waybound/quests/pack.json` and any custom artwork resource pack. On a dedicated server, the path is relative to the server instance.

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

### Common problems

**The journal is empty**

In a new world, check that the instance contains `config/waybound/quests/pack.json`. Waybound creates the `quests/` and `imports/` folders at startup. Publishing with **This world and new worlds** creates the book file. In an existing world, check its active book, the selected chapter or filter and any visibility rules.

**A converted pack will not activate**

Open the validation report and resolve structural, cycle, permission or size errors. Structurally valid books can activate with individual quests unavailable. Those quests explain the missing provider or rule requiring review.

**Applying an FTB import fails on Windows**

An intermittent failure can occur while saving the migration source snapshot. Keep the source files and diagnostic log, then retry through Creator. Report repeated failures. The cause remains under investigation.

**An image or icon is missing**

**Enable the required resource pack** on every client and verify the resource ID. Importing a reference does not supply another mod’s artwork.

**A reward or submission is held**

Ask an operator to inspect its review entry and reconcile actual delivery. Repeated clicks or partial save rollback are not recovery procedures.

**A browser login stops working**

Keep Minecraft connected and request a fresh code. Codes expire after two minutes; logout, membership/pack changes, reload and restart can revoke sessions.

**A client cannot join**

Check the Minecraft version, loader and required dependencies. Install matching Waybound versions on the client and server.

### Report a reproducible issue

Record the **Waybound, Minecraft, loader, Java and relevant optional-mod versions**; the action, expected result and actual result; and a sanitized log or screenshot. Reproduce on a disposable copy when possible. Do not include login codes, private addresses or unrelated player data. Downgrade and cross-loader save migration are not certified recovery paths.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
