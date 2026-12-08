## Player, Party and Community quests

The quest’s **Progress sharing** setting decides whose progress advances. Its reward setting decides who can claim. To get a group playing first, [invite a friend from the Party tab](Playing-Together#start-a-party).

### Three progress owners

| Sharing mode | Owner and purpose |
| --- | --- |
| Player | Each player progresses independently. This is the default for ordinary authored quests. |
| Party | Members use one party-owned progress state. A player outside a party has their own solo Party state. |
| Community | Players contribute to a server-owned quest independently of party membership. |

### Create a party

1. Open the **Quest Book**, select **Party** in the journal header and create a named party.
2. Invite an online player. Chat identifies the inviter and party. The Party tab shows outstanding invites. A recipient can accept or decline, and a sender can cancel before acceptance.
3. The leader can remove members or transfer leadership. Transfer leadership before leaving a party that still has other members.

Parties are local to the world, support up to **eight members**, and invitations expire after **ten minutes**. The last member leaving disbands the party. **Joining does not merge earlier progress** from Player or solo quests.

### Contribution rules matter

Ordinary shared inventory objectives can combine eligible online inventories, while other sampled values often use the best member rather than summing unrelated levels or positions. Explicit imported inventory rules preserve their source’s highest-per-player or current-per-player semantics and never sum separate inventories. Event objectives contribute once to the shared objective.

Party eligibility is frozen on completion, including offline members; late joiners do not gain previous claims. Community eligibility is based on recorded contributors. Keep the quest’s configured reward policy in mind, especially single-claim team rewards.

### Shared control

A Party leader makes shared dialogue and timer/repeat choices. A Community quest requires an operator with **permission level 2** for those controls. Other eligible players can read the conversation and contribute after acceptance. See [dialogue](Party-Quests-and-Story-Choices#dialogue-boards-and-story-choices) and [timers and repetition](Party-Quests-and-Story-Choices#timers-retries-and-repeat-quests).

## Dialogue, boards and story choices

Offer quests through boards and villagers, then branch stories with recorded choices.

### Add an acceptance conversation

1. Open a quest’s **Details → Dialogue**.
2. Enable dialogue, write the conversation and add up to **four choices**.
3. Mark at least one choice as accepting the quest. A decline choice closes the conversation without acceptance.
4. Apply the edit and publish it, then include the quest in a Quest Board’s offer pool.

The Quest Board shows each offer’s emblem and a preview of its dialogue or next objective. At a Questing Villager, select a quest anywhere along its row to read the offer. Both present the conversation before acceptance. An unemployed adult villager can claim an accessible Quest Board through normal workstation behaviour. The server validates the current nearby board/villager session and the offered quest; stale interactions cannot accept a quest for a newly joined party.

### One choice for the progress owner

Player choices affect that player. The Party leader chooses once for the party; an operator chooses once for Community progress. Accepted shared choices persist across repetition. A branch requiring a recorded choice must use the **same ownership** as its source quest.

Choices can grant their own rewards and unlock branches. Consequential permanent choices can ask for confirmation before acceptance. Declining does not accept the quest or issue its choice rewards; choosing again never grants the same recorded choice reward twice.

### Rotate offers

In a board’s Rotation settings, choose Off, Daily or Weekly and 1–32 offers per cycle. Daily is 24,000 elapsed game ticks; weekly is seven such days. The schedule pauses when the world stops ticking. Normal unlock rules can reduce the number of offers visible to a player.

Offer rotation **does not reset completion** or make a quest repeatable. Configure [quest repetition](Party-Quests-and-Story-Choices#timers-retries-and-repeat-quests) separately. Use chapter recaps, milestones and reputation to connect the conversation to a larger story.

## Timers, retries and repeat quests

Separate timed attempts, manual repeats, reward-triggered repeats and board rotation.

### Timed attempts

Use quest **Details → Timing → Time limit and repeat**. A timed quest starts through its explicit control or applicable acceptance dialogue. Its server deadline **continues while players are offline**. An expired attempt cannot complete; Retry clears attempt progress and starts a new cycle, so an old submission receipt cannot refill the new attempt.

Player quests are controlled by their player. Party leaders control shared Party attempts, and permission-level-2 operators control Community attempts. The same ownership rules apply to start, retry and manual repeat.

### Manual repetition

A manual repeat must satisfy its cooldown and reward-handling requirements. It clears objective counts, stages, bonuses and Community contribution records for the new cycle. The **committed dialogue choice remains**. Every completed recipient’s reward entitlement must be journalled before a manual reset replaces the completion snapshot, including offline recipients.

### Imported reward-triggered repetition

FTB-style `repeat_on_claim` resets shared tasks after all the claimant’s required reward groups commit, then starts the configured cooldown. A failed or full-inventory claim does not trigger that reset. **Pending teammate rewards** remain durable.

This is a distinct policy from manual repeat. The imported policy supports Player and Party ownership; combinations with Community, dialogue/journey or timed/manual-repeat semantics that cannot be preserved are rejected rather than reinterpreted.

### Rotation is different

A board’s daily or weekly rotation changes the offered subset while the world ticks. It does not reset a one-time quest or reissue rewards. Decide whether the design needs a new offer, a new timed attempt or a new earned reward cycle, then choose the matching control.

Test repeats with offline members and after save/reopen before deploying a live pack. [Keep a coherent backup](Server-Administration#saving-backups-and-troubleshooting).

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
