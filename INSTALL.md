# Installation Guide

Synapse Kits plugins are available for Windows and macOS in VST3, AU (macOS only; except Compressor and Limiter which are VST3/CLAP only), and CLAP formats. No iLok or license key is required.

## Default Plugin Installation Paths

### Windows
- **VST3:** `C:\Program Files\Common Files\VST3\`
- **CLAP:** `C:\Program Files\Common Files\CLAP\`

### macOS
- **VST3 (System):** `/Library/Audio/Plug-Ins/VST3/`
- **VST3 (User):** `~/Library/Audio/Plug-Ins/VST3/`
- **AU (System):** `/Library/Audio/Plug-Ins/Components/`
- **AU (User):** `~/Library/Audio/Plug-Ins/Components/`
- **CLAP (System):** `/Library/Audio/Plug-Ins/CLAP/`
- **CLAP (User):** `~/Library/Audio/Plug-Ins/CLAP/`

## DAW Rescanning Notes

- **FL Studio:** Open `Options > Manage plugins` and click **Find installed plugins** (enable "Rescan previously verified plugins" if updating an existing plugin).
- **Ableton Live:** Open `Settings/Preferences > Plug-Ins`, confirm **Use VST3 Plug-In System Folders** (and **Use Audio Units** on macOS) is enabled, and click **Rescan**.
- **Logic Pro (macOS):** Logic Pro uses AU (`.component`) plugins. Open `Logic Pro > Settings > Plug-In Manager` and click **Reset & Rescan Selection** if a new plugin does not appear.
- **Reaper:** Open `Options > Preferences > Plug-ins > VST` (or `CLAP` / `AU`) and click **Re-scan > Clear cache and re-scan**.
- **Bitwig Studio:** Open `Settings > Locations > Plug-in Locations` and click **Rescan** or verify the VST3/CLAP system folders are listed.

## Troubleshooting

- **Plugin not appearing in DAW:** Verify the plugin file was placed in the standard system folder listed above, then run a full plugin rescan in your DAW.
- **macOS security prompt ("cannot be opened because the developer cannot be verified"):** Right-click the plugin or installer if prompted, or allow it in `System Settings > Privacy & Security` and restart your DAW.
- **Compressor / Limiter on Logic Pro:** SynapseKits Compressor and SynapseKits Limiter are currently VST3 and CLAP only (no AU version).
- **Need help?** Open an issue in this repository or email `cam@synapsekits.com`.
