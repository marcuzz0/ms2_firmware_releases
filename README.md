# MS2 Firmware Releases

Binari firmware per dispositivo MS2 GNSS RTK (ESP32 + ZED-F9P).

## Update OTA

Il dispositivo scarica direttamente da questo repo via menu OTA (modalità WIFI-only):

```
+++  → menu  →  [u] OTA update
```

- `[Y]` Latest release (auto-discover via `/releases/latest/download/firmware.bin`)
- `[l]` Lista release (sceglie versione specifica via API GitHub)
- `[u]` URL custom

## Asset naming

Ogni release deve avere un asset chiamato esattamente **`firmware.bin`**.

## Versioning

`vX.Y.Z` semver. Latest = quella con timestamp `published_at` più recente.
