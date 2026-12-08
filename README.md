# NIPA
Public release repository for NIPA (NeuroImaging Processing &amp; Analytics) application wheels and release notes.

## Current release

[NIPA 3.0.22](https://github.com/WizardYan/NIPA/releases/tag/nipa3-v3.0.22) adds clearly unverified workflow previews, selective reuse of unchanged planning work and cooperative cancellation of obsolete background requests. Running remains disabled until precise validation completes, and submission checks remain fresh. All 413 installed-wheel regressions passed and two clean builds matched. NIPA 3.0.21 was verified to discover and download the update with SHA-256 validation. Existing schema-5 data needs no migration. See the release notes for measured performance and limitations; cheap local graph construction is not uniformly faster, and real Clinwulf end-to-end acceptance remains outstanding.

[Merge tables 0.1.1](https://github.com/WizardYan/nipa-plugins/releases/tag/merge_tables-v0.1.1) appends selected CSV Artifacts into one CSV with row-level provenance and defaults to local execution on the NIPA server, including Slurm sites. It requires NIPA 3.0.20+ and needs no SIF or license. Its 16 engineering tests and official Store installation passed. Upgrade NIPA, then open Plugin Store → Check for updates → Install/Update Merge tables. Version 0.1.0 remains available for NIPA 3.0.19.

The official Plugin Store offers [pyment 0.1.1](https://github.com/WizardYan/nipa-plugins/releases/tag/pyment-v0.1.1) and [brainageR 0.1.2](https://github.com/WizardYan/nipa-plugins/releases/tag/brainager-v0.1.2) for NIPA 3.0.17+. Their 46 combined engineering regressions passed; complete real SIF builds and MRI predictions remain unverified. See each plugin README for setup and licensing.

Install the wheel into your existing NIPA 3 Python environment, back up your storage directory, and restart with the same storage root and port. NIPA 4 is managed separately.

The [official plugin repository](https://github.com/WizardYan/nipa-plugins) distributes plugin source, documentation and installable packages. [Official plugins v2.3.5](https://github.com/WizardYan/nipa-plugins/releases/tag/v2.3.5) require NIPA 3.0.15 or newer; compatible older packages remain in the catalog.
