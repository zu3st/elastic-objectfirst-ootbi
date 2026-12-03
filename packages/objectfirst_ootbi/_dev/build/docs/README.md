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

{{fields "event"}}
