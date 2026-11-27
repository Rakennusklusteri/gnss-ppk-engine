# Third-party software notices

This repository's Apache-2.0 license covers original project contributions. **It does not relicense third-party software.**

Planned tools (not yet bundled into this repository):

| Component | Purpose | License status |
|---|---|---|
| RTKLIB | GNSS conversions and PPK solver | Verify exact upstream or fork license and associated notices before bundling binaries or source |
| Syft | Software inventory and SBOM | Check the selected release and preserve applicable notices |
| Grype | Vulnerability analysis | Check the selected release and preserve applicable notices |
| Python libraries | Input adapters, coordinates and QA | Pin versions and include transitive licenses once selected |

Prior to distributing OCI images, generate a component inventory, review applicable licenses, and add notices/source availability obligations where necessary. SBOM and CVE scanning do not replace legal license-compliance review.
