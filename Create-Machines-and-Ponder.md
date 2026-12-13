## Create machines and Ponder lessons

A player can open a **Ponder** lesson from a quest, build the machine and then demonstrate that it runs. For a mechanical press over a basin, use the [worked example](Create-Machines-and-Ponder#example-press-and-basin).

### Install a supported combination

The Waybound mod supports Create integration on **Forge 1.20.1, Fabric 1.20.1 and NeoForge 1.21.1**. Install Create or Create Fabric and its matching dependencies on both client and server. Addon content must also be installed where it is used. Waybound can run with Create absent.

### Attach a Ponder lesson

Edit a quest and choose **Display → Ponder scene**. Select an item from the installed lesson registry. Players can open its native interactive lesson from the quest. Eligible quest icons, objectives and rewards can also offer their registered lessons.

Use Ponder’s **Back** control to return to the quest. On older Create Fabric, close the lesson to return. An addon item appears in the lesson picker when that addon registers a storyboard for it.

### Place an item or machine preview

1. In the Default tree editor, right-click the canvas and choose **Add item model**.
2. Choose an item or block and drag it into position. Set its display dimensions. To keep working without publishing, turn on **Draft mode** in Pack creator. In live editing with publish access, **Done** publishes safe changes to this world.
3. Use **Preview Ponder scene** for an item with a lesson. Players can open the lesson from the placed model too.

To show an assembly, create a machine objective first. In the decoration, choose **Machine layout → Copy from an objective**. The anchor and parts move and resize together. This saves an independent snapshot, so copy it again after changing the objective’s design. Decoration visibility settings let you reveal it later.

### Choose a machine objective

| Objective | What earns credit |
| --- | --- |
| Create: build a machine | A player places the anchor or final required part after the objective unlocks, completing the authored layout. |
| Create: inspect a machine | The player looks at the anchor with every required part in place. A positive Minimum RPM requires actual rotation in either direction. Zero permits a stopped assembly. |
| Create: inspect a contraption | The player looks at or rides an assembled contraption with the required number of blocks. Enable Require riding when boarding is the goal. |

All three use amount **1** and retain completion once earned. The server checks loaded world state. Build objectives require player placement. Contraption inspection needs a visible moving block or a qualifying ride.

### Example press and basin

Choose `create:mechanical_press` as the anchor. In **Parts relative to the anchor**, enter `0,-2,0=create:basin`. This leaves space for the press head. Use an inspection objective with a **16 RPM** minimum to require power. A build objective can unlock that inspection as the next step.

Each part uses `x,y,z=namespace:block`. Separate entries with semicolons. A layout supports up to 16 additional parts within 16 blocks per axis and accepts all four horizontal rotations. Addon blocks can be anchors or parts. A positive RPM needs an anchor exposing Create’s kinetic block entity API.

For a structure that only needs the right blocks in the right places, try [Build pattern](Objectives-and-Rewards#machines-and-energy). Turn on **Show ghost at anchor** to show missing blocks in the world. In Create, use **inspect a machine** to check that the press is running.

### Choose what you want to measure

Layouts check block identities and positions. Use a matching advancement or another objective when the goal requires specific settings, contents or production. An item hand-in checks the delivered output. Models and lessons come from the player’s installed mods and resource packs.

[Objective rules](Objectives-and-Rewards#objectives-and-resource-submissions) · [Canvas presentation](Themes-and-Portable-Packs#themes-icons-and-custom-appearance) · [Version and installation information](Getting-Started#install-waybound)

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
