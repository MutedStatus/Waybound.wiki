## Quest destinations and terrain maps

Mark authored destinations without loading distant chunks or replacing your map mod.

### Choose a marker mode

Open a quest’s **Map marker** settings. From objectives uses supported objective locations and nearby loaded entity matches. Fixed destination stores a dimension and coordinates, with shortcuts for your position or targeted block. No marker disables the quest’s destinations.

Only **visible, unlocked, unfinished quests** supply markers. Tracking is not required. Creator drafts and simulated player previews do not publish live destinations. Completing a quest removes its marker.

### What a marker means

A fixed destination can point to a dungeon, boss arena or quest giver beyond loaded chunks. It is an authored destination, **not proof that a boss is currently alive there**. Waybound does not load or search distant chunks to discover mobs. Nearby entity markers are bounded to 256 nearest quest/entity pairs.

### Optional terrain-map integrations

Supported JourneyMap and Xaero integrations display compact quest markers and group nearby destinations. On supported full-screen map versions, selecting a marker opens the quest or a chooser for grouped quests. These temporary overlays do not replace native mob radar or modify saved player waypoints.

Compatibility is specific to the **installed map version and loader**. The integration status distinguishes available, missing and unsupported adapters. Do not infer one target’s support from another or install an arbitrary map release expecting identical behaviour.

### Browser maps

The built-in Waybound browser quest map shows an authenticated quest graph and progress. JourneyMap Webmap is a separate optional terrain service. Its Waybound destinations are available only on the hosting computer. Keep the addon’s local Waybound routes local. Use the [built-in map guide](Waypoints-and-the-Browser-Map#browser-quest-map) for private Player/Party/Community quest views.

The JourneyMap Webmap 1.0.11 connection supports Fabric and NeoForge on Minecraft 1.21.1 and 26.1.2. Its 1.20.1 edition requires Java 21, while Waybound’s supported 1.20.1 profiles use Java 17. Use the matching in-game terrain-map integration on those profiles.

## Browser quest map

Enable a read-only map, issue player login codes and revoke access safely.

### What it shows

The optional browser map displays **authorized** Player, Party and Community quests, chapters, connections, objective progress and destinations. It does not show terrain or remotely accept quests, spend resources, claim rewards or execute commands. Your Minecraft server supplies your map and progress.

### Enable a local map

1. As an operator, run `/waybound web reload`. If absent, this creates a disabled `waybound/web-map.json` inside the world directory.
2. Set `enabled` to `true`, then run the command again.
3. While connected, run `/waybound web login`. Open its displayed address on the server computer and enter the one-use code within two minutes.

```text
{
  "enabled": false,
  "port": 8767,
  "public_origin": "",
  "session_seconds": 1800
}
```

### Sessions and privacy

**Keep Minecraft connected**. Each player can hold **two browser sessions**, with a fixed configurable lifetime of 60–3,600 seconds. Log out ends that browser session; `/waybound web revoke` revokes your codes and all sessions. Disconnect, pack replacement, affected membership changes, service reload and server stop invalidate authorization. Old game projections become unavailable after 30 seconds.

The page receives filtered quest data, not raw definitions, reward commands, dialogue actions, player UUIDs, party rosters or hidden links. It has no player-ID selector for reading another player’s state.

### Remote browsers

The backend binds only to `127.0.0.1`. Remote access needs an **administrator-managed HTTPS reverse proxy** and an exact `public_origin`. Preserve Host and Origin, serve from the origin root, and configure connection/header limits. The mod does not install a proxy, certificate or firewall rule. Do not expose an unrelated plaintext service as a shortcut.

[Open your server’s quest map](Maps-Recipes-and-Create#open-the-browser-quest-map) · [Command reference](Server-Administration#server-commands-and-permissions)

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
