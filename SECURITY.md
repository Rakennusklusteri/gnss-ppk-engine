# Security Policy

## Supported versions

This repository is in early-stage development and currently has **no production-supported release**. No security-fix service-level agreement is offered.

## Reporting security issues

**Do not disclose exploitable vulnerabilities, credentials, or sensitive GNSS/location data in public issues.**

Use GitHub's **Report a vulnerability** private reporting feature if enabled in the repository's Security settings. Otherwise contact the repository maintainers through an approved non-public organizational channel. No private contact email is published here until an authorized address is confirmed.

Include an affected version or commit, reproduction steps using synthetic data, impact, and proposed mitigation where available. Do not upload client data or precise unpublished site coordinates.

## Security principles

- Treat RTCM, UBX, RINEX, logs, manifests and external correction streams as untrusted inputs.
- Read raw datasets from read-only mounts and write results to separate directories.
- Keep PPK computation offline where practical; isolate reference-data fetching.
- Restrict container capabilities, network access, and filesystem permissions.
- Generate SBOMs and review vulnerability results before deployment, and rescan deployed versions on database updates.
- Do not interpret absence of reported CVEs as proof of safety.
- Validate GNSS and surveying results independently before operational use.

See [README.md](README.md) for the safety and liability notice.
