THERMALRIGHT DIGITAL for Unraid — 2026.11.28.1.

Fixes installation failing with "Unsupported Unraid version: 7.4.1".

- Accepts stable Unraid 7.4.x in the installer and controller; updates the Community Apps maximum version to 7.4.999.
- Retains stable Unraid 6.12.x and 7.0.x–7.3.x support. Prereleases, newer unsupported versions and other architectures remain refused.
- Checks fresh 7.4.1 installation and upgrade from 7.3.4 while preserving saved settings, temperature categories, scheduled off and resource ownership.
- Runs the CLI and real PHP-FPM suites with pinned PHP 8.3 and PHP 8.4.28 images. The PHP 8.4 HTTP fixture uses Unraid 7.4.1 metadata.

Retry installation with the permanent latest-release plugin URL, or update through Plugins. The previous release cannot be forced to accept 7.4.1 by the Unraid checkbox: its embedded installer and controller both enforce the old version range. This release updates both checks. Refresh Settings with Ctrl+F5 after updating.

The display driver and persistent settings schema are unchanged. Existing CPU/RGB functionality was previously confirmed on Unraid 7.3.4 / LF12; the new 7.4.1 compatibility checks use isolated fixtures and do not certify physical USB behavior on that release. See docs/TEST-REPORT.md and docs/VALIDATION-UNRAID.md.

Install thermalright-digital.plg through Plugins → Install Plugin. Downloads are version-pinned and SHA-256 verified. Keep each build's manifest and annexes together. Offline bundle, corresponding source and third-party licenses are included.
