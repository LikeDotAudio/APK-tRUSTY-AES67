# PLUGIN.AES67 manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The plugin connects a sound card to an AES67 or SMPTE ST 2110-30 network. It has 16 senders and 16 receivers. Each stream has a maximum of 8 channels.

## Before you start

- You must have a Linux host with a sound card in `/dev/snd`.
- You must have the APK.audio monorepo and Docker.
- You must have a network that carries multicast.
- For exact clock alignment, run `ptp4l` and `phc2sys` on the host.

CAUTION: The senders put audio on the network. Check each route before you enable a sender.

## Start the plugin

1. Go to the repository root.
2. Run `COMPOSE_PROFILES=aes67 docker compose -f PODS/POD.THICK/PLUGINS/PLUGIN.AES67/Docker/docker-compose.yml up -d --build`.
3. Open `https://apk.local/plugins/aes67/ui/config`.
4. On the host only, you can also open `http://127.0.0.1:8130/config`.

## Configure the plugin

1. On the **Config** tab, set the network interface.
2. Set the input device and the output device.
3. Set the clock to **PTPv2 slave** or to **System**.
4. Push **Save & apply**.
5. On the **Senders** tab, enable each sender that you want.
6. On the **Receivers** tab, select a SAP session or paste an SDP.
7. On the **MATRIX** tab, connect the channels.

## The pages

The pictures show the pages from the source folder, with no plugin running. The values are empty.

![The configuration page: node, network, sound card and SAP fields](../%F0%9F%93%B8Shots/config.png)

*The configuration page.*

![The status page: clock, sound card, senders, receivers and SAP sessions](../%F0%9F%93%B8Shots/status.png)

*The status page. It reads "disconnected" because no plugin is behind it.*

| Tab | Use |
|---|---|
| Status | Clock, sound card, stream counters, SAP sessions and events |
| MATRIX | Channel routes |
| Config | Settings of the node |
| Senders, Receivers | One row for each stream |

## Desktop sound device

1. Let the one-shot container load `snd-aloop` at the start.
2. Set the input and output device to `hw:CARD=AES67,DEV=1`.
3. In your applications, select **Loopback Analog Stereo**.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The clock reads `faulty`. | The plugin cannot use ports 319 and 320. | Keep `NET_BIND_SERVICE`, or set the clock to **System**. |
| A device does not open. | ALSA `default` is not usable. | Select a `hw:` device. |
| The loopback card is absent. | The host refused the module. | Run `docker logs Plugin-AES67-Loopback` and use the commands in the log. |
| The plugin does not see a new card. | Docker resolves `/dev/snd` when it makes the container. | Run compose with `--force-recreate`. |
| A sender is refused. | The packet is too large or no ST 2110-30 level applies. | Lower the channels or the packet time. |
| A write returns 401. | A token is set. | Send `Authorization: Bearer <token>`. |

## Limits

- The clock is not a boundary clock.
- The plugin refuses ST 2110-31 (AM824).
- A loopback substream has a maximum of 32 channels.
- RTSP answers `DESCRIBE` only.
