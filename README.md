# Object First Ootbi integration for Elastic

[![CI](https://github.com/zu3st/elastic-objectfirst-ootbi/actions/workflows/ci.yml/badge.svg)](https://github.com/zu3st/elastic-objectfirst-ootbi/actions/workflows/ci.yml)

This repository contains the source of the Elastic integration package for [Object First Ootbi](https://objectfirst.com/) backup storage appliances. The package collects the syslog events of every Ootbi node with Elastic Agent, including the detections of the built-in honeypot, and maps them to the Elastic Common Schema (ECS).

The package contains:

- an ingest pipeline for the Ootbi syslog format (RFC 5424 with unescaped structured data) and every Ootbi event ID,
- 23 Elastic Security detection rules with investigation guides, covering the honeypot, console access, S3 storage and configuration changes,
- five Kibana dashboards: Overview, Honeypot, Access and Configuration, S3 Storage, and Health and Alerts.

The package documentation is in [`packages/objectfirst_ootbi/docs/README.md`](packages/objectfirst_ootbi/docs/README.md).

![Honeypot dashboard](packages/objectfirst_ootbi/img/objectfirst_ootbi-honeypot.png)

## Requirements

- Elastic Stack 8.19 or 9.1 and later
- A Platinum or Enterprise subscription, because the detection rules use alert suppression
- Elastic Agent enrolled in Fleet

## Repository layout

The repository follows the layout of [elastic/integrations](https://github.com/elastic/integrations). The package lives in `packages/objectfirst_ootbi` and is built and tested with [elastic-package](https://github.com/elastic/elastic-package).

```
packages/objectfirst_ootbi/
├── _dev/                    build configuration and the source of the package README
├── data_stream/event/       agent input templates, ingest pipeline, fields and pipeline tests
├── docs/README.md           generated package documentation
├── img/                     icon and screenshots
├── kibana/                  dashboards, saved searches and detection rules
├── changelog.yml
└── manifest.yml
```

## Build

```bash
cd packages/objectfirst_ootbi
elastic-package check
```

`elastic-package check` lints the package, regenerates `docs/README.md` from `_dev/build/docs/README.md` and builds `build/packages/objectfirst_ootbi-<version>.zip` at the repository root.

Run the pipeline tests against a local stack:

```bash
elastic-package stack up -d --services elasticsearch
cd packages/objectfirst_ootbi
elastic-package test pipeline
```

## Continuous integration

Every push and pull request runs the [CI workflow](.github/workflows/ci.yml):

- `elastic-package check` lints and builds the package and fails if the generated `docs/README.md` is not committed. The built package is attached to the run as the `package` artifact.
- `elastic-package test` runs the asset, static and pipeline tests on an Elastic stack of the oldest supported 8.x and 9.x versions and on the latest release.

Pushing a tag `v<version>` that matches the version in `manifest.yml` runs the [release workflow](.github/workflows/release.yml). It builds the package, creates a build provenance attestation and drafts a GitHub release with the package zip, `SHA256SUMS` and the changelog entry as release notes.

## Install

Download `objectfirst_ootbi-<version>.zip` and `SHA256SUMS` from the [latest release](https://github.com/zu3st/elastic-objectfirst-ootbi/releases/latest), or build the package yourself. Verify the download:

```bash
sha256sum -c SHA256SUMS
gh attestation verify objectfirst_ootbi-0.1.2.zip --repo zu3st/elastic-objectfirst-ootbi
```

Upload the package to Kibana with the Fleet API:

```bash
curl -u elastic -X POST "https://<kibana>/api/fleet/epm/packages" \
  -H "kbn-xsrf: true" -H "Content-Type: application/zip" \
  --data-binary @objectfirst_ootbi-0.1.2.zip
```

Then add the integration to an agent policy (**Management > Integrations > Object First Ootbi**) and install the detection rules from **Security > Rules > Detection rules > Add Elastic rules**. For a local `elastic-package` stack, `elastic-package install` in the package directory does the same.

## License

The integration is released under the [MIT License](LICENSE).

The Object First name, the Ootbi name and the Object First logo, including the package icon `packages/objectfirst_ootbi/img/objectfirst_ootbi-logo.svg`, are trademarks of their respective owner and are not covered by the MIT License. They are used only to identify the product that this integration supports. This project is not affiliated with, sponsored or endorsed by Object First. Elastic, Kibana and Veeam are trademarks of their respective owners. All other trademarks are the property of their respective owners.
