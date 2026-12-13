## Themes, icons and custom appearance

Choose a **layout** to change where quests appear. Choose a **theme** to change their colours and frames. To show the world behind the tree, go straight to [Canvas background](Themes-and-Portable-Packs#quest-frames-and-the-canvas).

### Choose a theme

**Minecraft** is the initial theme for new players. The original charcoal palette with white accents, green progress and gold rewards is named **Waybound**, with resource identity `waybound:gold`. Existing saved theme selections are preserved. Default is the name of the tree layout. Built-in in-game themes use Minecraft’s default font.

Open Settings in the journal, through **Mod Menu** on Fabric or from the Forge or NeoForge mod list. Use **Look** to compare layout previews. Some controls only work when the journal is open in a world.

In **Settings → Look**, choose the theme, layout, chapter size, quest icon size, background and inventory book button. Use **Tracker and messages** for tracker size and position. Changes are saved on this device. Switching layouts keeps your progress.

Use **Settings → Look → Chapter size** to adjust the sidebar and the chapter picker across all three layouts. **Default** wraps long names. **Compact** keeps a single line per chapter. **Expanded** gives each chapter more space and a larger icon. The size of quest icons on the tree stays the same.

Under **Settings → Look → Row backgrounds**, **Off** (the default) shows the journal panel behind objectives, rewards and chapter captions. Choose **Theme** for the journal palette, **Dark** to shade the row, **White** to lighten it, or **On hover** to highlight only the row under the pointer. The setting carries across all three layouts.

### Quest frames and the canvas

In the **Minecraft** theme, hearts, gears and other built-in shapes keep their outlines and use your pack’s button texture for the face and edges.

Open **Settings → Look → Canvas background**. The same choice applies while arranging a chapter in the editor.

- **Blurred world** is the default. It softens the world behind the tree and applies a 68% tint in the theme colour.
- **Dim world** keeps the scene sharp with a 75% tint. A saved **Semi-transparent** choice from 1.1 becomes **Dim world**. Saved **Solid color** and **Scenery** choices carry over.
- **Solid color** fills the canvas. With a Minecraft GUI pack, the fill takes its color from the inventory slots.
- **Scenery** uses the chapter’s static texture, an assigned animated background, or the resource pack’s panorama. A previously enabled scenery setting carries forward on upgrade.

**Chapter images** controls placed images, annotations and models separately. A chapter can use plain, curved or flowing connections, or follow the player’s choice. Under **Accessibility**, **Reduce motion** stops moving lines and animated backgrounds.

Change the frames and border separately in **Settings → Look**.

- **Quest frames** chooses the style around quest icons. **Follow theme** uses your journal theme. **Minecraft** uses the active pack’s buttons even with another journal theme selected. **Waybound** gives built-in shapes flat frames. Quests with their own artwork still use it when the texture is available.
- **Bevel edges** matches the trim around the inventory portrait. Turn it off for a simple outline. High contrast and custom border colours take priority.

Pack authors can provide a replacement frame at `assets/waybound/textures/gui/sprites/quest_frames/<shape>_<state>.png`. Use `obtained` for a completed quest and `unobtained` for an unfinished one.

### Custom colours and decoration

Edit any preset’s ten colours with live swatches. **Apply** saves the draft, **Cancel** discards it and Reset restores that preset’s current palette in the editor. Bevel preferences are stored per theme. Custom is an independent neutral preset with more control over frames, borders, motifs, background patterns and progress bars.

Minecraft and Bedrock use their own widget families. Native Minecraft textures keep their own visual colours where applicable. High contrast suppresses decorative trim while retaining the controls.

### Set defaults for a modpack

**Defaults for players** suggests a layout, theme, canvas background and tracker position. Personal preferences take priority. To lock a specific choice, use `config/waybound/client-defaults.json` on each client or `assets/waybound/waybound/client_defaults.json` in a resource pack. The config file takes priority. Keep it under 8 KiB.

This example suggests the Minecraft theme with chapter details and keeps the inventory button visible.

```json
{
  "theme": "waybound:minecraft",
  "journal_layout": "mmo",
  "canvas_background": "blurred",
  "inventory_button": true,
  "locked": ["inventory_button"]
}
```

Leave out `locked` to let players change everything. Removing a lock restores their saved preference. Layout values are `default`, `mmo` and `simple`. Background values are `blurred`, `translucent` (Dim world), `solid` and `scenery`.

### Resource-pack themes

Add `assets/<namespace>/waybound/themes/<name>.json` to a resource pack. Schema 1 supports named palette colours, Minecraft font IDs and approved widget/decoration choices. Enable the pack and reload resources. The highest-priority resource pack wins for the same resource ID; invalid definitions are ignored with the bundled fallback retained.

### Quest presentation

**Icon and shape** settings choose a display resource, frame size and icon scale. Living and non-living entities use detached previews and bounded cosmetic controls. Default canvas frames and list-row frames have separate sizing. Hidden dependency-line settings retain all quest requirements.

The Default canvas supports chapter images, hover text, clickable annotations and item models. FTB visual presets retain supported node shapes and sizes, including the double-size goal hexagon. With Create installed, a placed item model can open a Ponder lesson or show a multi-block machine layout. [Create models and lessons](Create-Machines-and-Ponder#create-machines-and-ponder-lessons).

Use valid loaded resources and verify the result at different interface scales. [Share artwork safely](Themes-and-Portable-Packs#portable-packs-and-artwork).

## Portable packs and artwork

Share quest definitions and permitted local artwork through Waybound ZIP exports.

### Export a shareable pack

With editing access, choose **Settings → Pack creator → Enable quest editing**, then **Pack creator → Export quests and artwork**. Select ZIP export and supply a local resource-pack folder. Check the list of missing or external artwork. The ZIP can include the definitions, language resources, asset manifest and eligible local PNGs.

The exporter does not extract assets from installed mod JARs, fetch images from websites or decide whether you hold redistribution rights. Supply artwork you own or may redistribute, keeping its notices. Resources still supplied by a separate mod remain external references.

### Import a Waybound ZIP

1. Enable editing with import access. Open **Pack creator → Import quests** and choose **Waybound ZIP** from the source list.
2. Drop the ZIP on the window or enter its path, then choose **Read ZIP**.
3. Review the contents and choose **Use this pack as draft**. On a small window, use the next-page arrow if necessary.
4. Enable the newly installed `waybound-artwork-…` pack in Minecraft’s Resource Packs menu.
5. Save the draft and choose **Check for problems**. With publishing access, choose **Publish → This world only** for the current save or **This world and new worlds** to also write `config/waybound/quests/pack.json`.

When distributing a modpack, include the published `config/waybound/quests/pack.json` and the artwork resource pack. This gives new worlds the quest book automatically with fresh progress. A portable ZIP is useful when another creator will import the book in-game.

**Every client needs the artwork resource pack**. A server can distribute it through its usual resource-pack setup. Imported artwork uses a new filename instead of overwriting another pack. Definitions replace the reviewed draft; **player progress is not imported**.

### Capacity and failures

Artwork export allows up to 1,024 files, 8 MiB per PNG and 32 MiB of artwork in total. Images are limited to 8,192 pixels per side and 16 megapixels. The portable importer accepts up to **122 MiB on disk** and **121 MiB unpacked**. The book’s `pack.json` still needs to fit within **32 MiB**. Check the import preview for entry and resource limits.

A failed Read ZIP clears the stale preview/action. Correct the path and read again in the same window; the existing draft stays intact until an accepted import.

[Wiki home](Home) · [Report an issue](https://github.com/MutedStatus/Waybound/issues/new/choose)