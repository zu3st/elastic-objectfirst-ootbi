# Object First Ootbi Integration

The Object First Ootbi integration collects the syslog events of [Object First Ootbi](https://objectfirst.com/) backup storage appliances, including the decoy detections of the built-in honeypot, and maps them to the Elastic Common Schema (ECS).

## Data streams

The `event` data stream receives the RFC 5424 syslog messages that every Ootbi node sends for its own event log. The integration covers:

- **Management and configuration:** settings changes with the new settings, cluster membership, certificates, updates, S3 buckets and access keys.
- **Authentication and user management:** console logins and lockouts, failed MFA, and failed re-authentication for sensitive operations.
- **Health alerts:** activation (25xx) and reset (26xx) of node, RAID, disk, NIC, power supply, license and certificate alerts.
- **Metrics store:** service state and RAID/disk state.
- **S3 engine:** service lifecycle, cache, bucket and access key changes, and S3 authorization errors (invalid key, bad signature, clock skew, access denied).
- **Honeypot:** service state and decoy detections, such as port scans, authentication attempts and credential extraction attempts.

## Requirements

Elastic Agent must be installed. The integration requires a Platinum or Enterprise subscription, because the bundled detection rules use alert suppression. For more details, check the Elastic Agent [installation instructions](docs-content://reference/fleet/install-elastic-agents.md).

The integration supports Ootbi 1.7.

## Setup

1. Add the integration to an Elastic Agent policy and choose the TCP/TLS or UDP input. The default listen ports are 9620 (TCP) and 9621 (UDP).
2. In the Ootbi web console open **Settings > Notifications > Syslog** and add a syslog server with the Elastic Agent host, port and protocol.
3. Select the severities to forward. Events with severity *Verbose* are never sent. Do not exclude event IDs that you need for detection, for example `7030-7041` (honeypot) or `2330-2355` (authentication).

Every node in an Ootbi cluster sends only its own events from its own address. Allow all node addresses on the agent host firewall.

### TLS

For the TLS transport, configure a server certificate and key in the **SSL Configuration** of the TCP input. Ootbi checks the server certificate against its trust store. When **allow untrusted** is enabled in the console, it pins the certificate fingerprint instead. Ootbi presents its HTTPS certificate as a TLS client certificate, which can be required with `client_authentication: required`.

### Message size

Configuration change events carry the complete new settings as JSON, and event 2140 carries the whole cluster configuration. The UDP input default `max_message_size` is therefore raised to 64KiB. Prefer TCP or TLS for complete delivery.

### Delivery behaviour

Ootbi polls its event log every 5 seconds and forwards new events. Keep the following in mind:

- **Use a single syslog target where possible.** When one of several targets fails, a healthy target advances the shared position, and the failed target permanently misses those events. With a single target, unsent events are sent again on the next poll, so duplicates are possible.
- **A poll forwards at most the 1000 newest events.** After a longer outage or an event storm, older events are never forwarded.
- **The appliance rate-limits S3 authorization errors.** It sends at most 3 events per access key per hour; 6600/6602/6603 share one counter and 6601 has its own. The third event carries a "silenced" suffix.
- **Honeypot detections are aggregated** per attacker IP and event in a 10 second window. Under sustained activity they repeat every few seconds. Their `@timestamp` is the oldest activity in the window.
- **Some events are suppressed or dropped.** S3 engine events are dropped while a node is updating, and maintenance mode suppresses many other events.
- **The header and structured data are ASCII.** Non-ASCII characters in node names, user names or settings arrive as `?`. Only the message text is UTF-8.

## Parsing notes

- Ootbi does not escape structured-data values (`"`, `\`, `]`). The `settings` parameter contains raw JSON. The ingest pipeline therefore parses RFC 5424 with a tolerant parser instead of the Elastic Agent `syslog` processor.
- `@timestamp` is the event time from the `DateTime` structured-data parameter. `event.created` is the syslog header timestamp, which is the time the event was sent. Events are sent by polling every 5 seconds.
- `observer.name` is the node that logged the event. `objectfirst_ootbi.event.affected_node` is the node named in the message, which can be a partner node.
- Values that exist only in the message text are extracted per event ID. Examples are the attacker IP of honeypot detections, the user and client IP of failed logins, and the access key, action, client and resource of S3 authorization errors. Text that a remote party controls, such as the user name typed at the login form or the access key of an S3 request, is read so that it cannot shift the values after it. Messages that do not match the known template, or whose S3 access key, action or client address has an unexpected form, are tagged `objectfirst_ootbi_message_mismatch` and get no extracted values. Unknown event IDs are tagged `objectfirst_ootbi_unknown_event_id`.
- Honeypot detections (7030-7041) are `event.kind: alert` with `rule.*` and MITRE ATT&CK `threat.*` fields. The Elastic Security *External Alerts* rule turns them into detections. `event.severity` follows that rule's severity mapping (21 low, 47 medium, 73 high, 99 critical). Product health alerts stay `event.kind: event`.
- The S3 rate-limit suffix `Too many identical events, event will be silenced for N` is parsed into `objectfirst_ootbi.event.throttle.*`.
- S3 engine errors are rendered as `[Status value=".." category=".." message=".."]`. They are parsed into `objectfirst_ootbi.event.status.*` and `objectfirst_ootbi.event.error_details`. `[Module ..]` and `[Object ..]` blocks are parsed into `objectfirst_ootbi.event.s3.*`.

## Dashboards

The integration installs five dashboards, linked to each other by a navigation bar. All of them filter on `data_stream.dataset: objectfirst_ootbi.event` and use the `logs-*` data view.

| Dashboard | Content |
|---|---|
| **[Object First Ootbi] Overview** | Event volume by level and node, honeypot detections, failed logins, configuration changes, S3 authorization failures, health alerts, recent warnings and errors |
| **[Object First Ootbi] Honeypot** | Detections over time and by type, attacker sources with detection types and last seen time, decoy protocols, honeypot disabled or stopped, detection and service event lists |
| **[Object First Ootbi] Access and Configuration** | Console logins, failed logins by source and user, lockouts, MFA failures, failed re-authentication by operation, configuration changes by user |
| **[Object First Ootbi] S3 Storage** | Invalid credentials and denied actions by access key and client, denied actions, affected buckets, rate-limited keys, bucket and access key changes |
| **[Object First Ootbi] Health and Alerts** | Health alerts raised and reset over time, alerts by type and affected node, errors and critical events, RAID and service problems |

![Overview dashboard](../img/objectfirst_ootbi-overview.png)

![Honeypot dashboard](../img/objectfirst_ootbi-honeypot.png)

## Detection rules

The integration ships 23 Elastic Security detection rules. Each has an investigation guide, a MITRE ATT&CK mapping and highlighted investigation fields. After the integration is installed, they appear in **Security > Rules > Detection rules > Add Elastic rules** (search for the tag `Data Source: Object First Ootbi`). They are installed disabled.

| Area | Rules |
|---|---|
| Honeypot | Veeam credential extraction attempt (critical), authentication attempt against a decoy service, Veeam console connections to the decoy, network scan of the decoy, data sent to decoy services, cumulative suspicious activity |
| Honeypot tampering | Honeypot disabled, failed re-authentication to disable or stop the honeypot, honeypot failed or stopped unexpectedly |
| Console access | MFA challenge failed, account or source IP locked out, failed logins for multiple users from one source (threshold), failed re-authentication for a sensitive operation, management account password reset, management user created |
| S3 storage | Request with invalid credentials, destructive action denied (delete or object lock change on immutable storage), bucket deleted, access key created or deleted |
| Configuration | Syslog forwarding settings changed, management allow-list changed or reset, SSH access enabled, node shutdown or restart initiated by a user |

The rules use `event.ingested` as their timestamp. Ootbi forwards events by polling, and honeypot detections carry the start time of their aggregation window.

Noisy rules use alert suppression (Platinum or higher). Suppressed alerts show the number of suppressed events in the alert.

| Rules | Grouped by | Window |
|---|---|---|
| Honeypot detections | `source.ip` | 30 minutes (15 minutes for credential extraction) |
| Honeypot failed or stopped | `observer.name` | 1 hour |
| MFA failed, failed re-authentication | `user.name` | 15 minutes |
| Account or source IP locked out | `source.ip`, `user.name` | 30 minutes |
| Failed logins for multiple users from one source | threshold rule, per `source.ip` | 1 hour |
| S3 invalid credentials, destructive action denied | access key, `source.ip` | 1 hour |
| S3 bucket deleted | bucket | 10 minutes |
| S3 access key created or deleted | access key | 10 minutes |

Under sustained activity the honeypot repeats a detection every few seconds, so suppression keeps one alert per attacker. Bucket and access key changes are reported by the management console and again by the S3 service, so suppression keeps one alert per change.

![Honeypot alert with investigation guide](../img/objectfirst_ootbi-alert-guide.png)

### External Alerts rule

Honeypot detections are written with `event.kind: alert`, so the Elastic **External Alerts** rule also picks them up. Its alerts carry the event message as their name, but only a generic description and investigation guide. If both are enabled, every honeypot detection creates two alerts. Use the dedicated rules and add an exception to External Alerts for `event.dataset: objectfirst_ootbi.event`.

## Logs reference

### Event

**Exported fields**

| Field | Description | Type |
|---|---|---|
| @timestamp | Date/time when the event originated. This is the date/time extracted from the event, typically representing when the event was generated by the source. If the event source has no original timestamp, this value is typically populated by the first time the event was received by the pipeline. Required field for all events. | date |
| data_stream.dataset | The field can contain anything that makes sense to signify the source of the data. Examples include `nginx.access`, `prometheus`, `endpoint` etc. For data streams that otherwise fit, but that do not have dataset set we use the value "generic" for the dataset value. `event.dataset` should have the same value as `data_stream.dataset`. Beyond the Elasticsearch data stream naming criteria noted above, the `dataset` value has additional restrictions:   \* Must not contain `-`   \* No longer than 100 characters | constant_keyword |
| data_stream.namespace | A user defined namespace. Namespaces are useful to allow grouping of data. Many users already organize their indices this way, and the data stream naming scheme now provides this best practice as a default. Many users will populate this field with `default`. If no value is used, it falls back to `default`. Beyond the Elasticsearch index naming criteria noted above, `namespace` value has the additional restrictions:   \* Must not contain `-`   \* No longer than 100 characters | constant_keyword |
| data_stream.type | An overarching type for the data stream. Currently allowed values are "logs" and "metrics". We expect to also add "traces" and "synthetics" in the near future. | constant_keyword |
| event.dataset | Name of the dataset. If an event source publishes more than one type of log or events (e.g. access log, error log), the dataset is used to specify which one the event comes from. It's recommended but not required to start the dataset name with the module name, followed by a dot, then the dataset name. | constant_keyword |
| event.module | Name of the module this data is coming from. If your monitoring agent supports the concept of modules or plugins to process events of a given source (e.g. Apache logs), `event.module` should contain the name of this module. | constant_keyword |
| objectfirst_ootbi.event.affected_node | Cluster node named in the message. Can be a partner node, not the reporting node (`observer.name`). | keyword |
| objectfirst_ootbi.event.affected_node_id | Node ID named in the message. | keyword |
| objectfirst_ootbi.event.alert.id | Ootbi alert identifier. Activation (25xx) and reset (26xx) events share it. | keyword |
| objectfirst_ootbi.event.alert.state | `active` for an alert activation, `reset` for its deactivation. | keyword |
| objectfirst_ootbi.event.cache_path | S3 engine cache drive path. | keyword |
| objectfirst_ootbi.event.certificate_thumbprint | Certificate thumbprint. | keyword |
| objectfirst_ootbi.event.cluster.id | Ootbi cluster ID. | keyword |
| objectfirst_ootbi.event.cluster.name | Ootbi cluster name. | keyword |
| objectfirst_ootbi.event.count | Count reported in the message (objects, fans). | long |
| objectfirst_ootbi.event.data.node_info | OS and kernel versions attached to version discrepancy alerts (`nodeInfo`). | flattened |
| objectfirst_ootbi.event.data.node_size_info | Per node capacity attached to space imbalance alerts (`nodeSizeInfo`). | flattened |
| objectfirst_ootbi.event.data.other | Other `ootbi_event_data` parameters. | flattened |
| objectfirst_ootbi.event.data.raid_info | RAID state attached to storage alerts (`raidInfo`). | flattened |
| objectfirst_ootbi.event.data.raw | Raw data parameter that could not be parsed. | keyword |
| objectfirst_ootbi.event.data.settings | New settings of a configuration change (JSON `settings` parameter). Sensitive values are masked by the appliance. | flattened |
| objectfirst_ootbi.event.data.settings_raw | Raw `settings` parameter when it is not valid JSON. | keyword |
| objectfirst_ootbi.event.data.uptime_sec | System uptime in seconds (`uptimeInSec`). | long |
| objectfirst_ootbi.event.data.version | Version of the `ootbi_event_data` structured-data element. | keyword |
| objectfirst_ootbi.event.data_version | Version of the event structured-data schema (`EDataVersion`). | keyword |
| objectfirst_ootbi.event.days_left | Days until a certificate or license expires. | long |
| objectfirst_ootbi.event.disk.bay | Bay in which the disk was detected. | keyword |
| objectfirst_ootbi.event.disk.expected_bay | Bay in which the disk was expected. | keyword |
| objectfirst_ootbi.event.disk.name | Disk name. | keyword |
| objectfirst_ootbi.event.disk.serial | Disk serial number. | keyword |
| objectfirst_ootbi.event.disk.slot | Disk slot. | keyword |
| objectfirst_ootbi.event.disk.wwn | Disk WWN. | keyword |
| objectfirst_ootbi.event.error_details | Error details reported by the appliance. | match_only_text |
| objectfirst_ootbi.event.honeypot.detail | Honeypot detection detail. | keyword |
| objectfirst_ootbi.event.honeypot.msgids | Internal honeypot detection IDs behind a cumulative activity event. | keyword |
| objectfirst_ootbi.event.honeypot.port_count | Number of distinct decoy ports scanned. | long |
| objectfirst_ootbi.event.honeypot.protocols | Decoy protocols the attacker interacted with. | keyword |
| objectfirst_ootbi.event.kernel_version | OS kernel version named in the message. | keyword |
| objectfirst_ootbi.event.license_expiration | License expiration date, as reported. | keyword |
| objectfirst_ootbi.event.name | Ootbi event name, e.g. `UserLogInFailed`. | keyword |
| objectfirst_ootbi.event.network_adapter | Network adapter (interface) name. | keyword |
| objectfirst_ootbi.event.new_value | New value of a changed setting (cluster name, node name, threshold). | keyword |
| objectfirst_ootbi.event.node_id | UUID of the Ootbi node that logged the event (`NodeId` structured-data parameter). | keyword |
| objectfirst_ootbi.event.operation | Requested operation, e.g. `Shutdown` or `Reboot`. | keyword |
| objectfirst_ootbi.event.previous_value | Previous value of a changed setting (cluster name, node name, threshold). | keyword |
| objectfirst_ootbi.event.raid.name | RAID array name. | keyword |
| objectfirst_ootbi.event.raid.progress_percent | RAID rebuild or check progress in percent. | float |
| objectfirst_ootbi.event.raid.time_left | Estimated time left for the RAID operation, as reported. | keyword |
| objectfirst_ootbi.event.reason | Reason reported by the appliance. | keyword |
| objectfirst_ootbi.event.s3.access_key_id | S3 access key ID. | keyword |
| objectfirst_ootbi.event.s3.action | S3 API action, e.g. `s3:PutObject`. | keyword |
| objectfirst_ootbi.event.s3.bucket | S3 bucket name. | keyword |
| objectfirst_ootbi.event.s3.listen_address | S3 engine listen address. | keyword |
| objectfirst_ootbi.event.s3.module | S3 engine module name (from `[Module name=..]`). | keyword |
| objectfirst_ootbi.event.s3.module_component | S3 engine module component (`reader` or `writer`). | keyword |
| objectfirst_ootbi.event.s3.object_id | S3 engine object ID, as rendered (`[Object bucket=.. name=..]`). | keyword |
| objectfirst_ootbi.event.s3.object_key | S3 object key, from the resource ARN. | keyword |
| objectfirst_ootbi.event.s3.object_size | Object size from an `[Object ... size=..]` block. | long |
| objectfirst_ootbi.event.s3.resource | S3 resource ARN. | keyword |
| objectfirst_ootbi.event.sensor_name | IPMI sensor name (power supply, fan). | keyword |
| objectfirst_ootbi.event.service.name | Name of the appliance service whose state changed. | keyword |
| objectfirst_ootbi.event.service.previous_state | Previous state of the appliance service. | keyword |
| objectfirst_ootbi.event.software_version | Ootbi software version named in the message. | keyword |
| objectfirst_ootbi.event.state | New state reported in the message, e.g. `enabled`. | keyword |
| objectfirst_ootbi.event.status.category | Error status category from an S3 engine `[Status ...]` block, e.g. `generic`. | keyword |
| objectfirst_ootbi.event.status.code | Error status value from an S3 engine `[Status value=.. category=.. message=..]` block (errno for the `generic` category). | long |
| objectfirst_ootbi.event.storage_pool.detail | S3 engine storage pool detail (mount point). | keyword |
| objectfirst_ootbi.event.storage_pool.name | S3 engine storage pool. | keyword |
| objectfirst_ootbi.event.syslog_server | Syslog server, as `\<host\>:\<port\> \<protocol\>`. | keyword |
| objectfirst_ootbi.event.threshold_percent | Free space threshold in percent. | long |
| objectfirst_ootbi.event.throttle.silenced_for | Duration for which identical S3 events are silenced, as reported. | keyword |
| objectfirst_ootbi.event.throttle.silenced_seconds | Duration for which identical S3 events are silenced, in seconds. | long |
| objectfirst_ootbi.event.uptime | System uptime, as reported. | keyword |
| objectfirst_ootbi.event.username | `Username` structured-data parameter when it names a service account rather than an actor (honeypot events: `honeypot`). | keyword |
| observer.product | The product name of the observer. | constant_keyword |
| observer.vendor | Vendor name of the observer. | constant_keyword |

