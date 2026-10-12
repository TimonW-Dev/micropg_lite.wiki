# micropg_lite changelog

Releases are listed from newest to oldest. Dates use the format `DD.MM.YYYY`.

## micropg_lite v4.0.0 — 12.10.2026

- Fixed UTF-8 error.
- Reduced memory consumption by up to 20% through code and startup optimizations.
- Added GitHub Actions workflows to build the `.mpy` file and publish releases to PyPI.
- Updated the documentation and added a [library comparison](https://github.com/TimonW-Dev/micropg_lite/wiki/Library-Comparison).

## micropg_lite V3.1.0 — 25.01.2025

V3.1 uses less RAM than V2.1.1 while keeping all features.

## micropg_lite V3.0.0 — 04.01.2025

Micropg_lite V3 was optimized from scratch and restores almost all of micropg's
functionality, with only a slightly higher RAM consumption.

**Added support for:**

- Escaped parameters.
- `CREATE DATABASE` and `DROP DATABASE`.
- Rollback.
- SSL.
- And other features that were not supported in micropg_lite V2.

**Remaining restrictions:**

- Reduced error handling.
- No MD5 authentication support.
- No native support for `executemany`.

**Additional changes:**

- Restructured the [wiki](https://github.com/TimonW-Dev/micropg_lite/wiki).
- Improved the [example files](https://github.com/TimonW-Dev/micropg_lite/tree/main/examples).
- Added a [test script](https://github.com/TimonW-Dev/micropg_lite/tree/main/development_testfiles).

- Replaced the old memory test with a new one that reports the exact number of bytes.

## micropg_lite V2.1.1 — 11.03.2024

- Incorporated minor changes from nakagami.

## micropg_lite V2.1.0 — 29.09.2023

- Updated the README.
- Prepared the project for publication on [PyPI](https://pypi.org/).

## micropg_lite V2.0.0 — 29.09.2023

V2.0.0 uses significantly less RAM, leaving users more room for their own code.

**Changes:**

- Removed many unused variables.
- Removed detailed error messages to improve efficiency.
- Updated the `LICENSE` file with the project's MIT license.
- Updated the README.
- Removed the no-longer-needed `getServerData.py` script:
  - Removed the unused `self.tz_name` variable.
  - Removed the unused `self.server_version` variable.
  - Added random generation for `client_nonce`.
- Added `memory-test.py` to the `examples/` directory.
- Added `docker-containers-setup.sh` to the `examples/` directory.
- Applied code formatting.
- Prepared micropg_lite for publication as a PyPI package.

Thanks to [Betafloof](https://github.com/BetaFloof) for the support and [pull request #1](https://github.com/TimonW-Dev/micropg_lite/pull/1).

## micropg_lite V1.1.0 — 29.09.2023

- Added `CHANGELOG.md`.
- Removed the `VERSION` file.

## micropg_lite V1.0.0 — 06.06.2023

The first stable version of micropg_lite that ran on an ESP8266. It had many limitations.