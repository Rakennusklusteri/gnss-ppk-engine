# GNSS PPK Engine

Open-source GNSS post-processing and georeferencing components developed in the **SmartBuiltNorth** context. The security and software-transparency work is a **cybersecurity demonstration focused on discovering software dependencies, known vulnerabilities, and dark/unmanaged data flows**. Local Datahub is one possible later deployment environment, not the goal of the cybersecurity demonstration.

> **Status: early-stage research and development.** This repository currently contains the project documentation and supply-chain security scaffolding. A verified PPK processing pipeline has **not** yet been released.

## Purpose

Provide a reusable, locally operated GNSS workflow, independent of any single scanner or correction-data provider.

- **Rover inputs:** 3DMakerpro Eagle RTCM3 recordings, RINEX, and later other supported raw GNSS formats.
- **Base inputs:** DJI D-RTK 2 RTCM recordings, u-blox ZED-F9P UBX/RINEX, permanent reference stations, and virtual RINEX.
- **Processing (planned):** validate observations and timestamps; convert to RINEX; run RTKLIB post-processing; evaluate solution quality; align resulting trajectories to scanning/SLAM data.
- **Outputs (planned):** corrected GNSS trajectory, quality report, coordinate transformation metadata, and machine-readable georeferencing exports.
- **Deployment (planned):** OCI-compatible containers using Podman or Docker in a segmented Local Datahub network.

## Architecture

```text
Eagle rover RTCM3 ──┐
                     ├── validate / convert ── RTKLIB PPK ── quality report
DJI / F9P / RINEX ──┘                               │
                                                     └── GNSS–SLAM alignment
                                                         └── GIS / LiDAR / COLMAP
```

PPK processing, GNSS data acquisition, and base-station logging are separate concerns. Future services may use independent containers; no external network access is required for processing locally available observations.

## Development roadmap

1. Documentation, licensing, sample-data privacy rules and security policy.
2. RTCM3 validation and adapters for Eagle and DJI; time-overlap reporting.
3. RINEX conversion and reproducible RTKLIB execution.
4. PPK solution-quality checks and independent validation.
5. OCI packaging, SBOM generation and recurring CVE scanning.
6. ZED-F9P, reference-station data acquisition, and georeferencing integration.

See [ROADMAP.md](ROADMAP.md) and [docs/supply-chain-security.md](docs/supply-chain-security.md).

## Safety and liability notice

**This is experimental software, not a certified surveying, navigation, machine-control or safety system.**

GNSS post-processing results depend on observation quality, reference-station coordinates, antenna phase-center and lever-arm corrections, timing, satellite geometry, atmospheric effects, coordinate reference systems, datum/epoch and height models, software configuration, and independent quality control. A PPK FIX status alone does not establish absolute positional accuracy.

**Users and operators are responsible for** verifying observations, parameters, applicable coordinate and height reference systems, reference-point accuracy, result quality, and fitness for the intended purpose **before relying on any output**. Do not use unverified outputs to control vehicles, construction machinery, robots, or other safety-critical systems; use qualified survey professionals and independent control measurements where required.

The software is provided **"AS IS" and without warranties**, and liability is limited as provided in Sections 7 and 8 of the [Apache License 2.0](LICENSE), **to the extent permitted by applicable law**. Nothing in this notice overrides mandatory legal duties or replaces professional requirements. Neither the Rakennusklusteri organization nor individual contributors provide a guarantee of accuracy, availability, safety, fitness for purpose, or compliance solely by publishing this software.

This notice is explanatory, not an amendment to the Apache License 2.0.

## Security and dependency transparency

**Cybersecurity demonstration:** map the software supply chain, identify vulnerable packages, and make otherwise hidden dependencies and data flows visible. SBOM + CVE checks are one control in this demonstration; network egress observation, data-flow inventory and access control are separate controls and are not implemented by an SBOM scanner alone.

The project uses **Syft** to produce CycloneDX SBOMs and **Grype** to check them against vulnerability advisories. A minimal, manually runnable GitHub Actions workflow is provided in [`.github/workflows/sbom-cve.yml`](.github/workflows/sbom-cve.yml). When container images are introduced, image SBOM and image vulnerability checks must be added explicitly; scanning the repository directory alone does not scan future container layers.

SBOMs and CVE reports are point-in-time evidence, **not certifications** or proof that software is vulnerability-free. Review findings, maintain the scanner database, and account for components built from source.

See [SECURITY.md](SECURITY.md) for reporting and [docs/supply-chain-security.md](docs/supply-chain-security.md) for the threat model.

## Data handling

**Do not commit real scans, raw GNSS logs, exact site coordinates, access tokens, correction-service credentials, or client datasets.** Use synthetic or explicitly approved redacted test fixtures. See [`.gitignore`](.gitignore).

## License

Original project code and documentation are intended to be made available under **Apache License 2.0**. See [LICENSE](LICENSE). Third-party libraries and programs retain their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

© 2026 Rakennusklusteri contributors. Exact copyright holders for future contributions should be recorded as code is added.
