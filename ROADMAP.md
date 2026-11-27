# Development roadmap

This document lists planned work, not implemented or validated functionality.

## Phase 0 — project foundation
- [x] Establish repository and Apache-2.0 licensing
- [x] Publish safety and liability notice
- [x] Add security disclosure policy and dependency-security documentation
- [ ] Verify first dependency and repository SBOM/CVE scan in GitHub Actions

## Phase 1 — GNSS data validation
- [ ] Parse RTCM3 framed messages with CRC24Q validation
- [ ] Extract embedded RTCM3 safely from Eagle BIN and DJI DAT
- [ ] Inspect station ID, observation epochs, message types, signal availability and data gaps
- [ ] Produce automatic base/rover time-overlap reports and sample-fixture tests

## Phase 2 — repeatable PPK
- [ ] Identify and pin RTKLIB revision and build instructions
- [ ] Convert rover/base observations to RINEX
- [ ] Run kinematic PPK and publish FIX/FLOAT/SINGLE QA metrics
- [ ] Assess reference station coordinates, antenna offsets and observation quality
- [ ] Validate against independent known control points

## Phase 3 — deployment and reuse
- [ ] Build rootless-capable OCI image and record immutable image digest
- [ ] Scan final image with Syft + Grype and preserve CycloneDX SBOM
- [ ] Add ZED-F9P and reference-station input adapters
- [ ] Implement GNSS–SLAM alignment and height/CRS metadata
- [ ] Integrate with Local Datahub and segmented network policy
