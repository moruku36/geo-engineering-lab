# Geo Engineering Lab

**English** · [日本語](README.ja.md)

A hands-on geospatial engineering lab. Start with a small slice of Overture Maps, query it with DuckDB, and check whether a map-based answer can be traced back to the exact features and upstream sources it used.

## First experiment: traceable map answers

1. Pick a small public area, such as a few blocks around a railway station. Inspect buildings, places, and road segments in [Overture Maps Explorer](https://explore.overturemaps.org/).
2. Pin an Overture release. Apply a bounding box (west, south, east, north) to its GeoParquet data before selecting features. Keep the release, feature type, `id`, and `sources` with each result.
3. Look up a sample of feature IDs in the [GERS registry](https://docs.overturemaps.org/gers/registry/). A UUID by itself is not proof of a stable GERS ID. Record when you checked the registry, because it is updated in place.
4. Answer one bounded question, such as “Which named places does this release list in this area?” Cite the retrieved records. Report missing results as unknown rather than inferring features or geometry.

[Reproduce the first query →](experiments/01-overture-evidence.md)

## Roadmap

- **Overture Maps + DuckDB:** reproduce a small query and inspect its provenance.
- **GERS:** distinguish verified stable IDs from other feature IDs and compare across releases.
- **Grounded answers:** test evidence coverage and how the system behaves when evidence is missing.
- **NVIDIA GeoNeMo:** explore separately once its documented requirements are met. This repository does not implement or claim an Overture–GeoNeMo integration.

## Data and attribution

No downloaded map data or private notes are committed. Review [Overture's attribution and licensing rules](https://docs.overturemaps.org/attribution/) before sharing any extracted data, maps, or screenshots. This is a learning lab, not a routing or emergency decision system.
