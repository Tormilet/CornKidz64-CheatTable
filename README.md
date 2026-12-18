# Corn Kidz 64 Cheat Table

Unofficial community project for local single-player experimentation. AI-assisted development. **Public version 1.0.0: maintainer-tested original v0.9.2 table, unchanged. The internal version label remains v0.9.2.**

The actual table is readable XML with embedded Lua. No trainer executable is distributed. See [security review](docs/SECURITY_AUDIT.md) and [test status](docs/TEST_REPORT.md).

## Usage
Back up your save, start the Windows x64 game, load a save, open the CT in Cheat Engine from its official distribution, inspect scripts, and activate the root entry. Enable only needed features. Disable them before closing the game or switching processes. Do not use alongside other memory patches. If restoration fails, restart the game without saving.

## Features
God Mode (HP refill and limited hurt timer protection); Infinite Oxygen; Infinite Air Jumps (normal jump path); Jump Impulse Multiplier (0.5–3x); XP (0–360); unspent Void Screws (0–11); Health Caps (0–5); Level (1–6); deaths (0–99999); Freeze Game Time; Edit Game Time (HH:MM:SS). Counter edits do not mark individual pickups collected. XP and level are coupled. God Mode is not guaranteed to prevent scripted deaths.

## Verify the download
Compare `Get-FileHash .\CornKidz64_Enhanced_v0.9.2.CT -Algorithm SHA256` in PowerShell with SHA256SUMS.txt. A hash identifies bytes, not safety. Review the XML before executing. No antivirus exclusions are required by the table itself.

Compatibility with the current game and Cheat Engine is not independently established in this review. No affiliation with the developer or Valve. License pending author/provenance confirmation; public source visibility alone is not an open-source license.

## Download
[Download the CT file](https://raw.githubusercontent.com/Tormilet/CornKidz64-CheatTable/main/CornKidz64_Enhanced_v0.9.2.CT). The maintainer reports prior gameplay testing and approves publication. Independent runtime verification and VirusTotal scanning remain pending. See the security review for known limitations.
