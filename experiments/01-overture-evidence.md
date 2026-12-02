# Experiment 01: Overture evidence sample

[English overview](../README.md) · [日本語概要](../README.ja.md)

## Question

What named places does a pinned Overture Maps release list in a small public area, and can we trace each answer to a feature and source record?

## Run

Use the DuckDB CLI and its [Overture setup guide](https://docs.overturemaps.org/getting-data/duckdb/). The query downloads metadata and data from public cloud storage; it does not create cloud resources. The bbox below is the Boston example from the [Overture Python client docs](https://docs.overturemaps.org/getting-data/overturemaps-py/). It is a starting point, not a Japanese sample. For a different area, replace all four bounds and keep the area small.

```sql
INSTALL httpfs;
LOAD httpfs;
SET s3_region = 'us-west-2';

SELECT '2026-11-18.0' AS release_id,
       'place' AS feature_type,
       id,
       names.primary AS name,
       to_json(sources) AS sources_json
FROM read_parquet(
  's3://overturemaps-us-west-2/release/2026-11-18.0/theme=places/type=place/*',
  hive_partitioning = true
)
WHERE bbox.xmax >= -71.068 AND bbox.xmin <= -71.058
  AND bbox.ymax >=  42.353 AND bbox.ymin <=  42.363
  AND names.primary IS NOT NULL
ORDER BY id
LIMIT 20;
```

The filter tests bbox overlap; it is not a precise geometry intersection for lines or polygons. `LIMIT` caps the result count, not remote reads. This sample asks only what the pinned release lists, not whether it is complete or current.

## Acceptance checks

- Record the release, bbox, DuckDB version, query date, and returned row count. Record “no rows” explicitly if applicable.
- Inspect `sources_json` for each cited row. Flag missing provenance rather than inventing it.
- Verify at least one returned ID in the [GERS registry](https://docs.overturemaps.org/gers/registry/) and record the lookup date and outcome. Do not label unchecked IDs as verified.
- Write an answer whose claims are supported by the results, and keep downloads out of Git. Review [attribution](https://docs.overturemaps.org/attribution/) before sharing extracts.

**Status:** starter protocol. No live run or GeoNeMo integration is claimed here.
