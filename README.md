# Philflix releases

Release files for **Philflix**, a Netflix-style player for Android TV / Google TV.

This repository holds releases only (no source code). Each release has two files:

- `Philflix.apk`: the app
- `latest.json`: the version information Philflix reads to offer updates

Philflix checks `releases/latest/download/latest.json` when it opens and offers the new version
when there is one. To install it by hand, download `Philflix.apk` from the
[latest release](../../releases/latest).
