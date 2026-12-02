## Show a destination on a map

With a supported **JourneyMap** or **Xaero** installation, open a quest's **Details → Quest map marker**. Choose **From objectives** for a location objective or a matching loaded entity. Choose **Fixed destination** to point to a specific dimension and coordinates, such as a village or arena. Choose **No marker** to hide that quest's marker.

Only visible, unlocked, unfinished quests supply destinations. A fixed marker gives directions to the authored location. A marker for an entity depends on that entity being loaded. If nothing appears, check the quest's state and marker setting first.

On JourneyMap, look for the large gold **!**. Nearby quest markers group as you zoom out. Select an individual marker to open the quest, or select a shared marker to see each quest’s icon, coordinates and progress. Choose the quest you want to read. Xaero shows Waybound destinations through its own map markers on supported versions.

## Look up recipes

Click the **item icon** beside an item objective to see recipes that **produce that item**. The journal can open **EMI**, **JEI** or a supported version of **Roughly Enough Items (REI)**. For JEI, enable **Settings → Appearance → JEI integration** in Waybound first. If nothing opens, check the installed browser’s compatibility with your loader and whether it has a recipe for the item.

## Teach a Create machine

Create integration is available on **1.20.1 Forge**, **1.20.1 Fabric** with Create Fabric, and **1.21.1 NeoForge**. Install the matching Create release and its dependencies on the client and server.

1. **Show the lesson.** Edit a quest and open **Display → Ponder scene**. Pick an item with a registered lesson. Players can open the native Ponder viewer directly from the journal.
2. **Show the layout.** Right-click the quest canvas and choose **Add item model**. To show several blocks as one decoration, use **Machine layout → Copy from an objective**. Move and resize it on the canvas. Copy it again if you later change the machine design.
3. **Ask players to build it.** For a press over a basin, choose `create:mechanical_press` as the anchor and add `0,-2,0=create:basin` as a relative part. A **build a machine** objective checks the arrangement when the player places the anchor or final required part after unlock. All four horizontal orientations work.
4. **Check operation.** Add **inspect a machine** with a positive minimum RPM to require rotation. For a moving assembly, **inspect a contraption** can check its size or require riding. Addon blocks can participate in layouts, and addons with registered Ponder lessons can supply their own subjects.

## Open the browser quest map

Server owners can enable Waybound's optional read-only map. While connected to an enabled server, use `/waybound web login`. Open the address supplied by the server and **paste the one-use code into the login form**. The map displays the quest progress you are authorized to see. Claim rewards and submit objectives in Minecraft. Remote access requires an HTTPS endpoint configured by the server owner.

[Creating a Quest Book](Creating-a-Quest-Book) · [Wiki home](Home)