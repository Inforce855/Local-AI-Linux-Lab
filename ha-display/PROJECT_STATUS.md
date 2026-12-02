# HA Display — project status

**Last updated:** 2 December 2026  
**Status:** Working network-image display proof of concept; replacement designer not started.

## Objective

Create a local, device-independent graphical display designer with Home Assistant as a data provider. Avoid recompiling ESP32 firmware for layout changes. Longer term, investigate replacing Google Home displays and speakers with locally controlled smart-home interfaces, voice assistants and audio endpoints. Audio/voice are separate future work, not requirements of the initial display implementation.

## COMPLETED — observed on 1–2 December 2026

- Original LilyGo T5 4.7-inch E-Paper (not S3), ESP32-D0WD-V3, 16 MB flash, PSRAM configured quad at 40 MHz, 960 × 540, 16 grey levels. Factory flash backed up locally; not distributed.
- Home Assistant 2026.11.3; ESPHome 2026.11.2 at latest recorded build. External driver [esphome-lilygo-t5-47](https://github.com/sujal/esphome-lilygo-t5-47), main branch, EPDiy. Exact upstream commit not recorded.
- Native ESP-IDF toolchain with Arduino framework, encrypted API/OTA and wireless installation worked.
- Earlier native-rendering firmware verified three active-low buttons: GPIO35 previous, GPIO34 home, GPIO39 next; 30 ms debounce. GPIO0 did not register in that test. Leftmost button is hardware reset. These buttons are not included in the current PNG test firmware.
- ESPHome Designer generated a usable three-page layout but its save/edit/deployment workflow was cumbersome and required firmware generation; superseded for this use case.
- [hass-eink-dashboard](https://github.com/cryptomilk/hass-eink-dashboard) installed through HA Marketplace; custom profile 960 × 540 landscape, 16 greyscale, 235 PPI, 60-second refresh.
- Dashboard editor added using Lovelace card type custom:eink-dashboard-card. Heading with Jinja time, weather forecast and live temperature sensor rendered correctly.
- ESP32 fetched server PNG over Wi-Fi using homeassistant.local, decoded it and displayed it. Initially white-on-black; per-pixel inversion (255 minus red channel of grayscale image) corrected it, confirmed black-on-white.
- **Key milestone:** user changed dashboard layout and saved; physical screen changed automatically without uploading firmware.
- Approximate boot time observed: 17 seconds; full refresh earlier approximately 2.1 seconds. Neither is a controlled benchmark.
- Firmware source: [lilygo-epaper.yaml](lilygo-epaper.yaml), reconstructed from the successful configuration in the conversation, not independently extracted from the installed device. Private image URL moved to a secret. No binary archived.

## Reproduction

Install the HA integration, add a custom display and create a dashboard with the card:

```yaml
views:
  - title: E-Ink Designer
    cards:
      - type: custom:eink-dashboard-card
```

Add widgets, save and select Show rendered image. If Copy image URL fails, right-click the rendered image, open image in new tab and copy the address. Remove the transient _t query parameter. The upstream documented endpoint is http://<ha-host>:8123/api/eink_dashboard/<entry-id>/image.png and does not require authentication. Keep it on a trusted LAN; do not expose private sensor or camera imagery to the public internet.

Set these local ESPHome secrets (placeholders only; do not commit actual values):

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
lilygo_epaper__encryption_key: "YOUR_EXISTING_API_KEY"
eink_dashboard_image_url: "http://YOUR_HA_HOST:8123/api/eink_dashboard/YOUR_ENTRY_ID/image.png"
```

Use the reference YAML in Device Builder, validate and install wirelessly on a compatible already-configured device. Check existing secret names before installation. Plain HTTP is used on the trusted LAN for this proof of concept; TLS verification is disabled in the reference config, not a recommended setting for remote HTTPS. No generic clean-install or additional board compatibility is claimed.

## Findings and limitations

| Observed | Implication / proposed improvement |
| --- | --- |
| Narrow vertically stacked editor; preview scrolls out of sight while editing properties | Desktop canvas with persistent preview and side property panel |
| Heading font-size input capped at 72 | Independent font size with larger permitted values |
| Corner resizing can enlarge text beyond 72, but widget bounds can exceed the display | Separate font scaling from box dimensions |
| Negative X/Y not accepted | Flexible positioning and clipping |
| Left/right alignment only in tested controls; large apparent padding | Centre alignment and adjustable/zero padding |
| SVG preview shows raw Jinja clock template; rendered PNG shows actual time | Preview resolved data faithfully |
| Tile can hide icon/value but not name in tested controls | Optional labels, directly selected entities, value-only widgets |
| Heading can display sensor values via Jinja but requires code knowledge | Graphical entity selection and dedicated date/time widgets |
| Copy image URL did not update clipboard over HTTP | Inferred secure-context Clipboard API issue; actual implementation cause not verified |
| Old top-level online_image configuration warns of removal in ESPHome 2027.1.0 | Reference uses image: / platform: online_image |
| External driver logs uint32_t with %d; compiler warns | Non-blocking diagnostic warning; portable upstream fix uses PRIu32; no driver patch made |

## Proposed application — not implemented

- Full-width desktop layout: widget palette, scalable canvas and persistent properties panel.
- Save, duplicate, import/export designs; separate device and design profiles; publish without firmware changes.
- Data-source picker (HA entities, clock/date, images, camera snapshots; other sources later). No code required for routine widgets.
- Independent font sizes, font family, alignment, padding, position, dimensions, layers, snapping.
- Native-resolution PNG output with per-device colour depth, orientation and dithering.
- Hardware-agnostic network image client wherever supported; hardware-specific drivers, pixel mapping, memory, refresh, buttons and power management.
- Investigate existing hass-eink-dashboard API/renderer before choosing reuse or replacement. No architecture or technology stack committed.
- Candidate hardware owned: LilyGo reference device, M5Stack Core E-Ink (exact model/resolution to verify), 128 × 64 OLED modules (controller to verify). Only LilyGo tested.
- Future multiple pages, button navigation, HA event-driven camera snapshot override and restoration of previous page.
- Future local Google Home replacement: HA control, local voice pipeline/wake word, microphone/speaker endpoints, TTS, timers, media playback and display feedback. Prefer existing HA capabilities where suitable. E-paper cannot replace fast video or interactive touch without suitable hardware. Do not assume existing Google devices can be reflashed or reused.

## REMAINING

- Measure clock refresh lag and synchronise HA rendering and client refresh to minute boundaries; current independent 60-second intervals are not proven aligned.
- Confirm behaviour on failed download, caching, recovery and continuous operation.
- Restore previously tested buttons for page selection without breaking the PNG baseline.
- Battery/deep-sleep optimisation after USB-powered operation; sleeping Wi-Fi client cannot receive an immediate network event without a suitable wake mechanism.
- Evaluate designer/renderer options and additional hardware only when development is authorised.

## NEXT ACTION

Preserve the working firmware and existing HA integration. When resuming, establish the actual installed YAML and current state, then review the renderer API and decide the minimal graphical-designer prototype. Do not start a new repository, rewrite working firmware, or expand into voice/audio implementation yet.

## References

- [ESPHome online images](https://esphome.io/components/image/online_image/)
- [HA E-Ink Dashboard](https://github.com/cryptomilk/hass-eink-dashboard)
- [LilyGo external display driver](https://github.com/sujal/esphome-lilygo-t5-47)
