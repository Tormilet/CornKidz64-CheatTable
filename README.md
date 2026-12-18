# Corn Kidz 64 Cheat Table

**AI disclosure: This project was developed with extensive use of artificial intelligence, including code generation, technical analysis, debugging and documentation. The maintainer has tested the table in-game and takes responsibility for its publication.**

[![VirusTotal: 0/60 detections](https://img.shields.io/badge/VirusTotal-0%2F60%20detections-brightgreen?logo=virustotal)](https://www.virustotal.com/gui/file/7868f9d537cc22fb6ca4ef89926b7e212646099d54f6511842da9126eb908a33)

Unofficial community project for local single-player experimentation. **First public version v0.9.2: maintainer-tested table, unchanged.**

The actual table is readable XML with embedded Lua. No trainer executable is distributed. See [security review](docs/SECURITY_AUDIT.md) and [test status](docs/TEST_REPORT.md).

## Usage
Back up your save, start the Windows x64 game, load a save, open the CT in Cheat Engine from its official distribution, inspect scripts, and activate the root entry. Enable only needed features. Disable them before closing the game or switching processes. Do not use alongside other memory patches. If restoration fails, restart the game without saving.

## Features

The following groups and entries match the names and order displayed in Cheat Engine.

### Player
- **God Mode (Infinite Health)** — Refills health and provides limited damage protection.
- **Infinite Oxygen** — Maintains the player's oxygen supply.

### Movement
- **Infinite Air Jumps** — Allows repeated jumps in mid-air through the normal jump path.
- **Jump Impulse Multiplier (0.5x - 3x)** — Adjusts the strength of the jump impulse.

### Collectibles & Upgrades
- **Edit XP (0-360)** — Changes the experience counter.
- **Edit Void Screws (0-11)** — Changes the number of unspent Void Screws.
- **Edit Health Caps (0-5)** — Changes the Health Caps counter.

### Progress & Statistics
- **Edit Level (1-6)** — Sets the player level and adjusts XP accordingly.
- **Edit Total Deaths (0-99999)** — Changes the recorded death count.

### Play Time
- **Freeze Game Time** — Stops the accumulated playtime counter.
- **Edit Game Time (HH:MM:SS)** — Sets the accumulated playtime.

> **Note:** Counter edits do not mark individual collectibles as collected. XP and level are coupled. God Mode is not guaranteed to prevent scripted deaths.

## Verify the download
Compare `Get-FileHash .\CornKidz64_Enhanced_v0.9.2.CT -Algorithm SHA256` in PowerShell with SHA256SUMS.txt. A hash identifies bytes, not safety. Review the XML before executing. No antivirus exclusions are required by the table itself.

Compatibility with the current game and Cheat Engine is not independently established in this review. No affiliation with the developer or Valve. License pending author/provenance confirmation; public source visibility alone is not an open-source license.

## Releases

[![GitHub release](https://img.shields.io/github/v/release/Tormilet/CornKidz64-CheatTable?label=Latest%20release)](https://github.com/Tormilet/CornKidz64-CheatTable/releases/latest)

Visit the [latest release](https://github.com/Tormilet/CornKidz64-CheatTable/releases/latest) for the ready-to-use `.CT` file, SHA-256 checksum and release notes. Previous versions are available in the [release history](https://github.com/Tormilet/CornKidz64-CheatTable/releases).

The maintainer reports prior gameplay testing and approves publication. Independent runtime verification remains pending. See the security review for known limitations.

## VirusTotal report
[View the report for the published SHA-256](https://www.virustotal.com/gui/file/7868f9d537cc22fb6ca4ef89926b7e212646099d54f6511842da9126eb908a33). The maintainer-provided screenshot dated December 18, 2026 shows 0/60 detections for the matching SHA-256. The live report was not independently retrieved. Antivirus results do not guarantee safety.
