# MinIO Cookbook — source-build and S3-compatible object-storage patterns

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **MinIO cookbook** for S3-compatible object storage from a source build. Patterns are drawn from the ZQM fleet's MinIO installs on all three Windows nodes, built from source tag RELEASE.2025-10-15T17-29-55Z after every download path returned 410 — the source-build route is the pattern. It is intended for Platform engineers who need S3-compatible storage without a cloud account. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — four design-stage examples. CI validates shell syntax and lifecycle JSON, plus security/fixture contracts. No example has been runtime-validated against the fleet MinIO build.

**What this repository is:** MinIO patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Platform engineers who need S3-compatible storage without a cloud account.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- MinIO source build (tag RELEASE.2025-10-15T17-29-55Z) or a release binary
- Go 1.24.8 toolchain for the pinned source tag
- Bash on Linux/macOS or WSL2/Git Bash on Windows; the checked-in build script is not PowerShell-native

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

All four patterns remain design-only; the repository's CI validates shell syntax, a lifecycle JSON fixture, and script contracts, but does not build or start MinIO. Pattern 01's source-build script clones and builds tag `RELEASE.2025-10-15T17-29-55Z` in a temporary directory and starts a scratch server on loopback ports 9000/9001. The upstream tag's `go.mod` requires Go 1.24.8; the actual build and runtime output remain unverified. Review [pattern 01](examples/01-source-build/README.md) before any isolated trial. Never point the smoke test at a production data directory or reuse production credentials. No runtime-validated quickstart is currently established.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-source-build](examples/01-source-build/README.md) | Written; runtime pending | Building MinIO from source when release downloads are unavailable |
| 02 | [02-bucket-setup](examples/02-bucket-setup/README.md) | Written; runtime pending | Buckets, policies, and console access (credentials in service env only, never in repos) |
| 03 | [03-presigned](examples/03-presigned/README.md) | Written; round-trip assertions added | Presigned URLs for uploads and downloads |
| 04 | [04-versioning-lifecycle](examples/04-versioning-lifecycle/README.md) | Written; runtime pending | Versioning and lifecycle rules for raster and catalog assets |

## Repository layout

```text
minio-cookbook/
├── examples/          # four design-stage patterns with runtime gates
├── tests/             # script-safety and lifecycle fixture contracts
└── .github/workflows/ # shell/JSON/contract CI
├── README.md
└── LICENSE
```

## Roadmap

- Validate the pinned source build and health endpoint on an isolated host.
- Verify `mc` command syntax and bucket policy behavior against the selected MinIO client version.
- Confirm presigned download/upload round trips and lifecycle rule behavior against the target server before production use.

## Validation

The configured workflow checks Bash syntax, parses the lifecycle JSON fixture, and runs Python fixture/script contracts. It does not compile MinIO, launch the server, verify S3 API behavior, test bucket policies, perform presigned upload/download round trips, or exercise lifecycle expiration. The four patterns remain design-stage until those checks run against the pinned source build and target client version.

## Coordinate reference systems and spatial semantics

MinIO is object storage and does not interpret or transform geospatial coordinates. CRS, axis order, units, and georeferencing are properties of stored assets and their metadata, not of the bucket. Preserve each raster/vector/point-cloud asset's native CRS and sidecar/catalog metadata; verify checksums and metadata after transfer. Do not infer reprojection or COG/STAC validity from successful object upload.

## Data provenance and licensing

The repository's JSON fixtures and script contracts are test inputs, not production object data. Future asset examples should use synthetic or redistributable files and document source, license, acquisition date, checksum, CRS, and processing lineage. Repository code is MIT-licensed; MinIO server/client, Go dependencies, and stored datasets retain their own licenses and terms.

## Performance and operational limits

No S3 throughput, multipart behavior, concurrency, durability, replication, erasure coding, versioning, lifecycle execution, or restore performance has been validated by CI. The source-build pattern's scratch server is a disposable smoke-test design, not a durability or production benchmark. Capacity and recovery claims require tests against the exact deployment topology and storage devices.

## Security

Bucket policies, console access, presigned URLs, and lifecycle rules can expose or delete data. Use dedicated service identities, least-privilege bucket policies, TLS, network restrictions, and managed credentials. Never commit access keys, secret keys, or presigned URLs. Apply short expirations and narrow object permissions to presigned links. Validate lifecycle rules on disposable buckets before applying them to retained data. Do not expose a dev console or unauthenticated server publicly.

## Relationships

- **Raster asset storage:** [COG cookbook](https://github.com/ZQM-Computing/cog-cookbook) and [TiTiler cookbook](https://github.com/ZQM-Computing/titiler-cookbook) describe raster formats and serving; no runtime integration is implemented here.
- **Catalog metadata:** [STAC cookbook](https://github.com/ZQM-Computing/stac-cookbook) and [pgSTAC cookbook](https://github.com/ZQM-Computing/pgstac-cookbook) document catalog patterns; bucket/object linking remains a separate configuration concern.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is an index, not a runtime dependency.

### More from this series

- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF creation, validation, TiTiler serving
- [titiler-cookbook](https://github.com/ZQM-Computing/titiler-cookbook) — Dynamic map tiles, STAC endpoints, cloud-native raster serving
- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services

## Maintenance

Maintained independently by ZQM Computing. The documented fleet source tag is `RELEASE.2025-10-15T17-29-55Z`; the upstream source tag requires Go 1.24.8; the fleet's historical build version remains unknown. The workflow uses Python 3.14 for static/contract checks and does not establish server compatibility. Revalidate build provenance, client syntax, and server behavior before changing the pinned tag.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). MinIO, client tools, dependencies, and datasets retain their own terms.
