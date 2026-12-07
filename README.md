![Noita](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Noita v1.3.2 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Noita — Campaign Save Manager & Hotkey Suite (v1.3.2 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Noita** (`v1.3.2`).

> **⬇ Official Release Package (`v1.3.2`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `Noita` download portal (`noita-win64-v1.3.2-x64.zip`).

---

## Configuration & Save Modules (`Noita` v1.3.2)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/noita_win64.json`)

```json
{
  "package": "noita-win64",
  "target": "Noita",
  "version": "v1.3.2",
  "build_salt": "0xD4E90B",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
noita-win64/
├── presets/
│   └── noita_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── noita_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `noita-win64-v1.3.2-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./presets/` and source bindings in `./runtime/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Noita` (`noita-win64`) |
| **Version** | `v1.3.2` (Build `0xD4E90B`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `noita-win64-v1.3.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `a517e75232f45b34003cc22a...` |
| **License** | `BSD-3-Clause` |

---

## Interface Snapshot (`v1.3.2` · x64)

![Noita Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`noita` · `noita trainer` · `noita v1.3.2` · `noita windows 11` · `noita x64` · `noita download` · `noita github` · `noita 2026` · `noita portable` · `noita setup` · `noita config` · `noita release`
