# Skosmos branding image

Build from the repository root using `scripts/build-images.py`, which reads the
stack profile. The Dockerfile inherits `quay.io/natlibfi/skosmos:v3.6`, upgrades
the installed PHP 8.3 packages on Ubuntu 24.04, and applies the ACDH assets and
`/entity` compatibility fix under `/var/www/html`.

The build requires the Apache PHP module, PHP CLI, and installed packages from
the Ubuntu `php8.3` source package to be at least `8.3.6-0ubuntu0.24.04.14`.
That Ubuntu package revision contains the November 2026 security backports.
[Ubuntu USN-9185-1](https://ubuntu.com/security/notices/USN-9185-1)

Publish `ghcr.io/acdh-oeaw/vocabs-skosmos:3.6-r1` through the container release
workflow before deploying chart `0.2.0-dev.28`. See `branding/README.md` for the
extension paths and browser acceptance checklist.
