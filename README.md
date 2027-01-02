# Sim2027 RC9 for Windows x64

**[Download Sim2027-Setup.exe](https://github.com/signific999/Sim2027-Content/releases/download/rc9-001/Sim2027-Setup.exe)** · [Release files and checksums](https://github.com/signific999/Sim2027-Content/releases/tag/rc9-001) · [Source](https://github.com/signific999/Sim2027/tree/v2027-rc.9) · [Visual tour](https://signific999.github.io/Sim2027/)

## RC9 highlights

Select **Cars and Trucks / Vesper GT** in Content Manager. The new rear-wheel-drive coupe adds 38.4 MiB. Try the Alpine Loop in Utah with Earth Starter. [Vesper GT guide](https://signific999.github.io/Sim2027/vesper.html)

- Natural temperature uses historical NOAA climate data. Try WasatchWeather and WasatchTemperature with the F-15D. WorldEditor supports airport surface overrides. Tire sounds respond to wet pavement, slush and snow.
- The F-14B, F-15D and F-16 automatically include the shared aircraft stores package. The P-51 and P-38 add failure scenarios. Select the P-51 for ExpertPilot.
- Updated Raceta, controller setup, Vehicle Editor store previews, WorldEditor, FlightLab and the simulator.

Existing users can close the simulator, open Sim2027-Content.exe, check for updates and choose Install / verify. Previous releases supply unchanged packages.

## RC8 highlights

Choose **Zurich and the Swiss Alps** in Content Manager (3.28 GiB download, 5.06 GiB installed). Restart and select Shared. Try `Run-Sim2027.cmd --earth-renderer shared --entry zurichfield` for an airport panorama. [Swiss starts, coverage and credits](https://github.com/signific999/Sim2027/blob/v2027-rc.9/manuals/user/Switzerland.md) | [Gallery](https://signific999.github.io/Sim2027/gallery.html#switzerland)

The F-14B, F-15D, F-16, P-38 and P-51 each include a practice range scenario. Hawaii adds revised streets and lighting. New vegetation adds ground cover and broadleaf trees. RC8 also updates lunar relief, the simulator, FlightLab and both editors.

Already installed? Close the simulator, open Sim2027-Content.exe, check for updates and select Install / verify. The manager retrieves unchanged packages from earlier releases.

## Drive Kestrel Scout independently

Choose **Cars and Trucks / Kestrel Scout 6x6** in Content Manager 2. The rover adds about 397 KiB to Earth Starter. No carrier or other vehicle is required. This is a separate choice from the larger Kestrel Expedition Rover.

- **Utah** — Open `scripts/launch/Run-Scout-Solo.cmd` or select Scout in Free exploration.
- **Titan** — Also select **Solar System / Surfaces** to add `scripts/launch/Run-Scout-Solo-Titan.cmd`.
- **Carrier operations** — Choose **Fictional / Raceta + Scout rover and cargo pods**. The manager includes Scout automatically and keeps the expedition and pod exchange shortcuts.

Already using Content Manager 1? Open `Sim2027-Content.exe` and check for updates. Allow the manager upgrade, then select Scout and click **Install / verify** for the new shortcuts. [Scout guide](https://signific999.github.io/Sim2027/scout.html).

## Content Manager 2

**Using an older installer without Content Manager?** Download the new setup once. Close the simulator and editors, choose the existing installation folder, confirm the selected packs and click **Install / verify**. This release keeps the RC7 simulator, world renderer, editors and assets. It adds a launcher check and installs `Sim2027-Content.exe` in that folder.

Open **Sim2027-Content.exe** to find new content, verify files or change update preferences. **Run-Sim2027.cmd** starts the simulator and checks in the background once a day by default. Launching the simulator executable directly skips the check. The manager can update itself automatically. Simulator and content downloads require your approval.

**Windows signature notice.** The two installers are signed with the project's self-signed certificate. Windows may report an untrusted publisher. Verify the downloaded setup against the SHA-256 below. You do not need to install the certificate or change Windows trust settings.

```text
fd1e577fdbb0d5b7d38bbc9cf7431b3a55c3e547230d657b49e17bea13fbdfb0  Sim2027-Setup.exe
```

[Manager guide and offline instructions](https://github.com/signific999/Sim2027/blob/v2027-rc.9/installer/ContentManager.md) · [Release files and checksums](https://github.com/signific999/Sim2027-Content/releases/tag/rc9-001)

## Raceta and Scout expedition

Select **Fictional / Raceta + Scout rover and cargo pods** in Setup. This one selection installs the updated Raceta, its Scout carrier configuration, the six-wheel Scout rover and both interchangeable cargo pods. Close the simulator and select your existing installation to upgrade. Reselect all installed options together, including tools.

| Start in `scripts/launch` | What to try |
| --- | --- |
| `Run-Scout-Earth.cmd` | Deploy the lift, roll Scout out and drive on Earth. |
| `Run-Cargo-Exchange.cmd` | Swap the standard freight pod for the loaded Scout pod. |
| `Run-Scout-Titan.cmd` | Add **Solar System / Surfaces** in the same install pass to explore the Titan dunes. |

Open **CARGO** with Ctrl+Shift+9. For a loaded rover, choose **DEPLOY**, wait for the ramp, then choose **ROLL OUT**. A scenario restart resets the exchange. [Deployment and recovery guide](https://github.com/signific999/Sim2027/blob/v2027-rc.7/manuals/developer/Scout.md).

RC7 also updates aircraft cockpits, lighting, both editors and hardware detection. Select F-14B, F-15D and F-16 together for FighterLights. The optional [Mercury surveys](https://github.com/signific999/Sim2027/blob/v2027-rc.7/manuals/developer/MercuryTerrain.md) add 182 MiB of downloads plus any missing Surfaces and Orbital Atlas files.

## Other highlights

**P-38 Lightning** adds a FlightGear twin-engine fighter with 18 liveries. Select **World War II / P-38 Lightning**. [Aircraft credits](https://github.com/signific999/Sim2027/blob/v2027-rc.6/licenses/P38/CREDITS.md) and [editable source](https://github.com/signific999/Sim2027-Content/releases/download/rc6-001/P38-Source.zip).

**Venus surveys** adds 332 MiB of radar imagery, stereo elevation and reconstructed terrain. Setup automatically includes Surfaces and Orbital Atlas. Run `scripts/launch/Run-Venus-Surface.cmd` or add Kestrel for `Run-Kestrel-Venus.cmd` at Venera 13. [Survey credits and coverage](https://github.com/signific999/Sim2027/blob/v2027-rc.6/licenses/Venus.md).

**Carrier and radar flights** bring new F-14B instruments and recorded approaches. Select F-14B, Truman and Hawaii together for `Replay-Truman-Recovery.cmd` in `scripts/launch`. Select F-14B and F-15D for RadarFlight.

Allow 42 GiB free for a full installation, with extra room for backups during upgrades.

**Titan terrain** - Select Solar System / Surfaces. Existing RC5.3 Surfaces installations need about 132 MiB. Choose Armored Car + EV together with Surfaces for three rover scripts, or choose Kestrel in Free exploration.

**Moon and Copernicus** - Select Scenery / Moon and Copernicus (4.47 GiB download, 7.94 GiB installed). Select Kestrel and Armored Car + EV with Moon for Copernicus. Select Explorer with Moon for LunarOrbit. [Credits](https://github.com/signific999/Sim2027/blob/v2027-rc.5.1/licenses/Moon.md)

**Mars and Jezero** - Select Scenery / Mars and Jezero (3.78 GiB download, 7.94 GiB installed). Select Kestrel with Mars to explore Meridian House in Jezero. Moon and Orbital Atlas are independent options. [Credits](https://github.com/signific999/Sim2027/blob/v2027-rc.5.2/licenses/Mars.md)

**Additional solar system surfaces** - Select Solar System / Surfaces to include the Orbital Atlas and 826 MiB of additional terrain. Explore Mercury, Venus, Io, Europa, Enceladus, Ganymede, Callisto, Mimas, Tethys, Dione and Rhea. On Titan, visit the Huygens channel, equatorial dunes and northern shore. [Titan credits](https://github.com/signific999/Sim2027/blob/v2027-rc.6/licenses/Titan.md) [Credits](https://github.com/signific999/Sim2027/blob/v2027-rc.5.3/licenses/SolarSurfaces.md)

**RC5 Orbital Atlas** — Select Solar System / Orbital Atlas for 16 orbital destinations. The 875 MiB download uses the RC4.3 simulator. Run scripts/launch/Run-Solar-System.cmd and use Page Up or Page Down to change targets. For offline installs include all ten orbit ZIPs from RC5. No vehicle is required. Surface terrain is separate.

**RC4.3** improves the Great Salt Lake shoreline and low-gravity rover suspension and includes ten additional manuals.

**VR switching** — Press **Ctrl+Tab** to switch between desktop and OpenXR during a session. The desktop mirror now runs independently of the headset. Close Sim2027 and select your existing installation to upgrade.

1. Download the signed installer. Compare its SHA-256 with SHA256SUMS.txt in the release. Allow 42 GiB free for a full installation. Earth Starter downloads about 5.48 GiB.
2. Close running Sim2027 applications. Keep the HTTPS source and choose a fresh folder or your existing Sim2027 installation. If updating installed editors, select the tools pack too.
3. Select **Scenery / Hawaii** for island detail. Select any combination of F-14B, F-15D and F-16 under **Modern Aircraft**, P-51 under **World War II**, or R44 under **Helicopters**. Choose **Marine / USS Harry S. Truman** to add the carrier. **Demo Vehicles** includes Trainer by default and offers Explorer, Fanjet, Helicopter, Jet, Pontoon and Roadster individually. Pontoon includes Deer Creek and Water scenarios.
4. Select **Install / verify**, then open Run-Sim2027.cmd. Choose **TomcatPacific** for a catapult start when both the F-14B and Truman are selected. Choose **TrumanPacific** to command the carrier in the Pacific without Hawaii or an F-14B. Use Free exploration and the Demo Vehicles filter for the sample vehicles.

## Kestrel 6x6 Expedition Rover

Choose **Cars and Trucks / Kestrel 6x6 Expedition Rover** in Setup. The original Sim2027 rover adds a 362 KiB download to Earth Starter. Open Free exploration on Earth and select Kestrel. The [rover guide](https://signific999.github.io/Sim2027/kestrel.html) includes controls and views from lunar and Martian locations that require separate scenery. 

## RC4 vehicles

Choose **Bavaria Sport** or **Armored Car + EV** under Cars and Trucks. Raceta is under Fictional. Use the RC4.2 installer even if you already have RC3. Select tools to update FlightLab and the editors. The armored car download includes both diesel and electric variants.

- Bavaria adds **Effects**, a Salt Lake damage and fire scenario.
- Check **Bavaria Sport, USS Harry S. Truman and Hawaii** together for **TrumanElevator**, a drive on the carrier deck off Oahu.

The Corvette is a preview only. Its model is not distributed.

## Flying in Hawaii

Select **Scenery / Hawaii** for a 1.25 GiB download (2.35 GiB installed). Choose Earth and an island entry such as Honolulu, Kahului, Kona, Hilo or Lihue. See [Flying the Hawaiian Islands](https://github.com/signific999/Sim2027/blob/main/manuals/user/Hawaii.md) for the full list.

For the four Tomcat carrier scenarios, check **Hawaii, USS Harry S. Truman and F-14B together**, including any of those packs already installed. Setup verifies existing files. Open **Truman** or **TrumanLaunch** off Oahu, or **MauiCarrier** or **MauiAirWing** north of Maui. MauiAirWing puts you on the second catapult with another Tomcat parked below deck.

The editors and FlightLab are optional. VehicleEditor and FlightLab use native .veh files. All five aircraft support FlightLab. The XML demos and the carrier cannot run its experiments. Additional detailed vehicles and regions shown in the tour are still in preparation.

## Upgrades and offline installation

Setup checks existing files and downloads only missing or recognized outdated packs. It backs up known RC2, RC3 and RC4 files beside the replacements as .bak files. User edits stop installation. Unchecking an option leaves installed files in place. Rerun setup to resume an interrupted download.

For an offline installation, use the rc9-001 catalog.xml. Collect the required ZIPs using each part's source URL and name, falling back to the catalog source when omitted. Keep the original filenames together in one folder. Many unchanged packages come from earlier releases. Point Setup at this folder.

For PowerShell, download the Content Manager CLI and run

    .\Sim2027-Setup-CLI.exe --install https://github.com/signific999/Sim2027-Content/releases/download/rc9-001 "$env:LOCALAPPDATA\Sim2027-Preview" vehicle-Raceta solar-terrain

Use `full` for all options or add `tools` to install the editors and FlightLab.

## Credits and sources

Bavaria Sport uses FANNC’s PolyDrive - FREE from the Unity Asset Store. Raceta and Armored Car use robingoh1983’s CGTrader models under the Royalty Free License (no AI). The compiled vehicle resources are for use in Sim2027 only. Do not extract, reuse or redistribute the art separately or use it for machine learning. Keep the credit files in licenses/ with the simulator. See [individual credits and terms](https://github.com/signific999/Sim2027/blob/main/FLIGHTGEAR.md#separate-vehicle-credits).

Hawaii includes modified Copernicus data, ESA WorldCover, USGS and USDA data, OpenStreetMap, Microsoft footprints and Maui County roof outlines. Keep licenses/Hawaii/CREDITS.md with the data. For simulation only. Unsuitable for navigation.

[Aircraft attribution and editable downloads](https://github.com/signific999/Sim2027/blob/main/FLIGHTGEAR.md) include FlightGear credits and the available source projects. See licenses/ in the installation for package-specific notices.

[Truman editable source](https://github.com/signific999/Sim2027-Content/releases/download/rc6-001/Truman-Source.zip) includes the original project inputs, editable bridge, export scripts, notices and GPL v2. See licenses/Truman after installing. Keep all notices including Earth-Credits.md, NOTICE.txt, airports/NOTICE.md, catalog/NOTICE.md, THIRD_PARTY.md and licenses/. Includes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), with derived databases under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
