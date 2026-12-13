## Show a destination on a map

**Following a quest?** Open a supported JourneyMap or Xaero fullscreen map and select its quest marker. JourneyMap uses a large gold **!** and groups nearby markers as you zoom out. When several quests share a marker, pick one from the list of quest icons, coordinates and progress. Xaero draws the destinations with its own markers.

**Adding a destination?** Edit the quest and open **Details → Quest map marker**.

| Marker setting | When to use it |
| --- | --- |
| **From objectives** | Point to a location objective or a matching entity that is currently loaded. |
| **Fixed destination** | Give players the dimension and coordinates of a particular village, arena or other place. |
| **No marker** | Keep this quest off the terrain map. |

Markers appear for visible, unlocked, unfinished quests. If one is missing, check the quest’s state, its marker setting and your map integration. [Map compatibility and marker rules](Waypoints-and-the-Browser-Map#optional-terrain-map-integrations)

## Look up recipes

Click the **item icon** beside an objective to see recipes that make it. With a compatible **EMI**, **JEI** or **Roughly Enough Items (REI)** installation, hover over an objective item, reward item or item in the interactive tracker. Press **R** for recipes or **U** for uses. For JEI, enable **Settings → Look → JEI integration** first.

**Looking for a quest that uses an item?** Check its tooltip for **Used in quests**. Hold **Shift** and press your journal key over the item. If several revealed quests mention it, choose one from the list. This shortcut works separately from the recipe viewer.

## Teach a Create machine

Create integration is available on **1.20.1 Forge**, **1.20.1 Fabric** with Create Fabric, and **1.21.1 NeoForge**. Install the matching Create release and its dependencies on the client and server.

1. **Show the lesson.** Edit a quest and open **Display → Ponder scene**. Pick an item with a registered lesson. Players can open the native Ponder viewer directly from the journal.
2. **Show the layout.** Right-click the quest canvas and choose **Add item model**. To show several blocks as one decoration, use **Machine layout → Copy from an objective**. Move and resize it on the canvas. Copy it again if you later change the machine design.
3. **Ask players to build it.** For a press over a basin, choose `create:mechanical_press` as the anchor and add `0,-2,0=create:basin` as a relative part. A **build a machine** objective checks the arrangement when the player places the anchor or final required part after unlock. All four horizontal orientations work.
4. **Check operation.** Add **inspect a machine** with a positive minimum RPM to require rotation. For a moving assembly, **inspect a contraption** can check its size or require riding. Addon blocks can participate in layouts, and addons with registered Ponder lessons can supply their own subjects.

## Open the browser quest map

Server owners can enable Waybound's optional read-only map. While connected to an enabled server, use `/waybound web login`. Open the address supplied by the server and **paste the one-use code into the login form**. The map displays the quest progress you are authorized to see. Claim rewards and submit objectives in Minecraft. Remote access requires an HTTPS endpoint configured by the server owner.

[Set up the browser map](Waypoints-and-the-Browser-Map#enable-a-local-map) · [More Create examples](Create-Machines-and-Ponder) · [Wiki home](Home)
