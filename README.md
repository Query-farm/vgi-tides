<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-tides</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-tides/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-tides/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-tides/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-tides?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/tides/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-tides</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Read NOAA CO-OPS tides, water levels and tidal currents from SQL. No API key required.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/tides/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'tides' AS tides (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-tides'
);

-- Find tide prediction stations in New York
SELECT station_id, name, latitude, longitude
FROM tides.main.stations()
WHERE state = 'NY'
ORDER BY name;

-- Inspect tide predictions in UTC
SELECT time, height_m
FROM tides.main.tide_predictions('8518750', '2026-01-01', '2026-01-02')
ORDER BY time;

-- Compare each predicted high tide at The Battery on 1–3 January 2026 with
-- the highest observed water level within an hour of it; surge_m is
-- observed peak minus predicted height
SELECT p.time AS predicted_high, p.height_m AS predicted_m,
  max(o.height_m) AS observed_peak_m,
  round(max(o.height_m) - p.height_m, 3) AS surge_m
FROM tides.main.tide_predictions('8518750', '2026-01-01', '2026-01-03') AS p
JOIN tides.main.water_levels('8518750', '2026-01-01', '2026-01-03') AS o
  ON o.time BETWEEN p.time - INTERVAL 1 HOUR AND p.time + INTERVAL 1 HOUR
WHERE p.event_type = 'H'
GROUP BY p.time, p.height_m
ORDER BY p.time;
```

## Documentation

- **[Orchard: vgi-tides](https://query.farm/products/orchard/connectors/tides/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/tides/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
