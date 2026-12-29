# Sim2027 Earth Starter

[Download the Windows x64 installer](https://github.com/signific999/Sim2027-Content/releases/download/earth-001/Sim2027-Setup.exe) · [Release files and checksums](https://github.com/signific999/Sim2027-Content/releases/tag/earth-001) · [Simulator source](https://github.com/signific999/Sim2027) · [Visual tour](https://signific999.github.io/Sim2027/)

Earth Starter includes the RC2 simulator, global Earth terrain, Utah detail and the Trainer. The tour shows additional vehicles and regions still being prepared for distribution.

1. Download Sim2027-Setup.exe. The installer is unsigned. Check its SHA-256 against SHA256SUMS.txt in the release.
2. Leave the HTTPS source unchanged. Choose a fresh writable installation folder with at least 11 GiB free. The download totals 5.48 GiB across 17 archives. Setup removes each cached ZIP after installation.
3. Select **Install / verify**. Setup checks the archives and installed files and chooses an initial graphics preset for your hardware.
4. Open Run-Sim2027.cmd in the destination folder.

To resume an interrupted installation, run setup again with the same destination. If an existing file differs, setup stops and preserves it. Back up your work before moving files or choose a new folder.

## Offline and command-line installation

For offline use, save the 16 core ZIPs and one runtime ZIP together with their original names. Select that folder in the first Browse field. Allow another 5.48 GiB if storing the ZIPs on the installation drive. GitHub's automatic source archives do not include the simulator or these packs.

For command-line installation, download Sim2027-Setup-CLI.exe and run this from its directory in PowerShell.

    .\Sim2027-Setup-CLI.exe --install https://github.com/signific999/Sim2027-Content/releases/download/earth-001 "$env:LOCALAPPDATA\Sim2027-Preview"

## Credits

Keep the notices with the installed files. See Earth-Credits.md, NOTICE.txt, airports/NOTICE.md, catalog/NOTICE.md, THIRD_PARTY.md and licenses/ for individual terms. The simulator source license does not cover all content. Includes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), with derived databases under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
