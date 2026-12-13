## Player, Party and Community quests

Your party decides **who works together**. The Adventurers’ Guild tracks **your own rank**. You can join either one on its own. For invitations, see [Playing Together](Playing-Together#start-a-party). For local work, go to [village requests](Party-Quests-and-Story-Choices#village-requests) or [join the guild](Party-Quests-and-Story-Choices#join-the-adventurers-guild).

### Three progress owners

| Sharing mode | Owner and purpose |
| --- | --- |
| Player | Each player progresses independently. This is the default for ordinary authored quests. |
| Party | Members use one party-owned progress state. A player outside a party has their own solo Party state. |
| Community | Players contribute to a server-owned quest independently of party membership. |

### Create a party

1. Open the **Quest Book** and select **Party and guild** in Settings. Packs with Guilds off show **Party**.
2. Invite an online player. They can choose **Accept** or **Decline** in chat or open the invitations in the party screen. The sender can cancel a pending invitation.
3. The leader can remove members or transfer leadership. Transfer leadership before leaving a party that still has other members.

Parties belong to the world. The default limit is **eight members**. A pack can set it from 2 to 16 without removing anyone already in the party. Invitations expire after **ten minutes**. When the last member leaves, the party disbands. Joining keeps your personal and solo progress separate.

### Contribution rules matter

Ordinary shared inventory objectives can combine eligible online inventories, while other sampled values often use the best member rather than summing unrelated levels or positions. Explicit imported inventory rules preserve their source’s highest-per-player or current-per-player semantics and never sum separate inventories. Event objectives contribute once to the shared objective.

The members present on the roster when a quest finishes qualify for party rewards, including offline members. The original team’s choices and claim history still apply if you leave, get removed or the party disbands. Moving to another party cannot pay the same team prize twice. Community quests use recorded contributions. Check the quest for any minimum contribution.

### Shared control

A Party leader makes shared dialogue and timer/repeat choices. A Community quest requires an operator with **permission level 2** for those controls. Other eligible players can read the conversation and contribute after acceptance. See [dialogue](Party-Quests-and-Story-Choices#dialogue-boards-and-story-choices) and [timers and repetition](Party-Quests-and-Story-Choices#timers-retries-and-repeat-quests).

## Village requests

1. **Find a job.** Open a Quest Board near adult villagers or talk to a Questing Villager. An unconfigured board draws work from nearby professions. If the board is empty, check for villagers within 48 blocks. A board set up by the pack author may show only pack quests.
2. **Read the note.** Check the giver, rarity, payment and deadline. Accept a delivery, hunt or visit. The tracker shows your next step. Hunts exclude mobs identified as coming from spawn eggs or spawners.
3. **Collect payment.** Return to the giver or a board. Use **Hand in all** if several jobs are ready. Leave room for payment. Waybound checks the supplies and space before taking items. Ordinary deliveries skip damaged or modified equipment.

Open **Requests** at the bottom left of the journal to check your jobs and village standing or dismiss an expired request. The icon appears when there is something to view. The tooltip counts only active requests and leaves out zero.

Urgent jobs count down while you’re online. Giving up or missing the deadline leaves your items with you. An expired urgent job costs one point of village standing. There are five standing levels. Each step above the first adds 5% of the base emerald payment. Helping a villager can also improve their prices.

Local offers rotate individually. By default they refresh after one Minecraft day and players outside the guild can hold four requests. Packs can choose 1–30 days and 1–16 active requests. Lowering the limit leaves accepted jobs in place.

## Join the Adventurers’ Guild

Use a **Quest Board within 48 blocks of a village bell**. Open the **Guild card** and choose **Join the guild**. You can join solo. Your card shows your points, next trial and perks. Return to a board near a bell when you qualify for a promotion trial. Offers show base guild points. The trial preview includes your village standing bonus.

| Default ranks | What to look for |
| --- | --- |
| Novice | Complete quests and local contracts. Earlier completions can give up to 300 points when you join. |
| Apprentice | Pick **Slayer**, **Gatherer**, **Artisan** or **Explorer**. Matching requests give 25% more points by default. You can change speciality at a guild hall. |
| Journeyman, Adept and Expert | Check the card for rarer jobs, more active requests and extra offer refreshes. |
| Master and Grandmaster | From Master, you can choose a second speciality and hand in requests remotely. |

By default a first completion earns 10 points. Each Minecraft day, the first three repeats pay full points, the next three pay half and further repeats pay a tenth, with a minimum of one on paid jobs. A reset cannot restore a first-completion award. Eligible party members can earn credit while offline. Community quests credit contributors.

Pack creators can [switch Guilds, Questing Villagers and Quest Boards on or off separately](Creating-a-Quest-Book#choose-which-features-to-use).

## Dialogue, boards and story choices

Offer quests through boards and villagers, then branch stories with recorded choices.

### Add an acceptance conversation

1. Open a quest’s **Details → Dialogue**.
2. Enable dialogue, write each speaker’s lines and add up to **four choices**. You can reserve a reply for players who have completed another quest.
3. Mark at least one choice as accepting the quest. A decline choice closes the conversation without acceptance.
4. Apply the edit and publish it, then include the quest in a Quest Board’s offer pool.

A Quest Board shows each offer’s emblem and a preview of the dialogue or next objective. At a Questing Villager, select the offer to read it before accepting. An unemployed adult villager can claim an accessible Quest Board as a workstation. If you change parties while reading an offer, reopen it so the server can check the new party.

### One choice for the progress owner

Player choices affect that player. The leader chooses once for a Party quest. An operator chooses for a Community quest. Accepted shared choices carry through repeats. A branch that requires a recorded choice needs the **same progress owner** as its source quest.

Choices can give rewards or unlock branches. Read the confirmation before committing to a permanent choice. Declining leaves the quest unaccepted and pays nothing. Reopening a conversation cannot pay the same recorded choice twice.

### Rotate offers

For **pack quests**, sneak and right-click the board with editing enabled. Search for the quests to offer. A board can show pack quests, local requests or both. For the pack quest pool, choose Off, Daily or Weekly and 1–32 offers per cycle. A day takes 24,000 game ticks. The schedule pauses when the world stops ticking. Unlock rules still apply.

Offer rotation **does not reset completion** or make a quest repeatable. Configure [quest repetition](Party-Quests-and-Story-Choices#timers-retries-and-repeat-quests) separately. Use chapter recaps, milestones and reputation to connect the conversation to a larger story.

## Timers, retries and repeat quests

Separate timed attempts, manual repeats, reward-triggered repeats and board rotation.

### Timed attempts

For an **authored quest**, open **Details → Timing → Time limit and repeat**. Start the attempt from its control or acceptance conversation. The server deadline continues while players are offline. A pack can also end an attempt on death and require a wait before retrying. Retrying clears the attempt’s progress. **Submitted items are not refunded.** Urgent village requests use a separate clock that runs while you’re online.

Player quests are controlled by their player. Party leaders control shared Party attempts, and permission-level-2 operators control Community attempts. The same ownership rules apply to start, retry and manual repeat.

### Manual repetition

An author can cap repeats or ask for a streak of consecutive days or weeks in UTC. Weeks begin on Monday. After the cooldown and reward checks, a manual repeat clears objectives, stages, bonuses and contribution counts for the new attempt. The dialogue choice stays recorded. Waybound saves each member’s earned rewards before resetting the attempt, including anyone offline.

### Imported reward-triggered repetition

FTB-style `repeat_on_claim` resets shared tasks after all the claimant’s required reward groups commit, then starts the configured cooldown. A failed or full-inventory claim does not trigger that reset. **Pending teammate rewards** remain durable.

This is a distinct policy from manual repeat. The imported policy supports Player and Party ownership; combinations with Community, dialogue/journey or timed/manual-repeat semantics that cannot be preserved are rejected rather than reinterpreted.

### Rotation is different

A board’s daily or weekly rotation changes the offered subset while the world ticks. It does not reset a one-time quest or reissue rewards. Decide whether the design needs a new offer, a new timed attempt or a new earned reward cycle, then choose the matching control.

Test repeats with offline members and after save/reopen before deploying a live pack. [Keep a coherent backup](Server-Administration#saving-backups-and-troubleshooting).

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)