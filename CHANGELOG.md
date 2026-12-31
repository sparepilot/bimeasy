# Changes

## 1.0.6 (January 2027)

**Added**

- PDF, PNG and JPG drawings can be dragged from Explorer straight onto the 2D floor plan. The drawing becomes the underlay of the storey you are looking at.
- Clash check warns when a pipe or duct model has no connections between its parts, and says what to switch on when exporting it. Without connections, joined parts are recognised only by shape, so some of them can be listed as clashes.

**Fixed**

- Parts connected through the same fitting, such as two pipes in one tee or a pipe and a reducer at a bend, are no longer listed as clashes when they touch inside that fitting. The same goes for their insulation. Clashes away from the fitting are still listed.
- Stopping a clash check halfway no longer marks clashes it did not get to as Resolved.

## 1.0.5 (December 2026)

**Faster**

- Clash check is several times faster on large models: long checks now use several processor cores. The clashes found are the same.

**Fixed**

- Opening a saved project now brings back everything saved in it: painted colours, transparency, hidden components, sections and the camera. Earlier versions, including 1.0.4, loaded the models but did not restore these, although they were in the file.
- If a project cannot be restored completely, BIMEasy says so, and Save asks for a new file name instead of writing over the project.
- The installer closes the AI bridge helper (BIMEasyMCP.exe) by itself. Before, an update could stop with an error while a connected AI app kept it running.

Did you open a project in an earlier version and find the colours or sections missing? Do not save it there. Open it in 1.0.5: if the file has not been saved over, they are still in it.

## 1.0.4 (December 2026)

**Added**

- Clash check leaves out provisions for voids ("utsparinger"): a pipe going through the opening made for it is no longer listed. The checkbox "without utsparinger" in the clash panel is on by default; switch it off to check them too.
- New themes: Graphite, and System, which follows the light or dark setting in Windows. Dark stays the default.

**Fixed**

- Pipes and ducts joined to their own bends, tees, sleeves and other fittings are recognised as joints and left out of the clash list, and so is insulation on its own pipe or duct. The line above the list shows how many such pairs were left out. Joints between rectangular ducts can still appear.
- The window could stop responding while the clash list was being refreshed after a check.

## 1.0.3 (December 2026)

**Fixed**

- The window could freeze for good while a section was being recalculated and a dimension label was on screen, for example when zooming right after moving the section.

## 1.0.2 (December 2026)

**Added**

- "Add models…" in the right-click menu on empty space in the Model tree.
- If the window stops responding, BIMEasy records where it happened in a log file on your PC. The log is not sent anywhere.

**Faster**

- Comparing versions is faster: the old version is built in several processes, and a repeat comparison with the same file reuses it from memory. Example: a 90 MB architectural model now takes about 20 s instead of 35 s the first time, and about 2 s instead of 12 s when repeated.
- Background loading processes use less memory, and close when idle and together with the program.

**Fixed**

- Length of short duct pieces: pieces shorter than their own diameter were measured too long in the takeoff.
- Section fill of elements with very many holes no longer blocks the window.

## 1.0 (December 2026)

**Added**

- AI button in the window header: connect Claude Desktop (or another AI app with MCP) to BIMEasy. Modes: Off, Read only, Read and view control. The AI can answer questions about the open models (quantities by class, type, storey, system, material or any property; which elements miss a property; element details) and, with view control, select, isolate, colour and section elements. BIMEasy listens only on 127.0.0.1, IFC files are never changed, and view changes are normal Ctrl+Z steps. "Connect Claude or another AI app…" writes the BIMEasy entry into Claude Desktop's config; restart Claude afterwards.
- Measuring between parallel planes (floor to ceiling, wall to wall) goes perpendicular from the first point instead of along a slanted line. Snaps to corners, midpoints and edges still win; Shift places a free point.
- Section commands come first in the right-click menu in 3D.
- The Info panel tabs (Identification, Properties, Quantities…) wrap to a second row when the panel is narrow.
- Orange support icon in the header and menu.

**Fixed**

- Mouse-wheel zoom with a selected issue no longer jumps through the building.
- Section fills: no white patches or huge triangles in windows, showers and units; painted elements are filled in their colour; models where everything is semi-transparent can be cut; glass on the floor below no longer shows through the fill.
- Windows in multi-layer Archicad walls (IfcBuildingElementPart) cut through every layer.
- Pipes 1–2 cm from a beam no longer disappear into the concrete when seen from far away.
- Elements made transparent by hand can be selected by clicking when they are closest.
- Rooms (IfcSpace) placed directly in a storey get that storey in colours and filters.
- Installer: Norwegian typo on the "ready to install" page.

After updating, each model's geometry is rebuilt once the first time you open it.

## 0.16.8 (December 2026)

**Added**

- Solibri-style measuring: the point snaps to corners, edge midpoints, edges and faces, and for the second point also perpendicular to a face or edge. A rubber-band line shows the length; Shift places a free point.
- ΔX / ΔY / ΔZ legs on measurements, like Dalux (tick box in the Measurements panel).
- "Model updates available" button in the status bar: one click reloads every changed model and keeps hidden elements, colours and sections.
- Opacity slider in every colour palette.
- A look closer to Solibri: smooth shading on round surfaces, thin outlines along sharp edges (Settings → Outlines) and softer light.
- Help → Performance test: graphics card, triangles, load times and frame rate per model.

**Faster**

- Large models open much faster. Several files and big IFC files are read on several CPU cores, models open straight from the cache while the IFC is read in the background, and walls and slabs with openings, pipes and rebar are built without the slow general geometry kernel. Example: a 110 MB architectural model now builds in 19 s instead of 31 s, a rebar model in 20 s instead of 53 s.
- Smoother navigation on weaker graphics cards: distant heavy elements are simplified while the view moves, only when the card cannot keep up.
- Less memory, and hiding elements is quicker.

After updating, each model's geometry is rebuilt once the first time you open it.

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
