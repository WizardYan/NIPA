# NIPA
Public release repository for NIPA (NeuroImaging Processing &amp; Analytics) application wheels and release notes.

## Current release

[NIPA 3.0.27](https://github.com/WizardYan/NIPA/releases/tag/nipa3-v3.0.27) gives Analysis a **full-height right-hand workflow canvas**, compact planning status and a left-side **Review and execute** area that stays visible while configuration scrolls. Dependency nodes flow left to right; zoom, **Fit workflow** and an optional node inspector remain available. Planning details expand on demand, and **Review issues** opens them automatically. All **444 installed-wheel regressions passed**, and two clean builds matched. Isolated GUI validation covered Guided and Expert at two desktop sizes, with unchanged synthetic source files and Artifact provenance. NIPA 3.0.26 was verified to discover and download this update with SHA-256 validation. Existing Data improvements, Artifact contracts and schema-5 data are preserved; no plugin update or schema-5 migration is required. See the release notes for details and limitations.

[Merge tables 0.1.1](https://github.com/WizardYan/nipa-plugins/releases/tag/merge_tables-v0.1.1) appends selected CSV Artifacts into one CSV with row-level provenance and defaults to local execution on the NIPA server, including Slurm sites. It requires NIPA 3.0.20+ and needs no SIF or license. Its 16 engineering tests and official Store installation passed. Upgrade NIPA, then open Plugin Store → Check for updates → Install/Update Merge tables. Version 0.1.0 remains available for NIPA 3.0.19.

The official Plugin Store offers [pyment 0.1.1](https://github.com/WizardYan/nipa-plugins/releases/tag/pyment-v0.1.1) and [brainageR 0.1.2](https://github.com/WizardYan/nipa-plugins/releases/tag/brainager-v0.1.2) for NIPA 3.0.17+. Their 46 combined engineering regressions passed; complete real SIF builds and MRI predictions remain unverified. See each plugin README for setup and licensing.

Install the wheel into your existing NIPA 3 Python environment, back up your storage directory, and restart with the same storage root and port. NIPA 4 is managed separately.

The [official plugin repository](https://github.com/WizardYan/nipa-plugins) distributes plugin source, documentation and installable packages. [Official plugins v2.3.5](https://github.com/WizardYan/nipa-plugins/releases/tag/v2.3.5) require NIPA 3.0.15 or newer; compatible older packages remain in the catalog.
