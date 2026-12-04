# BIMEasy

**Fast, offline IFC viewer and model checker for Windows.** Open several IFC models together, find clashes and too-small clearances, compare model versions, take off quantities, work on a 2D floor plan with a PDF drawing underneath, and send issues as BCF.

Made by a building services (HVAC/plumbing) engineer for everyday coordination work. No account, no cloud and no upload: your models stay on your computer.

**[⬇ Download the latest version](https://github.com/sparepilot/bimeasy/releases/latest)** (Windows 10/11, 64-bit)

![BIMEasy with a building model](screenshots/overview.jpg)

## What it does

- **Combine models.** Open architecture, structure, MEP and other IFC files (IFC2X3, IFC4, IFC4X3) in one view. A geometry cache means large models reopen in seconds.
- **Clash detection.** Set A against set B, by model, class, type or a picked component. Exact intersections, plus a **free distance check**, for example "sprinklers closer than 600 mm to beams". Each clash has a status (New / Active / Resolved / Approved / Ignored), which carries over when you re-run the check.
- **Show a clash right away.** Click a row and the camera flies to the pair. The clash point is marked through the model, and the distance is dimensioned.
- **2D floor plan next to 3D.** Pick a storey and cut height. You can place a **PDF drawing on the storey** and align it automatically (scale from the "1:100" on the sheet, rotation and position from the walls), adjust its transparency, and show it in 3D.
- **Sections like Dalux.** Drag the scissors handle to move a cut. Cut faces are filled.
- **Compare versions.** Added, removed, geometry changed and properties changed, with filters and a before/after table.
- **Quantity takeoff.** Count, length, area and volume, grouped by class, type, storey, system or any property, with Excel export.
- **BCF issues.** Each issue keeps the camera, selection, hidden elements, sections and markup. BCF 2.1 files open in Solibri, BIMcollab, Revit and others.
- **Coordinates.** Check each model's placement (IfcSite, IfcMapConversion, true north), and move or georeference a model.
- **Solibri-style controls.** Familiar mouse navigation and number-key shortcuts, a Revit-style view cube with compass, and a walk mode.
- **English, Norwegian and Russian** interface.

![Free distance check: light fixtures against columns and beams](screenshots/clearance.jpg)

![2D floor plan next to the 3D section](screenshots/floor-plan.jpg)

## Install

1. Download `BIMEasy_Setup_<version>.exe` from [Releases](https://github.com/sparepilot/bimeasy/releases/latest).
2. Run it. No administrator rights are needed.
3. Windows SmartScreen may say *"Windows protected your PC"*, because the installer is new and not yet widely downloaded. Click **More info → Run anyway**.

The installer can also add **Open with BIMEasy** for `.ifc` files. It does not replace your default IFC program.

## Price

BIMEasy is **free to download and use right now**, privately and at work. Later versions, or some of their features, may become paid. A version you have already installed stays free to use under the terms it came with. See [LICENSE.txt](LICENSE.txt).

## Support the project

If BIMEasy saves you time, you can help fund the next versions. Use the flame button in the program or the links below. Any amount helps.

- **Card · Apple Pay · Google Pay:** [buy.stripe.com/eVq3cv5sldar5Cngop4Rq00](https://buy.stripe.com/eVq3cv5sldar5Cngop4Rq00). Your statement shows *DRAFTEASY*: same author as the [DraftEasy](https://drafteasy.no) DWG editor.
- **Revolut:** [revolut.me/ilya8akc](https://revolut.me/ilya8akc)

Support payments are voluntary. The program is the same whether you pay or not.

## Feedback and bugs

Open an [issue](https://github.com/sparepilot/bimeasy/issues). Please include the BIMEasy version (shown in the title bar) and, if you can, a screenshot. Model files are welcome when they are not confidential.

If the program will not start or behaves strangely after an update, run `BIMEasy.exe --selftest` from the program folder. It writes a short report you can attach to the issue.

## Source code

The source code is not published. This repository has the installers ([Releases](https://github.com/sparepilot/bimeasy/releases)), the licence and the change log. BIMEasy uses open-source components such as Qt/PySide6, VTK, PyVista, IfcOpenShell, NumPy and PROJ under their own licences. They are listed with full texts in `third_party_licenses.txt` in the program folder.

---

© 2026 Ilya Ershov · Nykirke, Norway
