# PLUGIN.AES67 contracts

Paths are under `SRC/`.

## Ports

| Port | Use | Kept at |
|---|---|---|
| TCP 8130 (loopback) | pages and REST API | `config.ini` `http_port`, `src/web.rs` |
| TCP 8191 (loopback) | agent `/status` and `/telemetry` | `agent.toml` `[telemetry]` |
| TCP 8554 | RTSP `DESCRIBE` for RAVENNA | `config.ini` `rtsp_port` |
| UDP 319, 320 | PTPv2 | `src/clock.rs` |
| UDP 9875, group 239.255.255.255 | SAP | `config.ini` `sap_group`, `sap_port` |

## HTTP routes (`src/web.rs:279-310`)

Pages: `/` (redirect), `/status`, `/config`, `/senders`, `/receivers`, `/matrix`, `/style.css`, `/vendor/apk-table/apk-table.{js,css}`.

| Route under `/api/v1/` | Use |
|---|---|
| `GET status`, `devices`, `interfaces`, `browse`, `selftest` | live values, ALSA devices, interfaces, SAP sessions, self test |
| `GET`, `PUT settings` | the whole settings document |
| `GET`, `POST sources`; `GET`, `PUT`, `DELETE sources/{id}` (and `sinks`) | one stream |
| `GET sources/{id}/sdp` | SDP of one sender |
| `POST sources/sdp` | SDP preview; needs no token |

`/api/…` with no version is an alias for one release. Other versions get 404 (`web.rs:244-266`). With `APK_AES67_TOKEN` set, each `PUT`, `POST` and `DELETE` needs `Authorization: Bearer` or `X-APK-Token` (`web.rs:234-242`). The maximum body is 1 MiB.

## Bus topics (root `APK.audio/System/Protocols/aes67`)

| Topic | Retained | Content | Kept at |
|---|---|---|---|
| `Stream/Source/<id>`, `Stream/Sink/<id>` | yes, on change | configuration and state, no counters | `src/bus.rs:162-210` |
| `Clock`, `Audio` | no, each 5 s | clock and card state | `src/bus.rs:150` |
| `Agent/…` | by the contract | agent report | `src/bus.rs:125-132` |
| `outgoing/command` (subscribed) | retained messages are ignored | `{"op":"enable"\|"disable","kind":"source"\|"sink","id":1}`, `{"op":"apply","settings":{}}`, `{"op":"reload"}` | `src/daemon.rs:534` |
| `CommandResult` | no | result of one command | `src/bus.rs:108` |
| `config`, `status`, `incoming/api` | by the runner | as for every plugin | `apk-plugin-runner` |

## Settings file

JSON at `APK_AES67_STATE` (default `/var/lib/apkaudio/aes67/settings.json`). Fields: `schema`, `node_name`, `interface`, `sample_rate`, `clock {source, domain}`, `audio {capture_device, playback_device, capture_channels, playback_channels, period_frames}`, `sap`, `http_port`, `rtsp_port`, `sources[]`, `sinks[]` (`src/config.rs:41-147`). A source has `id, enabled, name, profile, address, port, ttl, dscp, payload_type, encoding, ptime_us, channels[], sap, ravenna`. A sink has `id, enabled, name, sdp, follow, delay_ms, map[]`. A file with a newer `schema` is refused (`config.rs:152`). Current `SETTINGS_SCHEMA` is 1.

## `config.ini` `[aes67]` keys

`raise`, `enabled`, `node_name`, `interface`, `sample_rate`, `clock_source`, `ptp_domain`, `capture_device`, `playback_device`, `capture_channels`, `playback_channels`, `sap_announce`, `sap_listen`, `sap_interval_s`, `sap_group`, `sap_port`, `sap_ttl`, `sap_timeout_s`, `source_slots`, `sink_slots`, `http_port`, `ui_path`, `rtsp_port`. All except `raise` and `enabled` are first-boot defaults. No code reads `ui_path`.

## Environment variables

| Variable | Use |
|---|---|
| `APK_AES67_HTTP_PORT`, `APK_AES67_HTTP_BIND` | web listener |
| `APK_AES67_TOKEN` | write token |
| `APK_AES67_STATE` | settings file |
| `APK_AES67_LOOPBACK`, `_ID`, `_SUBSTREAMS` | loopback loader (`loopback/aes67-loopback.sh`) |
| `APK_TELEMETRY_PORT`, `APK_PLUGIN_CONFIG` | runner values |

## Container

`Plugin-AES67` and `Plugin-AES67-Loopback`, profiles `sound` and `aes67`, labels `audio.apk.raise=compose` and `audio.apk.serves=aes67`, volume `apk-audio-aes67-state` (`Docker/docker-compose.yml`).

## Versions and standards

`apk-plugin-runner` and `apkaudio-contracts` `sdk-v2.5`, `apkaudio-ravenna` `ravenna-v2.5.0` (`Cargo.toml`). AES67, SMPTE ST 2110-30, IEEE 1588-2008 (PTPv2), RFC 2974 (SAP), RFC 4566 (SDP), RTP L16 and L24.

## Additions: build stamp and command result

| Contract | Direction | Detail | Kept at |
|---|---|---|---|
| `APK_IMAGE_REV` | env, read | reported as `node.image_rev` in `GET /api/v1/status` (null when not set) | `SRC/src/daemon.rs:467` |
| `CommandResult` payload | publish | `{"ok": true, "result": …}` or `{"ok": false, "error": …}` | `SRC/src/bus.rs:104-108` |
| Stream document | publish, retained | `config`, `state` (`disabled`, `starting`, `waiting`, or the live state), `error`; a source adds `sdp`, `conformance_level`; a sink adds `stream`, `sender`, `ssrc`. A removed stream is cleared with an empty retained payload | `SRC/src/bus.rs:162-210` |
