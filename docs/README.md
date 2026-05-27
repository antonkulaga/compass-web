# Documentation

Guides and reference material for **enhancement-geometry** (the `enhancement_geometry` Python package and `materialize` CLI).

## Guides

| Document | Description |
|----------|-------------|
| [API.md](API.md) | Full API reference: modules, dataclasses, functions, CLI options, config JSON format, constants |
| [PERFORMANCE.md](PERFORMANCE.md) | Pipeline performance work: profiling, Shapely STRtree crossing detection, and other optimisations |

## Getting started elsewhere

| Resource | Description |
|----------|-------------|
| [../README.md](../README.md) | Project overview, quick start, CLI examples, parameters, and project layout |
| [../lofted_surface_voronoi_generation.ipynb](../lofted_surface_voronoi_generation.ipynb) | Interactive pipeline: sliders, step-by-step PyVista views, debugging |
| [../voronoi_jewelry.ipynb](../voronoi_jewelry.ipynb) | Separate demo: spherical Voronoi filigree pendant |
| [../AGENTS.md](../AGENTS.md) | Cursor agent preferences and workspace facts (contributor/automation context) |

## Data and outputs

| Path | Role |
|------|------|
| `data/lofted_surface_inputs.json` | Default circle radii and Z spacing |
| `data/voronoi_points_inputs.json` | Default seed count and random seed |
| `configs/` | Saved pipeline runs (timestamped JSON) |
| `exports/` | Generated STL files (gitignored) |

## Source code map

```
src/enhancement_geometry/
├── lofted_surface_voronoi.py   # Loft, Voronoi, intersection, alignment, extrusion
├── config.py                   # PipelineConfig and JSON I/O
├── smoothing.py                # Pre-loft radii/spacing correction
├── pipeline.py                 # End-to-end orchestration and STL export
├── visualization.py            # PyVista scenes and screenshots
└── cli.py                      # Typer CLI (`materialize`)
```
