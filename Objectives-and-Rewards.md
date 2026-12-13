## Objectives and resource submissions

Read the verb on the objective. A collection goal can remember what you gathered. A possession check asks what you have now. **Submit resources** takes a payment. For a completed quest, [collect its reward](Objectives-and-Rewards#claim-a-quests-reward).

### Read what the objective actually requires

| Kind | Typical behaviour |
| --- | --- |
| Collect items | A new collection goal remembers the items after you use them. An author can require current possession instead. Older quests keep their original rule. |
| Have items / current XP levels | Checks current state and leaves your items or XP with you. |
| Craft / defeat entities | Records eligible server events after the quest’s collection gates allow them. |
| Use item | Counts successful native use starts with either hand. Failed or cancelled uses do not count. |
| Visit dimension, biome or location | Records the qualifying visit. Biomes can use exact IDs or biome tags. A location includes its dimension, coordinates and radius. |
| Find structure | Checks whether the player is inside a generated structure piece; it does not scan unexplored world generation. |
| Advancement | Requires the complete advancement or an explicitly named criterion. |
| Place, mine, breed, tame, fish or trade | The author can use lifetime statistics for mining, breeding, fishing and trading. Taming uses advancement progress. |
| Weather, time or effects | Check an active effect, the weather or a time window. A window can cross midnight. |
| Checkmark | The author can supply the prompt. An eligible player can press **Mark done** directly on a quest with one pending Checkmark. Start a timed quest before checking off its objective. |
| **Submit resources** | Explicitly consumes the remaining matching items, XP points or levels and records partial contributions. |

### When progress counts

Normal prerequisites, acceptance dialogue, active steps, task order and time limits can all gate progress. A creator may enable **flexible collection** before prerequisites, but completion still requires the appropriate unlock conditions. Current-state objectives normally need to be satisfied together; already earned quest completion remains earned if those resources are later lost.

An author can ask for any two of three main objectives. A bonus goal does not count towards that minimum. Imported tasks may check the highest amount a single player held, the main inventory alone or the current full inventory. [Read the import rules](Import-Formats-and-Review#inventory-semantics-stay-explicit).

### Submitting is deliberate

The server checks ownership, quest revision and attempt before accepting a resource debit. Interrupted submissions with uncertain results are held for **administrator review** rather than charged again automatically. Contact the server administrator if a submission is stuck; do not delete progress files or repeatedly restore old player data.

### Machines and energy

With Create installed on a supported target, objectives can require building a machine, inspecting its layout and speed, or looking at or riding a contraption. A build objective counts the player placing the anchor or final required part after unlock. [Create objectives and lessons](Create-Machines-and-Ponder#create-machines-and-ponder-lessons).

Energy-delivery objectives accept power through Waybound’s **Task Screen**. Assign the objective before connecting power. Normal placement binds Party progress when grouped; sneak-placement binds Personal progress. Fabric input needs the compatible Team Reborn Energy API. The screen retains its original owner and quest attempt.

**Stock station.** Put a barrel directly below the Task Screen. Feed it by hand, hopper or pipe. Stay within 16 blocks as the owner for Waybound to check the stock. The items stay in the barrel.

**Build pattern.** Set one anchor and up to 16 blocks relative to it. Waybound recognises four rotations. **Show ghost at anchor** lets players see which parts are missing. Use the separate Create objectives if the machine also needs to turn at a particular speed.

Click an objective’s item icon to look up its recipe in a supported browser. [Recipe browser settings](Maps-Recipes-and-Create#look-up-recipes) · [Ordered objectives](Quest-Design#steps-branches-and-discoveries)

## Claim a quest’s reward

Choose **Claim** on the quest or **Shift-click** its completed node in the tree. **Rewards** shows how many are waiting. Use **Claim all** at the top for eligible rewards. If there is a single choice group, selecting a prize claims it. If your inventory fills up, make room and collect the remainder later.

## Rewards, choices and delivery

Claim earned rewards, handle full inventories and understand shared entitlements.

### Earn first, then claim

The quest records its rewards and eligible recipients at completion. Editing the quest later preserves those earned rewards. A claim with more than one choice group needs a selection in each group.

Item rewards preserve their configured native item data. **XP points and XP levels are separate units**. Large item rewards deliver what fits and retain the remainder for a later claim. Make room and claim again. Saved partial delivery prevents duplicate rewards, and a full inventory keeps the remaining items in the claim.

### Choice and random rewards

A reward table can give every entry, let the player pick one, or draw weighted prizes with an optional chance of an empty result. A claim containing several choice tables needs one choice from each. The **first valid claim locks its selections and random results** before delivery, even when the inventory is full. Make room and retry to receive that same outcome; reconnecting or restarting does not reroll it.

**Token exchange** takes the specified payment, lets the player pick one reward and reopens after the claim. A **loot crate** gives a placeable barrel that rolls its contents on first opening. For a personal hunt, a pack can guarantee an item after a set number of direct kills without finding it. Mob drops must be enabled.

### Who receives shared rewards?

Party completion normally freezes eligibility for the members at completion, including **offline members**. A late joiner does not inherit historical rewards. Community rewards belong to recorded contributors. Imported policies can instead create a single shared team entitlement, individual groups or automatic rewards, so the creator’s configured policy remains important.

If you leave or your party disbands, you keep access to earned rewards. The original team’s claim history follows the reward. Changing parties cannot pay that prize twice. In a shared repeat, other eligible players retain their pending rewards.

### A claim needs review

Waybound records delivery intent and receipts. If a failure leaves an external effect or **delivery uncertain**, it holds the claim for an administrator instead of blindly trying again. Administrators must reconcile the actual inventory, XP or provider state before resolving it.

[Author reward tables](Objectives-and-Rewards#authoring-reward-tables) · [Administrator review commands](Server-Administration#server-commands-and-permissions)

## Authoring reward tables

Give a bundle of rewards, let a player choose, or draw weighted prizes. The first valid claim saves the result.

### Create a table

Choose **Rewards + → Loot table**. Add item, XP-point or XP-level entries, configure their amounts and weights, then Apply. Use held item to retain supported native item data. Duplicate and Move up/down work on the staged table; Cancel discards its uncommitted edits.

| Mode | Result |
| --- | --- |
| Weighted random | Draws the configured number of times with replacement. Positive weights set relative chances. |
| Player chooses one | The earning player chooses exactly one entry. Weights, roll count and empty weight are ignored. |
| Random with empty chance | Weighted draws include a separately weighted outcome that awards nothing. |
| Every entry | Gives each entry once. For example, put bread and torches in one table to give both as a supply kit. |

### Understand the displayed chances

Weights 1 and 3 produce 25% and 75% chances **per draw**. Adding empty weight 4 in empty-chance mode produces 12.5%, 37.5% and 50% empty. Repeated draws can select the same entry; per-draw chance is not the chance of receiving an entry over the whole claim.

In random modes, zero-weight entries are **guaranteed once** when total eligible weight is positive. If the total is zero, nothing is awarded, including those entries. The editor identifies guaranteed, chosen and empty results.

### Limits and delivery

A table accepts **1–256 entries**. Random modes draw **1–64 times**. A claim can resolve to at most **256 rewards**, including guaranteed entries and rewards drawn from nested tables. Definitions and resolved reward data each have a **48 KiB** budget, with **4 KiB** for choice IDs.

Tables can contain other tables up to **eight nested levels**. Use **Player chooses one** at the top level. For example, let a player choose a farming kit or a mining kit, then use **Every entry** inside each kit to give all its contents. Table entries must use reward types Waybound supports there.

This is Waybound’s reward-table format, not an arbitrary Minecraft datapack loot-context evaluator. Results are frozen before delivery; a full inventory **does not create a free reroll**. See [claiming and recovery](Objectives-and-Rewards#rewards-choices-and-delivery).

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
