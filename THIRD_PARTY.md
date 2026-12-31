# Third-party components

No third-party source code or assets are vendored in this repository.

## Python dependencies

Declared in `pyproject.toml` and pinned in `uv.lock`, installed from PyPI at
setup time:

| Package | Licence |
|---|---|
| `mcp` | MIT |
| `cadquery` | Apache-2.0 |
| `trimesh` | MIT |
| `manifold3d` | Apache-2.0 |
| `numpy` | BSD-3-Clause and other permissive licences |
| `pillow` | MIT-CMU |

CadQuery's OCCT bindings and other transitive packages carry their own
licences in `uv.lock` and in the installed package metadata.

## External programs

The server invokes these programs as separate processes when those backends
are selected. They are not bundled or linked into this project:

* Blender (GPL-3.0-or-later)
* OpenSCAD (GPL-2.0-or-later)

## Sample output

The files under `output/` are sample models generated with this tool for this
project; they contain no third-party models or CAD data.
