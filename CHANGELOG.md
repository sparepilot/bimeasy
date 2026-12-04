# Changes

## 0.15.1 (December 2026)

- Fixed: walls, slabs and doors no longer become transparent because one of their materials looks like glass. Examples: a vapour barrier (Dampsperre) layer with transparency, glass wool (glassull, Glava), Glasroc boards, glass fibre, or a door with a glass vision panel in its material list. Only real glass (windows, glass walls, glazed panels) is drawn 50 % transparent.
- New: Settings → "Glass 50 % transparent" turns glass transparency off.
- New: rooms (IfcSpace) can be selected. Use **Alt + click** in 3D for the room under the cursor, even with walls, pipes or furniture inside. A plain click on a room in the 2D plan also selects it. A plain click on a room in 3D selects it when nothing solid is behind.
- Fixed: glass (window panes, glazed panels) can be clicked; before, clicks went through it.
- New: **clash view**. Selecting a clash cuts the model with a horizontal section just above it (or a section box around it) and looks at it from above. Section type, height, box size, camera angle and the transparency of other components are set under the gear button in the clash panel or in Settings. Clear focus removes the section, and Ctrl+Z undoes it.

## 0.15 (December 2026): first public release

The first version published as an installer. It includes:

- Several IFC models in one view (IFC2X3, IFC4, IFC4X3), a geometry cache and parallel loading.
- Clash detection and a free distance (clearance) check, with statuses, BCF issues and CSV export, and a progress bar showing percent done and time left.
- Clicking a clash flies the camera to it, marks the point through the model and dimensions the distance.
- A 2D floor plan next to 3D, with a PDF/PNG underlay per storey. The underlay can be aligned automatically, set to any transparency, and shown in 3D.
- Dalux-style sections with a draggable scissors handle and filled cut faces.
- Version comparison with a text filter, an IFC class filter and sorting.
- Quantity takeoff with Excel export.
- BCF 2.1 issues with markup.
- Coordinates check, and moving or georeferencing a model.
- Solibri-style navigation and hotkeys, a Revit-style view cube with compass, and a walk mode.
- **Reset view** (Shift+Home), Hide model, and a configurable pan speed.
- English, Norwegian and Russian interface.
- A support window, plus `--selftest` for troubleshooting.

Earlier development versions were called IFC Samler. Their settings, geometry cache and `.isam` projects are picked up automatically.
