## Objectives and resource submissions

Read the verb on the objective. **Have** checks what you hold, **Craft** counts making the item, and **Submit resources** hands it in. If the quest is already complete, [collect its reward](Objectives-and-Rewards#claim-a-quests-reward).

### Read what the objective actually requires

| Kind | Typical behaviour |
| --- | --- |
| Have items / current XP levels | Checks current state. Ordinary possession checks **do not consume items or XP**. |
| Craft / defeat entities | Records eligible server events after the quest’s collection gates allow them. |
| Use item | Counts successful native use starts with either hand. Failed or cancelled uses do not count. |
| Visit dimension, biome or location | Records the qualifying visit. Biomes can use exact IDs or biome tags. A location includes its dimension, coordinates and radius. |
| Find structure | Checks whether the player is inside a generated structure piece; it does not scan unexplored world generation. |
| Advancement | Requires the complete advancement or an explicitly named criterion. |
| Checkmark | The author can supply the prompt. An eligible player can press **Mark done** directly on a quest with one pending Checkmark. Start a timed quest before checking off its objective. |
| **Submit resources** | Explicitly consumes the remaining matching items, XP points or levels and records partial contributions. |

### When progress counts

Normal prerequisites, acceptance dialogue, active steps, task order and time limits can all gate progress. A creator may enable **flexible collection** before prerequisites, but completion still requires the appropriate unlock conditions. Current-state objectives normally need to be satisfied together; already earned quest completion remains earned if those resources are later lost.

Imported tasks can use different documented inventory rules: highest-held counts, main-inventory-only checks or current full inventory. Follow the quest’s description and import rules rather than assuming every “have item” task counts identically.

### Submitting is deliberate

The server checks ownership, quest revision and attempt before accepting a resource debit. Interrupted submissions with uncertain results are held for **administrator review** rather than charged again automatically. Contact the server administrator if a submission is stuck; do not delete progress files or repeatedly restore old player data.

### Machines and energy

With Create installed on a supported target, objectives can require building a machine, inspecting its layout and speed, or looking at or riding a contraption. A build objective counts the player placing the anchor or final required part after unlock. [Create objectives and lessons](Create-Machines-and-Ponder#create-machines-and-ponder-lessons).

Energy-delivery objectives accept power through Waybound’s **Task Screen**. Assign the objective before connecting power. Normal placement binds Party progress when grouped; sneak-placement binds Personal progress. Fabric input needs the compatible Team Reborn Energy API. The screen retains its original owner and quest attempt.

Click an objective’s item icon to look up its recipe in a supported browser. [Recipe browser settings](Maps-Recipes-and-Create#look-up-recipes) · [Ordered objectives](Quest-Design#steps-branches-and-discoveries)

## Claim a quest’s reward

Open the completed quest and choose **Claim**, or use **Rewards** for the whole book. A choice reward asks you to select a prize. If an item cannot fit, other eligible rewards can pay immediately and the remaining items stay available after reconnecting.

## Rewards, choices and delivery

Claim earned rewards, handle full inventories and understand shared entitlements.

### Earn first, then claim

Quest completion records the reward definition and its eligible recipients. Later quest edits do not let a client choose arbitrary amounts or replace an already earned reward. Open **Rewards**, make any required choices and confirm Claim.

Item rewards preserve their configured native item data. **XP points and XP levels are separate units**. Large item rewards deliver what fits and retain the remainder for a later claim. Make room and claim again. Saved partial delivery prevents duplicate rewards, and a full inventory keeps the remaining items in the claim.

### Choice and random rewards

A reward table can give every entry, let the player pick one, or draw weighted prizes with an optional chance of an empty result. A claim containing several choice tables needs one choice from each. The **first valid claim locks its selections and random results** before delivery, even when the inventory is full. Make room and retry to receive that same outcome; reconnecting or restarting does not reroll it.

### Who receives shared rewards?

Party completion normally freezes eligibility for the members at completion, including **offline members**. A late joiner does not inherit historical rewards. Community rewards belong to recorded contributors. Imported policies can instead create a single shared team entitlement, individual groups or automatic rewards, so the creator’s configured policy remains important.

Leaving a party does not erase an earned entitlement. A shared repeat also does not discard another eligible player’s pending reward. For reward-triggered repetition, all required reward groups for the claimant must commit before the shared reset.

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
