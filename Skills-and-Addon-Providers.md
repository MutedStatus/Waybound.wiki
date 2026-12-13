## Skills, spells and optional providers

Match your Minecraft version and loader to the table below before adding a skill or spell objective. For a server script or a mod that supplies its own objective, see [custom signals and addon providers](Skills-and-Addon-Providers#addon-providers-and-custom-signals).

### Available operations

The provider catalog includes LevelUP XP, Just Leveling aptitude levels, Pufferfish XP/points/skill unlocks and Iron’s learned-spell rewards. Learning an Iron’s spell **does not equip it or supply a spellbook**. Spell Engine supports cast objectives; no general learned-spell reward API is enabled.

| Minecraft / loader | Enabled provider versions |
| --- | --- |
| 1.20.1 Forge | Just Leveling Fork 1.2.1; Iron’s 1.20.1-3.15.3 / 3.15.4 |
| 1.20.1 Fabric | Pufferfish 0.16.5; Spell Engine 0.15.12+1.20.1 |
| 1.21.1 NeoForge | LevelUP 1.21.1-neo-5; Just Leveling Fork 1.2.9; Iron’s 1.21.1-3.15.6 / 3.16.3; Spell Engine 1.10.7 |
| 1.21.1 Fabric | Pufferfish 0.17.3; Spell Engine 1.9.9+1.21.1 |
| 26.1.2 Fabric | Pufferfish 0.19.1; Spell Engine 1.10.9+26.1.2 |
| 26.1.2 NeoForge | These skill and spell integrations are unavailable on this target |

**Cobblemon.** On Minecraft 1.21.1, the integration targets Cobblemon 1.7.3. A quest can check a Pokémon’s species or level in the player’s carried party. Stored Pokémon do not count. In-game compatibility with that build still needs verification.

### Cast and healing rules

Iron’s counts matching accepted cast events, including recasts and continuous pulses. Spell Engine counts **completed releases by default**; its optional channel setting counts successful channel pulses individually. Starting or cancelling a cast does not satisfy the default completed-release rule. Acceptance, ownership, stage, sequence and timer gates still apply.

Supported healing hooks credit **actual restored health** to the effective caster through combat-support rules. Overheal and self-healing do not award support for another player.

### Delivery and compatibility

Native rewards use durable claims and provider receipts. Caps, cancellation, partial delivery and uncertain persistence require **administrator review**; they are not silently successful or automatically replayed. Missing/incompatible providers preserve definitions and report unavailable capability instead of awarding a substitute.

Native gameplay, multiplayer and save-cost testing for these spell-cast and progression-reward operations is **still pending**. Provider dependencies must also match their own requirements. The separate Create verification covers its own supported combinations.

## Addon providers and custom signals

Extend Waybound on the server with typed objectives and durable reward handlers.

### Choose the smallest integration

Custom and Stage objectives offer simple server-authoritative hooks. `WayboundObjectives.reportCustom` reports an absolute current value for a namespaced signal; it is not an increment. `setStage` grants or revokes a named player/world stage, and `hasStage` reads it. Report only **verified server state**.

Java addons and KubeJS server scripts can listen for quest starts, objective progress, completions, reward claims and stage changes. They can query visible quests, complete a quest or request a confirmed reset. A reset keeps the original claim history.

Custom values are bounded to 0–1,000,000 and only eligible active objectives accept them. Re-report current values when login/unlock behaviour requires it. Stage grants persist; revoking a stage can stop an unfinished requirement but does not revoke earned completion.

### Typed provider registration

`dev.muted.waybound.api.WayboundAddons` registers objective and reward providers with namespaced IDs, labels, icons, help and generated fields. Field kinds are TEXT, ID, INTEGER and BOOLEAN, with at most 16 fields. `count` is reserved. Missing providers, duplicate identities and invalid definitions are rejected.

Build against the exact Waybound/Minecraft/loader target and use its lifecycle adapter. The API is **experimental** and is not a promise of binary compatibility across loaders or versions. Do not shade Waybound or assume a public Maven coordinate. Keep client-only classes out of common/server providers.

On the server thread, `WayboundAddons.guildRank(ServerPlayer)` returns an `Optional<String>` containing the rank ID. It is empty when guilds are disabled or the player has not joined. `WayboundEvents.listen` receives `guild_promoted` after a successful trial. Its key is the new rank ID. Treat this as a notification so a listener does not pay the promotion reward again.

### Objective and reward responsibilities

Objective samplers must be cheap, read-only and nonblocking on the server thread. Validate configured native IDs before activation. Use party summation only for quantities that genuinely add.

Reward preflight **must not mutate state**. A grant callback receives claim, reward and attempt identifiers; deduplicate persistent effects by **claim ID + reward ID**, not attempt ID. Persist external effects before returning. Multiple mods are not a single atomic transaction, so uncertain partial delivery goes to review rather than automatic retry.

Removing a provider can block definitions and pending claims that still reference it. **Replace the affected content and reconcile rewards** before removing an addon.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
