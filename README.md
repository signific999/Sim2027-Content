# Sim2027 Earth Starter

[Download the Windows x64 installer](https://github.com/signific999/Sim2027-Content/releases/download/earth-001/Sim2027-Setup-Plus.exe) · [Release files and checksums](https://github.com/signific999/Sim2027-Content/releases/tag/earth-001) · [Simulator source](https://github.com/signific999/Sim2027) · [Visual tour](https://signific999.github.io/Sim2027/)

Earth Starter includes the RC2 simulator, global Earth terrain, Utah detail and the Trainer. The tour shows additional vehicles and regions still being prepared for distribution.

1. Download Sim2027-Setup-Plus.exe. The installer is unsigned. Check its SHA-256 against SHA256SUMS-Plus.txt in the release.
2. Leave the HTTPS source unchanged. Choose a fresh writable installation folder with at least 11 GiB free. The download totals 5.48 GiB across 17 base archives. Setup removes each cached ZIP after installation.
3. Select **Install / verify**. Setup checks the archives and installed files and chooses an initial graphics preset for your hardware.
4. Open Run-Sim2027.cmd in the destination folder.

To resume an interrupted installation, run setup again with the same destination. If an existing file differs, setup stops and preserves it. Back up your work before moving files or choose a new folder.

## Optional packs

**[Download Sim2027-Setup-Plus.exe](https://github.com/signific999/Sim2027-Content/releases/download/earth-001/Sim2027-Setup-Plus.exe)** for Windows x64. This unsigned installer includes Earth Starter and lets you choose Explorer, Fanjet, Helicopter, Jet, Pontoon, Roadster and the tools pack. Pontoon adds Deer Creek and Water scenarios. The tools pack includes WorldEditor, VehicleEditor and FlightLab. VehicleEditor and FlightLab work with native .veh definitions supplied separately. The sample XML vehicles cannot run FlightLab experiments.

Already installed Earth Starter? Choose the same destination. Setup verifies existing files and fetches only missing packs. Deselecting a pack leaves installed files in place. The original installer remains available for Starter alone. Check SHA256SUMS-Plus.txt for the additional files and SHA256SUMS.txt for Starter archives.

## Offline and command-line installation

For offline use, save the 16 core ZIPs and one runtime ZIP together with their original names. For all extras add the tools, scenarios and six vehicle ZIPs. Select that folder in the first Browse field. Allow another 5.48 GiB if storing the ZIPs on the installation drive. GitHub's automatic source archives do not include the simulator or these packs.

For command-line installation, download Sim2027-Setup-Plus-CLI.exe and run this from its directory in PowerShell.

    .\Sim2027-Setup-Plus-CLI.exe --install https://github.com/signific999/Sim2027-Content/releases/download/earth-001 "$env:LOCALAPPDATA\Sim2027-Preview" full

## Credits

Keep the notices with the installed files. See Earth-Credits.md, NOTICE.txt, airports/NOTICE.md, catalog/NOTICE.md, THIRD_PARTY.md and licenses/ for individual terms. The simulator source license does not cover all content. Includes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), with derived databases under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Omit full for Starter only, or replace it with one or more of tools, vehicle-Explorer, vehicle-Fanjet, vehicle-Helicopter, vehicle-Jet, vehicle-Pontoon and vehicle-Roadster.
