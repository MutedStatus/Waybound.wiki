## Themes, icons and custom appearance

Choose a **layout** to change where quests appear. Choose a **theme** to change their colours and frames. To show the world behind the tree, go straight to [Canvas background](Themes-and-Portable-Packs#quest-frames-and-the-canvas).

### Choose a theme

**Minecraft** is the initial theme for new players. The original charcoal palette with white accents, green progress and gold rewards is named **Waybound**, with resource identity `waybound:gold`. Existing saved theme selections are preserved. Default is the name of the tree layout. Built-in in-game themes use Minecraft’s default font.

Open Settings from the journal, Fabric’s **Mod Menu**, or the **Forge or NeoForge mod list**, including Better Mods Button. Appearance previews also work from the main menu.

**Settings → Appearance** separates theme, layout, menu/HUD sizes, icon size, navigation and scenery. The quest tree starts semi-transparent. MMORPG starts with its chapter banner on, and Simple with its banner off. Saved preferences are local to the device and do not change server quest data.

Under **Settings → Appearance → Row backgrounds**, **Off** (the default) shows the journal panel behind objectives, rewards and chapter captions. Choose **Theme** for the journal palette, **Dark** to shade the row, **White** to lighten it, or **On hover** to highlight only the row under the pointer. The setting carries across all three layouts.

### Quest frames and the canvas

In the **Minecraft** theme, hearts, gears and other built-in shapes keep their outlines and use your pack’s button texture for the face and edges.

Open **Settings → Appearance → Quest tree options → Canvas background**. The tree starts **semi-transparent in every theme**. This preference also applies when arranging a chapter in the editor.

- **Semi-transparent** shows the live world through a 50% tint in the active theme’s color.
- **Solid color** fills the canvas. With a Minecraft GUI pack, the fill takes its color from the inventory slots.
- **Scenery** uses the chapter’s static texture, an assigned animated background, or the resource pack’s panorama. A previously enabled scenery setting carries forward on upgrade.

**Chapter images** separately controls placed images, annotations and models in the journal. Changing the background leaves the chapter’s artwork and quest definitions in the book.

You can change the quest frames and the canvas border independently in **Settings → Appearance**.

- **Quest frames** chooses the style around quest icons. **Follow theme** uses your journal theme. **Minecraft** uses the active pack’s buttons even with another journal theme selected. **Waybound** gives built-in shapes flat frames. Quests with their own artwork still use it when the texture is available.
- **Bevel edges** controls the border around the canvas in the Minecraft theme. Turn it on to match the border around your character portrait, or off for a simple outline. BMC4’s GUI pack gives the canvas its gold corners. Switching packs changes the trim. High contrast and custom border colours take priority.

Pack authors can provide a replacement frame at `assets/waybound/textures/gui/sprites/quest_frames/<shape>_<state>.png`. Use `obtained` for a completed quest and `unobtained` for an unfinished one.

### Custom colours and decoration

Edit any preset’s ten colours with live swatches. **Apply** saves the draft, **Cancel** discards it and Reset restores that preset’s current palette in the editor. Bevel preferences are stored per theme. Custom is an independent neutral preset with more control over frames, borders, motifs, background patterns and progress bars.

Minecraft and Bedrock use their own widget families. Native Minecraft textures keep their own visual colours where applicable. High contrast suppresses decorative trim while retaining the controls.

### Resource-pack themes

Add `assets/<namespace>/waybound/themes/<name>.json` to a resource pack. Schema 1 supports named palette colours, Minecraft font IDs and approved widget/decoration choices. Enable the pack and reload resources. The highest-priority resource pack wins for the same resource ID; invalid definitions are ignored with the bundled fallback retained.

### Quest presentation

**Icon and shape** settings choose a display resource, frame size and icon scale. Living and non-living entities use detached previews and bounded cosmetic controls. Default canvas frames and list-row frames have separate sizing. Hidden dependency-line settings retain all quest requirements.

The Default canvas supports chapter images, hover text, clickable annotations and item models. FTB visual presets retain supported node shapes and sizes, including the double-size goal hexagon. With Create installed, a placed item model can open a Ponder lesson or show a multi-block machine layout. [Create models and lessons](Create-Machines-and-Ponder#create-machines-and-ponder-lessons).

Use valid loaded resources and verify the result at different interface scales. [Share artwork safely](Themes-and-Portable-Packs#portable-packs-and-artwork).

## Portable packs and artwork

Share quest definitions and permitted local artwork through Waybound ZIP exports.

### Export a shareable pack

As an operator, open **Settings → Enable quest editing**, then **Pack creator → Export quests and artwork** and choose ZIP export. Supply a local resource-pack folder containing the artwork you intend to distribute. The ZIP contains definitions, an asset manifest and a resource-pack folder with referenced eligible local PNGs. Review the missing/external resource list before sharing.

The exporter does not extract assets from installed mod JARs, fetch images from websites or decide whether you hold redistribution rights. Supply artwork you own or may redistribute, keeping its notices. Resources still supplied by a separate mod remain external references.

### Import a Waybound ZIP

1. As an operator, enable quest editing in Settings, then open **Pack creator → Import quests → Portable ZIP on this device**.
2. Drop the ZIP on the window or enter its path, then choose **Read ZIP**.
3. Review the contents and choose **Use this pack as draft**. On a small window, use the next-page arrow if necessary.
4. Enable the newly installed `waybound-artwork-…` pack in Minecraft’s Resource Packs menu.
5. **Save draft**, **Validate**, then review **Publish** on the server. Choose **This world only** for the current save, or **This world and new worlds** to also write `config/waybound/quests/pack.json`.

When distributing a modpack, include the published `config/waybound/quests/pack.json` and the artwork resource pack. This gives new worlds the quest book automatically with fresh progress. A portable ZIP is useful when another creator will import the book in-game.

**Every client needs the artwork resource pack**. A server can distribute it through its usual resource-pack setup. Imported artwork uses a new filename instead of overwriting another pack. Definitions replace the reviewed draft; **player progress is not imported**.

### Capacity and failures

Artwork export allows up to 1,024 files, 8 MiB per PNG and 32 MiB total artwork. Images are bounded to 8,192 pixels per side and 16 megapixels. A portable ZIP can be up to **50 MiB** on disk and **49 MiB** unpacked. Its quest definition, `pack.json`, can be up to **16 MiB**. The artwork limits still apply within that total. Path traversal and symbolic links are rejected.

A failed Read ZIP clears the stale preview/action. Correct the path and read again in the same window; the existing draft stays intact until an accepted import.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)
