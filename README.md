# Sim2027 RC3 for Windows x64

**[Download Sim2027-Setup.exe](https://github.com/signific999/Sim2027-Content/releases/download/aircraft-001/Sim2027-Setup.exe)** · [Release files and checksums](https://github.com/signific999/Sim2027-Content/releases/tag/aircraft-001) · [Source](https://github.com/signific999/Sim2027/tree/v2027-rc.3) · [Visual tour](https://signific999.github.io/Sim2027/)

1. Download the unsigned installer. Compare its SHA-256 with SHA256SUMS.txt in the release. Allow 12 GiB for a fresh installation. Earth Starter downloads about 5.48 GiB.
2. Close running Sim2027 applications. Keep the HTTPS source and choose a fresh folder or your existing RC2 or RC3 installation. If updating installed editors, select the tools pack too.
3. Select any combination of F-14B, F-15D and F-16 under **Modern Aircraft**, P-51 under **World War II**, or R44 under **Helicopters**. Choose **Marine / USS Harry S. Truman** to add the carrier. **Demo Vehicles** includes Trainer by default and offers Explorer, Fanjet, Helicopter, Jet, Pontoon and Roadster individually. Pontoon includes Deer Creek and Water scenarios.
4. Select **Install / verify**, then open Run-Sim2027.cmd. Choose **TomcatPacific** for a catapult start when both the F-14B and Truman are selected. Choose **TrumanPacific** to command the carrier in the Pacific without Hawaii or an F-14B. Use Free exploration and the Demo Vehicles filter for the sample vehicles.

The editors and FlightLab are optional. VehicleEditor and FlightLab use native .veh files. All five aircraft support FlightLab. The XML demos and the carrier cannot run its experiments. Additional detailed vehicles and regions shown in the tour are still in preparation.

## Upgrades and offline installation

Setup checks existing files and downloads only missing or recognized outdated packs. It backs up known RC2 files beside the replacements as .bak files. User edits stop installation. Unchecking an option leaves installed files in place. Rerun setup to resume an interrupted download.

For offline use, save the 16 core ZIPs from [Earth Starter](https://github.com/signific999/Sim2027-Content/releases/tag/earth-001) and the runtime ZIP from [RC3](https://github.com/signific999/Sim2027-Content/releases/tag/earth-002) in one folder. Add RC3 tools and vehicle-Truman archives if desired. Demo vehicle ZIPs and the Pontoon scenarios ZIP come from Earth Starter. Get the aircraft and scenario ZIPs from the [aircraft release](https://github.com/signific999/Sim2027-Content/releases/tag/aircraft-001). For offline installation of every option, use all five aircraft ZIPs and all five new scenario ZIPs. The separate -Source.zip archives are for editing only. Keep names intact. Browse to the folder in setup. The catalog lists each file and digest.

For PowerShell, download the CLI from the aircraft release and run

    .\Sim2027-Setup-CLI.exe --install https://github.com/signific999/Sim2027-Content/releases/download/aircraft-001 "$env:LOCALAPPDATA\Sim2027-Preview" vehicle-Truman vehicle-F14B

Omit both vehicle IDs for Starter alone. Use full for every available option, or specify tools and individual vehicle IDs such as vehicle-F14B, vehicle-F15D, vehicle-F16, vehicle-P51 and vehicle-R44.

## Credits and sources

[Aircraft attribution and editable downloads](https://github.com/signific999/Sim2027/blob/main/FLIGHTGEAR.md) include FlightGear credits and the available source projects. See licenses/ in the installation for package-specific notices.

[Truman editable source](https://github.com/signific999/Sim2027-Content/releases/download/earth-002/Truman-Source.zip) includes the original project inputs, editable bridge, export scripts, notices and GPL v2. See licenses/Truman after installing. Keep all notices including Earth-Credits.md, NOTICE.txt, airports/NOTICE.md, catalog/NOTICE.md, THIRD_PARTY.md and licenses/. Includes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), with derived databases under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
