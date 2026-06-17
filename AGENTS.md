# AGENTS.md

## Purpose

This repository is the operator workspace for managing a remote Raspberry Pi 3 as a minimal, headless Spotify Connect endpoint.

Target flow:

```text
Spotify app -> Raspberry Pi 3 -> original Allo BOSS DAC HAT -> amplifier
```

The local computer is not the Raspberry Pi. Run setup, validation, and troubleshooting commands on the remote Pi over SSH, not on this machine.

## Desired Outcome

* The Pi appears in Spotify as `BOSS DAC`.
* Spotify Connect works from devices on the same LAN.
* Audio plays through the original Allo BOSS DAC RCA outputs.
* The setup survives reboot.
* No Spotify credentials are stored on the Pi unless explicitly requested.

## Guardrails

* Treat the hardware as the original Allo BOSS DAC.
* Prefer a minimal Raspberry Pi OS Lite setup using ALSA and Raspotify/librespot.
* Avoid audio distributions, desktop environments, PulseAudio, PipeWire, web UIs, and unrelated media services.
* Do not install Pi-specific packages or change audio services on the local computer.
* Do not change hostname, SSH credentials, or network configuration unless needed.
* Keep remote changes minimal, reversible, and documented.
