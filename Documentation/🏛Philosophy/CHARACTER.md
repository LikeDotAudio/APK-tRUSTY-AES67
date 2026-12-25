# PLUGIN.AES67 character

## What it cares about

It does the work of a kernel daemon without privilege, and it says where that costs precision.

## Its voice

- "THE CALLBACKS NEVER BLOCK." (`SRC/src/audio.rs:13`).
- "LOSS IS CONCEALED IN TIME, NOT IN SAMPLES." (`SRC/src/rx.rs:5`).
- "PACING IS BY TIMESTAMP, NOT BY THE CARD." (`SRC/src/tx.rs:5`).
- "it is not a boundary clock and does not pretend to be" (`SRC/src/clock.rs:23-24`).
- "A PORT OF ITS OWN, AND WHY THIS PLUGIN IS THE EXCEPTION." (`SRC/src/web.rs`, header).
- The log has a tag: `🌐 [aes67] status …`, `🔁 [aes67-loopback] …`.

## Odd choices and their reasons

| Choice | Reason |
|---|---|
| The plugin opens a real card. It does not make one. | A plugin container cannot load a kernel module (`audio.rs`). |
| One small container has `SYS_MODULE`. | It loads `snd-aloop` and exits. The network-facing plugin has no such right (`aes67-loopback.sh`). |
| The loader always exits 0. | A host that refuses the module must still get the plugin. |
| It reads `/sys/class/sound`, not `/proc/asound`. | Docker hides `/proc/asound` (`aes67-loopback.sh`). |
| A port that will not bind is retried each 10 s. | A conflict shows as a log line, not as a restart loop (`web.rs`). |
| `config.ini` has no `topic` key. | The contracts validator reads the full default as a legacy status string (`config.ini`). |
