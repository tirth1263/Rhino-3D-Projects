# Rhino 3D Projects

Rhino 3D and Grasshopper drawing-tool projects for robot-assisted plotting workflows.

## Requirements

- Rhino 8
- Grasshopper
- PRC.GH / Robots in Architecture plugin for the copied KUKA robot workflow
- Pufferfish plugin may be referenced by the original Grasshopper workflow

## Project Structure

All design projects are inside `Drawing-Tool-Projects/`. Each project folder includes:

- A Rhino `.3dm` model
- A Grasshopper `.gh` definition
- A preview image
- A validation report
- A local `KRL Output/` folder for PRC robot-program exports

## Projects

| Folder | Description |
| --- | --- |
| `002-Four-Robot-Drawing-Tools` | Previous combined project with four drawing-tool concepts in one Rhino/GH workflow. |
| `003-Petal-Cam-Plotter` | Standalone eccentric cam plotter with a rose-curve path. |
| `004-Ellipse-Sweep-Frame` | Standalone cross-slide frame with nested ellipse sweep paths. |
| `005-Moire-Shuttle-Rake` | Standalone travelling multi-pen shuttle for moire wave drawings. |
| `006-Cycloid-Trolley` | Standalone rolling-wheel trolley with a trochoid path. |
| `007-Star-Lobe-Linkage` | Standalone six-bar radial linkage with a star-lobe drawing path. |

The new standalone designs were generated as separate Rhino and Grasshopper files so each one can be opened, edited, and run independently.
