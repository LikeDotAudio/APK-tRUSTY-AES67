# PLUGIN.AES67 contracts

Paths are under `SRC/`.

## Ports

| Port | Use | Kept at |
|---|---|---|
| TCP 8130 (loopback) | pages and REST API | `config.ini` `http_port`, `src/web.rs` |
| TCP 8191 (loopback) | agent `/status` and `/telemetry` | `agent.toml` `[telemetry]` |
| TCP 8554 on `0.0.0.0` | RTSP `DESCRIBE` for RAVENNA; open only while a sender is advertised or was advertised | `config.ini` `rtsp_port`, `src/ravenna.rs:201-219` |
| UDP, per stream (default 5004, groups `239.69.0.<n>`) | RTP in and out | `src/config.rs:205-224`, `:407-417`, `src/net.rs:85-121` |
| mDNS | `_ravenna_session._sub._rtsp._tcp.local.` | `src/ravenna.rs:36`, `:137-155` |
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

The path is cut at `?`. A request head over 64 KiB or a body over 1 MiB is dropped. Each answer has `Cache-Control: no-store`, `Access-Control-Allow-Origin: *` and `Connection: close`; `OPTIONS` answers 200; `/` answers 302 to `status` (`web.rs:153-216`, `:269`). `GET selftest` runs depth `self`. A preview body is a source, or `{"source": …, "settings": …}`; the answer is `{sdp, live, sap{wanted, node_announces, group, port}, ravenna{wanted, advertised}, rtsp_url}` (`web.rs:315-345`). `POST sources` with the `id` of an existing stream replaces it (`web.rs:376-399`).

**Security.** With no token, any caller of the port can change streams. A new or replaced source is `enabled` by default and can send capture channels to a unicast address. `POST` does not check `Content-Type`, so a web page in a browser on this host can send it to `127.0.0.1:8130` without a CORS preflight. Set `APK_AES67_TOKEN` to stop this.

`/api/…` with no version is an alias for one release. Other versions get 404 (`web.rs:244-266`). With `APK_AES67_TOKEN` set, each `PUT`, `POST` and `DELETE` needs `Authorization: Bearer` or `X-APK-Token` (`web.rs:234-242`). 

## Bus topics (root `APK.audio/System/Protocols/aes67`)

| Topic | Retained | Content | Kept at |
|---|---|---|---|
| `Stream/Source/<id>`, `Stream/Sink/<id>` | yes, on change | configuration and state, no counters | `src/bus.rs:162-210` |
| `Clock`, `Audio` | no, each 5 s | clock and card state | `src/bus.rs:150` |
| `Agent/…` | by the contract | agent report | `src/bus.rs:125-132` |
| `outgoing/command` (subscribed, QoS 1; no authentication of its own) | retained messages are ignored | `{"op":"enable"\|"disable","kind":"source"\|"sink","id":1}`, `{"op":"apply","settings":{}}`, `{"op":"reload"}` | `src/daemon.rs:534-564`, `src/bus.rs:96-109` |
| `CommandResult` | no | result of one command | `src/bus.rs:108` |
| `config`, `status`, `incoming/api` | by the runner | as for every plugin | `apk-plugin-runner` |

`<topic>` is `[aes67] topic` of the `APK_PLUGIN_CONFIG` file or the built-in file (`src/bus.rs:41-59`). Stream documents and agent leaves go at QoS 1; `Clock`, `Audio` and `CommandResult` at QoS 0. The client id is `apk-aes67-daemon-<pid>`, keep-alive 30 s (`src/bus.rs:64-69`). A reconnect sends all streams again. The agent report is sent on change and each 60 s. Its state is `unavailable` (no interface), `listening`, or `partial` with a list of what is missing (`src/daemon.rs:398-436`).

## Media wire formats

| Item | Rule | Kept at |
|---|---|---|
| RTP header | 12 bytes, V=2, no CSRC or extension when sent; the reader accepts both and padding | `src/rtp.rs:30-65` |
| Payload | L16 or L24, big-endian, interleaved; at most 1440 bytes | `src/rtp.rs:13-18`, `:70-108` |
| Sender | timestamp = PTP seconds × rate mod 2³², aligned to the packet; random SSRC and first sequence | `src/tx.rs:172-215` |
| Receiver | one SSRC; another takes over after 500 ms of silence; a gap of 1-100 packets is filled with silence; a late packet is dropped | `src/rx.rs:157-190` |
| SDP | shared `apkaudio_ravenna::sdp`; session name `<node> <name>`, `ts-refclk`, `mediaclk` offset 0, source filter for multicast, `channel-order` for ST 2110-30 | `src/sdp.rs:15`, `src/tx.rs:64-92` |
| DSCP, TTL | media 34 and 32 by default; SAP sender DSCP 34 | `src/config.rs:205-224`, `src/daemon.rs:163` |

## SAP and RAVENNA

- SAP: each announce interval (clamped 5-300 s) and on change; a removed or changed SDP gets a deletion. Sessions are keyed by (origin, hash), replaced by name, and forgotten after `timeout_s` (`src/daemon.rs:313-337`, `src/sap.rs:95-139`).
- A receiver with `follow` takes the newest session with that `s=` name, from any sender on the network (`src/sap.rs:133-139`).
- RTSP: `OPTIONS` (`Public: OPTIONS, DESCRIBE`) and `DESCRIBE …/by-name/<name>` or `…/by-id/<id>`; answers 200, 400, 404, 405; idle limit 10 s; at most 64 head lines (`src/ravenna.rs:222-288`). There is no authentication and no limit on the number of connections or the length of a line.

## PTP

PTPv2 (domain from the settings) on UDP 319 and 320, event TOS EF, TTL 1. The port identity is the interface MAC as EUI-64 with port `0x0a67`. A master is dropped after 8 s. A phase error over 2 ms is stepped; `locked` is four updates within 100 µs. Status `state`: `system`, `faulty`, `listening`, `slave`, `uncalibrated` (`src/clock.rs:44-56`, `:232-241`, `:372-399`, `:562-597`). If the bind fails, the clock is `CLOCK_TAI`.

## Validation of settings (`src/config.rs:335-465`)

- Rate 44100, 48000, 88200 or 96000; clock `ptp` or `system`; SAP group multicast; SAP timeout 30-86400 s; `rtsp_port` not 0 and not `http_port`.
- At most 16 sources and 16 sinks; ids unique in each list.
- Source: a name; 1-8 channels (65535 = silence); payload type 96-127; DSCP 0-63; `ptime_us` 125, 250, 333, 1000 or 4000; payload at most 1440 bytes; a conformance level for ST 2110-30.
- Sink: enabled needs `sdp` or `follow`; pasted SDP at most 8 channels; `map` at most 8; `delay_ms` 0.5-2000.
- The 8-channel limit is checked on pasted SDP only. SDP from a followed SAP session goes to the receiver without this check (`src/daemon.rs:274-291`).

## Host and browser

ALSA through `cpal` (F32, I32 or I16) with names such as `hw:CARD=AES67,DEV=1`; it also reads `/sys/class/net/<if>/address`, `/proc/sys/kernel/hostname` and getifaddrs (`src/audio.rs:248-284`, `src/net.rs:25-63`, `src/daemon.rs:199-204`). The pages keep `apk-aes67-token` and `apk-aes67-matrix-hide` in `localStorage`.

## Self test (`src/self_test.rs`)

Module `aes67`. Depth Own: `landing_spots_build`, `config_section_still_names_this_module`, `first_boot_settings_validate`, `l24_round_trips`, `aes67_sdp_round_trips`, `st2110_30_sdp_round_trips`, `sap_round_trips`. Depth Device: `a_sound_card_is_visible`, `a_network_interface_resolves`.

## Settings file

JSON at `APK_AES67_STATE` (default `/var/lib/apkaudio/aes67/settings.json`). Fields: `schema`, `node_name`, `interface`, `sample_rate`, `clock {source, domain}`, `audio {capture_device, playback_device, capture_channels, playback_channels, period_frames}`, `sap`, `http_port`, `rtsp_port`, `sources[]`, `sinks[]` (`src/config.rs:41-147`). A source has `id, enabled, name, profile, address, port, ttl, dscp, payload_type, encoding, ptime_us, channels[], sap, ravenna`. A sink has `id, enabled, name, sdp, follow, delay_ms, map[]`. A file with a newer `schema` is refused (`config.rs:152`). Current `SETTINGS_SCHEMA` is 1.

## `config.ini` `[aes67]` keys

`raise`, `enabled`, `node_name`, `interface`, `sample_rate`, `clock_source`, `ptp_domain`, `capture_device`, `playback_device`, `capture_channels`, `playback_channels`, `sap_announce`, `sap_listen`, `sap_interval_s`, `sap_group`, `sap_port`, `sap_ttl`, `sap_timeout_s`, `source_slots`, `sink_slots`, `http_port`, `ui_path`, `rtsp_port`. All except `raise` and `enabled` are first-boot defaults. No code reads `ui_path`. The file has no `topic` key on purpose (`config.ini:57-64`).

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

## Audit coverage

Read line by line: every `.rs` file under `SRC/src/`, `src/web/{config,matrix,status}.html`, `src/web/style.css`, `loopback/aes67-loopback.sh`, `agent.toml`, `config.ini`, `Cargo.toml`, the untracked `.cargo/config.toml`, `Docker/docker-compose.yml`, `Docker/Dockerfile.loopback`, `.github/workflows/ci.yml`, `README.md`.

Not read: the vendored `src/web/vendor/apk-table/` files, `Cargo.lock`, `.gitignore`, the shared plugin image and compose base, and the `apk-plugin-runner`, `apkaudio-contracts` and `apkaudio-ravenna` sources. Claims about the shared SDP, SAP and PTP readers rest on their use here.
