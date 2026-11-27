# Software supply-chain security

## Goals

Demonstrate cybersecurity controls for **dark/unmanaged data flows** by documenting the GNSS/PPK software supply chain and known vulnerabilities. Local Datahub is a potential later application, not the focus of the security demonstration.

The SBOM catalogs software components; it does not, by itself, reveal live outbound network connections, destinations, or data transfers. Those require separate network-flow observation and governance.

## Selected tools

- **Syft:** software component inventory, with **CycloneDX JSON** as a standard export.
- **Grype:** match identified components to known security advisories, including CVEs.
- **OCI:** package the future PPK runtime independently of Docker or Podman.

The repository includes a **manual GitHub Actions prototype** for scanning checked-in source and dependency manifests. It does **not** yet inspect a production container image. Once a container image is built, scan its **immutable digest** instead of relying on a mutable tag.

## Planned pipeline

```text
source + pinned dependencies
          |
      build OCI image
          |
      Syft image SBOM --------> CycloneDX JSON + digest
          |
      Grype scan -------------> JSON report / policy result
          |
      approval / signed release / local deployment
```

## Local Datahub segregation

Fetching vulnerability database updates may require outbound network access. The protected PPK calculation runtime should use locally mounted observation data and run without internet access whenever feasible. Keep database updates and correction-data retrieval behind separately controlled egress policies.

## Important limits

- SBOM completeness depends on packaging metadata and scanner detection; explicitly record RTKLIB's source revision and build flags when compiling from source.
- A vulnerability advisory is a review signal; applicability depends on the code path, deployment configuration and affected component.
- A clean scan does not establish application security, GNSS integrity, safe machine control or survey accuracy.
- Scan both on release and later as vulnerability databases change.
- Treat generated reports, container metadata and original geolocation files as potentially sensitive.

## GitHub Actions prototype

The `sbom-cve.yml` workflow is manually triggered. It uses Syft and Grype in a containerized CI runner, exports a CycloneDX SBOM and a Grype JSON report, and uploads them as workflow artifacts. Tool releases are pinned to specific versions in the initial workflow and should be upgraded deliberately, with action SHA pinning added before production usage.

The workflow is a *repository source* scan, not a claim that the PPK engine or OCI image is complete.
