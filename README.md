# Object First Ootbi integration for Elastic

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
├── img/                     screenshots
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

## Install

Upload the built package to Kibana with the Fleet API:

```bash
curl -u elastic -X POST "https://<kibana>/api/fleet/epm/packages" \
  -H "kbn-xsrf: true" -H "Content-Type: application/zip" \
  --data-binary @build/packages/objectfirst_ootbi-0.1.1.zip
```

Then add the integration to an agent policy (**Management > Integrations > Object First Ootbi**) and install the detection rules from **Security > Rules > Detection rules > Add Elastic rules**. For a local `elastic-package` stack, `elastic-package install` in the package directory does the same.
