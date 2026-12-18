# DUCE Chang'ombe Campus 3D Viewer & Geospatial Research

Public repository for the DUCE Chang'ombe schematic 3D campus viewer (`campus-3d/`) and its underlying geospatial research extraction (`research/duce-campus/`).

## Links

- **Live 3D Viewer:** [https://ramdansadal.github.io/silver-enigma/campus-3d/](https://ramdansadal.github.io/silver-enigma/campus-3d/)
- **AI-Readable File Index (`llms.txt`):** [https://ramdansadal.github.io/silver-enigma/llms.txt](https://ramdansadal.github.io/silver-enigma/llms.txt)
- **Single-File Source Code Bundle (`code-tree.txt`):** [https://ramdansadal.github.io/silver-enigma/code-tree.txt](https://ramdansadal.github.io/silver-enigma/code-tree.txt)
- **Raw Source Bundle:** [https://raw.githubusercontent.com/ramdansadal/silver-enigma/main/code-tree.txt](https://raw.githubusercontent.com/ramdansadal/silver-enigma/main/code-tree.txt)

## Structure

- `campus-3d/` — Standalone static Three.js schematic 3D viewer, unit tests (`tests/geometry.test.js`), Playwright browser tests (`tests/viewer.spec.js`), and deterministic metric model (`data/campus-model.json`).
- `research/duce-campus/` — OSM Overpass extracts, Google Open Buildings Temporal v1 point reads & manifest entry, Microsoft GlobalMLBuildingFootprints campus extract, validation reports, and Python build/verification scripts.

See [`campus-3d/README.md`](./campus-3d/README.md) and [`research/duce-campus/README.md`](./research/duce-campus/README.md) for methodology, height caveats, and reproduction steps.
