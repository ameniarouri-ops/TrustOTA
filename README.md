# TrustOTA — Secure OTA Update Project

[![Firmware build](https://github.com/ameniarouri-ops/TrustOTA/actions/workflows/ci.yml/badge.svg)](https://github.com/ameniarouri-ops/TrustOTA/actions/workflows/ci.yml)

TrustOTA is an embedded-systems project focused on authenticated firmware updates for ESP8266/ESP32-class devices. The intended design uses signed firmware releases and a backend that verifies update metadata before a device accepts an update.

## Current public repository contents

The current `main` branch contains only an early ESP8266 PlatformIO firmware scaffold under `firmware/trustota-firmware/`.

- Target environment: NodeMCU v2 / ESP8266.
- Framework: Arduino.
- Current firmware source: basic Wi-Fi connection and serial diagnostics.
- `secrets.example.h`: placeholder Wi-Fi credentials only.

**Important status clarification:** the code currently committed here does not yet implement OTA downloading, signature verification, firmware authenticity checks, rollback protection or a complete update flow. The PlatformIO dependency list includes ArduinoJson and libsodium, but their presence alone does not mean those security features are implemented.

The FastAPI backend, Ed25519 release-signing workflow and signed release artefacts used in local development are not included in this repository at present.

## Build the current scaffold

Install PlatformIO, then from `firmware/trustota-firmware/` run:

```bash
pio run
```

Before uploading, copy `firmware/trustota-firmware/src/secrets.example.h` to `firmware/trustota-firmware/src/secrets.h` and replace the placeholders with local Wi-Fi credentials. Do not commit real credentials.

## Work needed before presenting this as a complete secure OTA system

- Add the actual OTA client and update-state handling.
- Add cryptographic signature verification on the device.
- Publish the backend source and document its API.
- Include a reproducible signing and release process without exposing private keys.
- Add tests for valid signatures, invalid signatures, tampered firmware and interrupted updates.
- Document and verify the complete device-to-backend update flow.

Until those components are committed and tested together, describe this public repository as an early firmware scaffold for TrustOTA—not as a complete, verified secure OTA implementation.
