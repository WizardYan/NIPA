# NIPA
Public release repository for NIPA (NeuroImaging Processing &amp; Analytics) application wheels and release notes.

## Current release

[NIPA 3.0.18](https://github.com/WizardYan/NIPA/releases/tag/nipa3-v3.0.18) adds optional, reversible BIDS image compression with verified external originals backups, plus stable project ordering and single-click activation fixes. Automatic compression defaults to off. All 375 installed-wheel regression tests passed, and two clean builds produced identical checksums. Existing Artifact IDs and historical records are preserved; no new database migration is required from schema 5. Download the wheel, manifest and SHA-256 checksums from the release. See the release notes for maintenance requirements and verification limits.

The official Plugin Store offers [pyment 0.1.1](https://github.com/WizardYan/nipa-plugins/releases/tag/pyment-v0.1.1) and [brainageR 0.1.2](https://github.com/WizardYan/nipa-plugins/releases/tag/brainager-v0.1.2) for NIPA 3.0.17+. Their 46 combined engineering regressions passed; complete real SIF builds and MRI predictions remain unverified. See each plugin README for setup and licensing.

Install the wheel into your existing NIPA 3 Python environment, back up your storage directory, and restart with the same storage root and port. NIPA 4 is managed separately.

The [official plugin repository](https://github.com/WizardYan/nipa-plugins) distributes plugin source, documentation and installable packages. [Official plugins v2.3.5](https://github.com/WizardYan/nipa-plugins/releases/tag/v2.3.5) require NIPA 3.0.15 or newer; compatible older packages remain in the catalog.
