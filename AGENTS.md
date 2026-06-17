# AGENTS.md

## Purpose

This repository is the operator workspace for managing a remote Raspberry Pi as a minimal, headless Spotify Connect endpoint.

Target flow:

```text
Spotify app -> Raspberry Pi -> Allo BOSS DAC -> amplifier
```

The local computer is not the Raspberry Pi. Run setup, validation, and troubleshooting commands on the remote Pi over SSH, not on this machine.

## Desired Outcome

* The Pi appears in Spotify as `BOSS DAC`.
* Spotify Connect works from devices on the same LAN.
* Audio plays through the Allo BOSS DAC RCA outputs.
* The setup survives reboot.
* Spotify credentials are not stored on the Pi unless explicitly requested.

## Guardrails

* Treat the hardware as the original Allo BOSS DAC.
* Use a minimal Raspberry Pi OS Lite setup with ALSA and Raspotify/librespot.
* Avoid desktop environments, audio distributions, PulseAudio, PipeWire, web UIs, and unrelated media services.
* Do not change audio services or install unrelated packages on the local computer.
* Only change hostname, SSH credentials, or network settings if they are required for the setup to work.
* Keep remote changes minimal, reversible, and documented in the repository.
* Prefer configuration changes that can be reverted from the Pi without needing a full reinstall.
