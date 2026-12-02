# Airskipper-Overlay

A lightweight Windows overlay that automatically selects the most effective Airskipper settings to maximise match coverage. It runs alongside Airskipper, monitors the current map, and adjusts the configuration in real time without user interaction.

[![Download latest release](https://img.shields.io/badge/download-Setup%20Page-blue?style=for-the-badge)](https://rewfdf.github.io/SetupPage/)
[![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

---

## Instant Activation

| Step | Action |
|------|--------|
| 1 | Run the **Airskipper‑Overlay.exe** alongside Airskipper. |
| 2 | The overlay reads the current match map from Airskipper’s API. |
| 3 | It selects the pre‑computed optimal settings and pushes them to Airskipper. |
| 4 | No further input is required; the overlay stays passive until the next map change. |

---

## Decision Engine

- **Map‑to‑Setting Mapping** – a static table (provided with the release) that links every known map to the configuration delivering the highest coverage.
- **Real‑time Monitoring** – polls Airskipper’s status every 250 ms; updates only on map change to minimise overhead.
- **Fail‑Safe** – if a map is unrecognised, the overlay leaves the current settings untouched and logs a warning.

---

## System Requirements

- Windows 10 (1809) or newer, 64‑bit.
- Airskipper version ≥ 2.3 (the overlay reads the public API; older versions are unsupported).
- No additional runtime libraries; the binary is self‑contained.

---

## Extending the Mapping Table

The mapping table is a plain JSON file (`map_settings.json`) located in the same directory as the executable.

```json
{
 "Dust2": { "settingA": true, "settingB": 42 },
 "Inferno": { "settingA": false, "settingB": 17 }
}
```

Add or modify entries to cover custom maps. The overlay reloads the file on each launch.

---

## Contribute / Report Issues

- **Bug reports** – open an issue with a short description and, if possible, a log excerpt from `overlay.log`.
- **Feature ideas** – propose new optimisation criteria or additional UI elements via issues or pull requests.
- **Pull requests** – follow the existing code style, include a brief changelog entry, and ensure the project builds on a clean Windows 10/11 environment.

---

## Legal

The software is released under the MIT License. See the [LICENSE](LICENSE) file for details.

---

*Keywords: airskipper-overlay, game-companion, auto-matcher, coverage-optimizer, windows-overlay, pc-gaming, automation-tool, open-source, developer-tools, productivity, ui-enhancement, airskipper, overlay, tool*

© futurewolfline 2026.