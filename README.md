<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-f1</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-f1/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-f1/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-f1/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-f1?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/f1/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-f1</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Formula 1 championships, results, calendars, lap times and session timing as ordinary
DuckDB tables. The worker fetches data on demand from two community-run, keyless APIs:
[Jolpica-F1](https://github.com/jolpica/jolpica-f1), the Ergast-compatible archive from
1950 to the present, and [OpenF1](https://openf1.org) for 2023+ session-level timing. It
requires no credentials and does not rehost or persist either dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/f1/">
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

ATTACH 'f1' AS f1 (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-f1@v0.3.1 vgi-f1'
);

-- The current drivers' championship has driver rows with stable
-- identifiers.
SELECT count(*) > 0 AND count(driver_id) = count(*) AS populated
FROM f1.main.current_driver_standings;

-- A higher championship position never has more points than a lower one.
SELECT bool_and(points <= prev_points) AS ordered
FROM (
  SELECT points,
  lag(points) OVER (
    ORDER BY position
  ) AS prev_points FROM f1.main.current_driver_standings WHERE position IS NOT NULL
)
WHERE prev_points IS NOT NULL;

-- Max Verstappen won 19 Grands Prix in 2023.
SELECT count(*) AS wins
FROM f1.main.race_results(2023)
WHERE position = 1 AND driver_id = 'max_verstappen';
```

## Documentation

- **[Orchard: vgi-f1](https://query.farm/products/orchard/connectors/f1/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/f1/#catalog): the full list of functions and tables with their arguments and columns.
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

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
