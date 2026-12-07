# NIPA
Public release repository for NIPA (NeuroImaging Processing &amp; Analytics) application wheels and release notes.

## Current release

[NIPA 3.0.19](https://github.com/WizardYan/NIPA/releases/tag/nipa3-v3.0.19) adds **Use together in Analysis** for exact multi-subject/session Artifact selections and portable source metadata for independent batch plugins. All 378 installed-wheel core regressions passed, with identical clean-build checksums. No new schema migration is required from schema 5; historical records are preserved.

[Merge tables 0.1.0](https://github.com/WizardYan/nipa-plugins/releases/tag/merge_tables-v0.1.0) appends selected CSV Artifacts into one CSV with subject/session and row-level source provenance. It requires NIPA 3.0.19+ and needs no runtime image or license. Its 14 engineering tests and isolated GUI execution passed; see the release notes for verification limits. Upgrade NIPA, then open Plugin Store → Check for updates → Install plugin.

The official Plugin Store offers [pyment 0.1.1](https://github.com/WizardYan/nipa-plugins/releases/tag/pyment-v0.1.1) and [brainageR 0.1.2](https://github.com/WizardYan/nipa-plugins/releases/tag/brainager-v0.1.2) for NIPA 3.0.17+. Their 46 combined engineering regressions passed; complete real SIF builds and MRI predictions remain unverified. See each plugin README for setup and licensing.

Install the wheel into your existing NIPA 3 Python environment, back up your storage directory, and restart with the same storage root and port. NIPA 4 is managed separately.

The [official plugin repository](https://github.com/WizardYan/nipa-plugins) distributes plugin source, documentation and installable packages. [Official plugins v2.3.5](https://github.com/WizardYan/nipa-plugins/releases/tag/v2.3.5) require NIPA 3.0.15 or newer; compatible older packages remain in the catalog.
