# Sim2027 RC5.4 for Windows x64

**[Download Sim2027-Setup.exe](https://github.com/signific999/Sim2027-Content/releases/download/titan-001/Sim2027-Setup.exe)** · [Release files and checksums](https://github.com/signific999/Sim2027-Content/releases/tag/titan-001) · [Source](https://github.com/signific999/Sim2027/tree/v2027-rc.5.4) · [Visual tour](https://signific999.github.io/Sim2027/)

**Titan terrain** - Select Solar System / Surfaces. Existing RC5.3 Surfaces installations need about 132 MiB. Choose Armored Car + EV together with Surfaces for three rover scripts, or choose Kestrel in Free exploration.

**Moon and Copernicus** - Select Scenery / Moon and Copernicus (4.47 GiB download, 7.94 GiB installed). Select Kestrel and Armored Car + EV with Moon for Copernicus. Select Explorer with Moon for LunarOrbit. [Credits](https://github.com/signific999/Sim2027/blob/v2027-rc.5.1/licenses/Moon.md)

**Mars and Jezero** - Select Scenery / Mars and Jezero (3.78 GiB download, 7.94 GiB installed). Select Kestrel with Mars to explore Meridian House in Jezero. Moon and Orbital Atlas are independent options. [Credits](https://github.com/signific999/Sim2027/blob/v2027-rc.5.2/licenses/Mars.md)

**Additional solar system surfaces** - Select Solar System / Surfaces to include the Orbital Atlas and 826 MiB of additional terrain. Explore Mercury, Venus, Io, Europa, Enceladus, Ganymede, Callisto, Mimas, Tethys, Dione and Rhea. On Titan, visit the Huygens channel, equatorial dunes and northern shore. [Titan credits](https://github.com/signific999/Sim2027/blob/v2027-rc.5.4/licenses/Titan.md) [Credits](https://github.com/signific999/Sim2027/blob/v2027-rc.5.3/licenses/SolarSurfaces.md)

**RC5 Orbital Atlas** — Select Solar System / Orbital Atlas for 16 orbital destinations. The 875 MiB download uses the RC4.3 simulator. Run scripts/launch/Run-Solar-System.cmd and use Page Up or Page Down to change targets. For offline installs include all ten orbit ZIPs from RC5. No vehicle is required. Surface terrain is separate.

**RC4.3** improves the Great Salt Lake shoreline and low-gravity rover suspension and includes ten additional manuals.

**VR switching** — Press **Ctrl+Tab** to switch between desktop and OpenXR during a session. The desktop mirror now runs independently of the headset. Close Sim2027 and select your existing installation to upgrade.

1. Download the unsigned installer. Compare its SHA-256 with SHA256SUMS.txt in the release. Allow 34 GiB free for a full installation. Earth Starter downloads about 5.48 GiB.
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

Select **Scenery / Hawaii** for a 1.20 GiB download (2.31 GiB installed). Choose Earth and an island entry such as Honolulu, Kahului, Kona, Hilo or Lihue. See [Flying the Hawaiian Islands](https://github.com/signific999/Sim2027/blob/main/manuals/user/Hawaii.md) for the full list.

For the four Tomcat carrier scenarios, check **Hawaii, USS Harry S. Truman and F-14B together**, including any of those packs already installed. Setup verifies existing files. Open **Truman** or **TrumanLaunch** off Oahu, or **MauiCarrier** or **MauiAirWing** north of Maui. MauiAirWing puts you on the second catapult with another Tomcat parked below deck.

The editors and FlightLab are optional. VehicleEditor and FlightLab use native .veh files. All five aircraft support FlightLab. The XML demos and the carrier cannot run its experiments. Additional detailed vehicles and regions shown in the tour are still in preparation.

## Upgrades and offline installation

Setup checks existing files and downloads only missing or recognized outdated packs. It backs up known RC2, RC3 and RC4 files beside the replacements as .bak files. User edits stop installation. Unchecking an option leaves installed files in place. Rerun setup to resume an interrupted download.

For offline Moon and Copernicus setup include the ZIPs from [RC5.1](https://github.com/signific999/Sim2027-Content/releases/tag/moon-001).

For offline Mars and Jezero setup include the ZIPs from [RC5.2](https://github.com/signific999/Sim2027-Content/releases/tag/mars-001).

For offline Solar System / Surfaces, collect the ten [Orbital Atlas ZIPs](https://github.com/signific999/Sim2027-Content/releases/tag/atlas-001), the four terrain ZIPs from [RC5.3](https://github.com/signific999/Sim2027-Content/releases/tag/solar-001) excluding solar-extra, and the [Titan ZIPs](https://github.com/signific999/Sim2027-Content/releases/tag/titan-001).

For offline use, save the 16 core ZIPs from [Earth Starter](https://github.com/signific999/Sim2027-Content/releases/tag/earth-001) and the runtime ZIP from [RC4.3](https://github.com/signific999/Sim2027-Content/releases/tag/rc43) in one folder. For the rover, add the [Kestrel ZIP](https://github.com/signific999/Sim2027-Content/releases/download/vehicles-003/vehicle-Kestrel-319d9b11d9e6fe3f.zip) to that folder. Add [RC4](https://github.com/signific999/Sim2027-Content/releases/tag/vehicles-001) tools and the desired RC4 vehicles and scenario ZIPs. Truman still uses the vehicle-Truman archive from [RC3](https://github.com/signific999/Sim2027-Content/releases/tag/earth-002). Demo vehicle ZIPs and the Pontoon scenarios ZIP come from Earth Starter. Get the aircraft and scenario ZIPs from the [aircraft release](https://github.com/signific999/Sim2027-Content/releases/tag/aircraft-001). For offline installation of every option, use all five aircraft ZIPs and all five new scenario ZIPs. For Hawaii add all four Hawaii data ZIPs and the hawaii-credits ZIP from the [Hawaii release](https://github.com/signific999/Sim2027-Content/releases/tag/hawaii-001). Add its scenarios ZIP if also installing Truman and the F-14B. The separate -Source.zip archives are for editing only. Keep names intact. Browse to the folder in setup. The catalog lists each file and digest.

For PowerShell, download the CLI from the RC4.2 release and run

    .\Sim2027-Setup-CLI.exe --install https://github.com/signific999/Sim2027-Content/releases/download/titan-001 "$env:LOCALAPPDATA\Sim2027-Preview" vehicle-Bavaria vehicle-ArmoredCar vehicle-Raceta

Use hawaii alone for Starter with Hawaii. Omit all three options for Starter alone. Use full for every available option, or specify tools and individual vehicle IDs such as vehicle-F14B, vehicle-F15D, vehicle-F16, vehicle-P51 and vehicle-R44.

## Credits and sources

Bavaria Sport uses FANNC’s PolyDrive - FREE from the Unity Asset Store. Raceta and Armored Car use robingoh1983’s CGTrader models under the Royalty Free License (no AI). The compiled vehicle resources are for use in Sim2027 only. Do not extract, reuse or redistribute the art separately or use it for machine learning. Keep the credit files in licenses/ with the simulator. See [individual credits and terms](https://github.com/signific999/Sim2027/blob/main/FLIGHTGEAR.md#separate-vehicle-credits).

Hawaii includes modified Copernicus data, ESA WorldCover, USGS and USDA data, OpenStreetMap, Microsoft footprints and Maui County roof outlines. Keep licenses/Hawaii/CREDITS.md with the data. For simulation only. Unsuitable for navigation.

[Aircraft attribution and editable downloads](https://github.com/signific999/Sim2027/blob/main/FLIGHTGEAR.md) include FlightGear credits and the available source projects. See licenses/ in the installation for package-specific notices.

[Truman editable source](https://github.com/signific999/Sim2027-Content/releases/download/earth-002/Truman-Source.zip) includes the original project inputs, editable bridge, export scripts, notices and GPL v2. See licenses/Truman after installing. Keep all notices including Earth-Credits.md, NOTICE.txt, airports/NOTICE.md, catalog/NOTICE.md, THIRD_PARTY.md and licenses/. Includes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), with derived databases under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
