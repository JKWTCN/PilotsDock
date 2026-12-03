# Changelog

## v0.9.8.1

### Plugin
- Merge PilotsDeck through `642fb30` and CFIT through `8354389`.
- Update NuGet dependencies and rebuild the five local CFIT packages as `2026.337.9.3144`.

### Installer
- Update the FSUIPC7 requirement to 7.5.10.
- Rebuild the PilotsDock 0.9.8.1 installer with the updated CFIT dependencies.


<br/><br/>


## PilotsDock v0.9.8.0

- Merged PilotsDeck through `28d84d0` (upstream version 0.9.8.0) and CFIT through `8c06162`.
- Fixed the upstream global-settings startup race, added the helper-window efficiency-mode fallback, and handled unavailable global scripts safely.
- Updated the SimConnect SDK, .NET dependencies, and installer runtime requirement to 10.0.15.
- Preserved the local StreamDock device, knob feedback, profile import, and installer adaptations.
- Rebuilt all CFIT packages as `2026.320.9.2043`, published all application projects, and rebuilt the 0.9.8.0 installer. Package dependency, published DLL, SimConnect SDK, payload hash, and installer version checks passed. Live device validation remains outstanding.

## PilotsDock v0.9.7.2

- Merged PilotsDeck through `11bdf1f` and CFIT through `267c6b8`. The upstream application version remains 0.9.7.0.
- Kept the developer view available when system tray initialization fails.
- Updated .NET package dependencies and the installer runtime requirement to 10.0.14.
- Preserved the local StreamDock device, knob feedback, profile import, and installer adaptations.
- Built all CFIT packages, published all application projects, and rebuilt the installer; package dependency and payload hash checks passed. Live device validation remains outstanding.

## PilotsDock v0.9.7.1

- Added local StreamDock Knob touchscreen feedback rendering based on the SDK's KnobFeedback approach. The existing single-canvas layout is composed into a 176×112 PNG and sent through `setImage`. Images are scaled uniformly and centered within the output canvas, preserving their aspect ratio and filling unused space with the layout background.
- Cached the composed image per action and cleared the host title on first display to avoid duplicate title overlays.
- No build, packaging, or hardware validation was performed for this change.

### Profile Manager

- Added StreamDeck 1.x/2.x/3.x scene conversion to native StreamDock `.SDProfile` files, from standalone exports or `.ppp`/`.zip` packages.
- Added the scene target device selector: N4 and N4Pro use 10 keys and 4 knobs; XL uses 32 keys and has no knobs. Pages exceeding the key capacity are split into linked pages with their original actions and resources preserved. XL rejects scenes with knob actions during preview.
- Preserved PilotsDeck/PilotsDock action settings and mapped supported built-in folder, back, page, and hotkey actions to StreamDock. Other plugins still require compatible StreamDock implementations.
- Fixed device assignment for keypad-only scenes, nested export roots, encoded page directories, and empty or all-zero current page IDs. Import links now display the native `.SDProfile` filename.
- Removed the automatic StreamDock stop/restart after import and old-profile replacement. Same-device replacement transfers aircraft/simulator mappings; ambiguous matches preserve the old scenes.
- Fixed profile rename persistence, Enter submission, unsaved-change handling, device-list recovery, and installation task cleanup.
- Added [import instructions and compatibility details](docs/streamdeck-profile-import.md). Isolated conversion checks and static checks passed; live device verification remains outstanding.

### StreamDock integration

- Added protocol-based discovery of custom StreamDock installation paths in CFIT, compatible with the .NET Framework 4.8 installer.
- Corrected CFIT's wait condition when stopping StreamDock without waiting for the plugin.

## Upstream synchronization

- Merged PilotsDeck through `d6e1c81` and CFIT through `e53b89a`.
- Updated .NET package dependencies and the installer runtime requirement to 10.0.13. The upstream application version remains 0.9.7.0.
- Preserved StreamDock support, localization, and local CFIT package references (`2026.286.9.714`). Run Release.ps1 to rebuild the updated CFIT sources and refresh package versions before release.
- No build or packaging was performed; the existing PilotsDock installer, payload, and build timestamps are unchanged.

## v0.9.8

### Plugin
- Updated .NET Packages and SimConnect DLLs
- Fix Plugin not starting on Wine due to TrayIcon
- Added Fallback for SimConnect HelperWindow for non-compliant/outdated Windows 11 Installations
- Fix Race Condition on Global Settings when Plugin is restarted in Flight (MSFS)

### Installer
- Set .NET 10.0.15 as Target
- Set StreamDeck 7.6.1 as Target

<br/><br/>
## v0.9.7

### Plugin

- Changed the HttpGet Lua Function to accept a second optional Parameter for sending a json Payload with the Request
- Added a HttpPost Lua Function doing the same just with the HTTP POST Method
- Improved Error Logging on Lua Scripts
- Fixed occasional Issue with InputEvent File being blocked by another Process

## v0.9.6

### Plugin

- Updated SimConnect SDK source binaries (requires rebuilt local CFIT packages).

### Installer

- Set FSUIPC to Version 7.5.9.

### Build workflow

- Added a one-command Release.ps1 workflow to build local CFIT packages in dependency order, update all CFIT references, restore dependencies, publish applications, and package the installer.
- Verify published CFIT DLLs, dependency manifests, installer payload hashes, and installer version.
- Pack native SimConnect.dll as a win-x64 runtime asset to avoid managed assembly metadata warnings.

## PilotsDock v0.9.6.0 (unreleased - upstream sync 2026-10-08)

- Merged upstream PilotsDeck master through `77ccd83` and CFIT master through `f1aa8bc`.
- Updated the SimConnect SDK binaries in both repositories and the installer FSUIPC7 target to 7.5.9.
- Preserved StreamDock installation, Knob/N4Pro support, localization, and the fork's CFIT package references.
- CFIT's temporary `CheckCanExecute` change was reverted upstream; the final source behavior remains unchanged.
- Upstream's Elgato StreamDeck 7.6.0 installation target and packaged PilotsDeck binaries were not adopted.
- No build or packaging was performed. CFIT references still use the existing local `2026.263.14.1126` packages; rebuild and repack CFIT, then update the fork's package references before building PilotsDock with the new SDK. The existing installer payload, version metadata, and installer executable remain at v0.9.5.0.

## v0.9.5

- No changes recorded

## PilotsDock v0.9.5.0 (2026-09-20)

### PilotsDock features developed by JKWTCN

These features were implemented in this fork before the upstream merge and remain included in this release. They are not features imported from PilotsDeck v0.9.5.

- Added N4Pro touchscreen input handling to distinguish touchscreen taps from knob presses, route touchscreen releases to `touchTap`, and suppress paired release events (`23aa9ad`).
- Adapted TouchBar image dimensions for N4Pro (`e393fdd`).
- Added StreamDock Knob controller support and routed rendering through `setImage` (`82ff2d0`).
- Adapted the installer for MiraBox/HotSpot StreamDock, including its plugin directory and application stop/start handling (`3a3ca8c`). StreamDock remains the installation target in this fork.
- Added StreamDock support to Profile Manager, `.SDProfile` installation and packaging, and guidance for importing `.streamDeckProfile` files (`ce3a5d8`, `034a56f`, `8e62e8f`).
- Added multilingual support for the plugin, action designer, Profile Manager, and installer (`1289b01`, `a7ed5d0`, `649c09e`, `0d0d813`).
- Enabled multi-action support (`f920d5a`).
- Renamed the application to PilotsDock and pointed update checks to this fork (`2bc82df`, `1ae1ee1`).

### Updates imported from upstream PilotsDeck

Merged upstream master through `33412bf`, including changes from v0.9.3 through v0.9.5:

- Added separate commands for rotating a dial while pressed; unassigned pressed-rotation commands fall back to normal rotation commands.
- Fixed composite actions being reset after an exception during loading or creation.
- Added missing Elgato device types and 144x144 canvas defaults for StreamDeckVirtual and StreamDeckXLPlus.
- Added named indexes for A-Vars (SimVars), such as `(A:ELECTRICAL BUS VOLTAGE:'Bus_1'_n, Volts)`.
- Fixed size/position manipulators not being applied to gauge elements in composite actions.
- Updated NuGet dependencies and the MSFS SimConnect SDK.
- Updated the installer target runtime to .NET 10.0.12.

The upstream removal of HotSpot/StreamDock installation support and the Elgato software installation targets were not adopted.

### Dependency and release packaging updates

- Merged upstream CFIT through `517ebaf` and rebuilt the local packages as `2026.263.14.1126`. The fork's StreamDock support, installer localization, and build timestamp parsing fix remain included.
- Updated all PilotsDock CFIT references to these rebuilt packages.
- Updated the installer payload, version metadata, and packaged installer to `0.9.5.0` (build `2026.09.20.0634`).

The following sections preserve upstream PilotsDeck release history. Their Elgato installer targets and original StreamDock limitations do not describe the current PilotsDock fork.

## Upstream PilotsDeck v0.9.4 (historical reference)

### Plugin

- Added Feature to assign separate Sim Commands for turning Dials while pressed
  - If not assigned, the Actions will behave like before (normal Rotate Commands are executed regardless if the Dial is pressed or not)
  - When assigned, it is not recommended to assign a Sim Command for the Dial Push (DOWN/UP) - these will still be executed on a pressed turn
- Fixed rare Condition of Composite Actions being reset when they encountered an Exception during Loading/Creation
- Updated NuGet Packages
- Updated MSFS SimConnect SDK

### Installer

- Set StreamDeck SW 7.5.1 as Target
- Set .NET 10.0.11 as Target

## Upstream PilotsDeck v0.9.3 (historical reference)

### Plugin

- Made Encoder Check case-insensitive
- Added missing Elgato Device Types (i.e. StreamDeckXLPlus)
- Default to 144x144 Pixels Canvas on StreamDeckVirtual and StreamDeckXLPlus
- Updated NuGet Packages
- Updated MSFS SimConnect SDK

### Installer

- Set StreamDeck SW 7.5.0 as Target
- Set .NET 10.0.10 as Target

## Upstream PilotsDeck v0.9.2 (historical reference)

### Plugin

- Fixed missing Lua Globals/Functions in Global Scripts
- Fixed Profile Switch being executed although disabled (when the Plugin is started while already in Sim Session)
- Fixed Session Init not working on XP12 when not using WebAPI and starting the Plugin while a Session is running
- Revert Update-Check via jsdelivr and use githubcontent again (but with a new Approach)
- Attemp/Guess to fix Variables getting stale (stuck) on MSFS Session Start
- Updated SimConnect & Libraries

### Installer

- Set .NET 10.0.8 as Target
- Set FSUIPC 7.5.7 as Target
- Set StreamDeck 7.4.2 as Target

## Upstream PilotsDeck v0.9.1 (historical reference)

### Plugin

- DEPRECATION NOTICE: Using RPN Code as Variable (aka 'C-Var') is now considered deprecated!
  - The Plugin still allows Usage - existing Actions continue to work
  - Adding C-Var(s) to an Action is still allowed, but the Plugin will mark them as 'invalid Syntax'
  - Consider using the Composite Action and/or Lua Scripts as Replacement
- Added:  for Global Scripts now works on *ALL* Variable Types (across all Simulators!)
  - RunEvent will trigger every Time the Value is *set*
  - So be aware that for polled/timed Types (e.g. FSUIPC or X-Plane) your callback Function will be called *a lot* (every ~50ms)
  - To get only notified when the Value has *changed*, use the new  Function
- Added: New 'Settings' View in the Developer UI (via Tray/Sys-Icon) to make selected Plugin Settings available in the UI
  - Intervals for Action Refresh and Sim Process can be adjusted
  - Common Sim Connection Settings like FSUIPC on MSFS or WebAPI on X-Plane
- Improved: Checks for running Simulator Binaries only query the System's Process List every 5s (to save CPU Cycles)
- Fixed: Tick/Info Icon for Inputs on Classic Actions - Contribution by @JKWTCN
- Fixed: XP-Commands for Hold Switches (command once not checked and using WebAPI) - Contribution by @maboehme
- Fixed: Some XP-Commands (and DataRefs) not enumerated through WebAPI when they registered 'late' - Contribution by @maboehme
- Fixed: Profile Switch Back not working
- Fixed: Syntax Check in classic Actions
- Fixed: Positions are linked after using Copy until Actions are reloaded (Composite Actions)
- Fixed: MSFS Variables sometimes getting stale (not updated anymore)
- Fixed: RunInterval changes on Global Scripts not applied on Script Reload
- Fixed: RunEvent on Global Scripts firing duplicated Events when Script was reloaded
- Fixed: Custom Log for Global Scripts not working after normal Sim/Session Start
- Fixed: API unregister Commands 'draining' Subscriptions on Variables not registered through API
- Changed: Rework of the Plugin and Library Code mixing up async and non async Code

### Installer

- Added: Support (in GUI) to Install the Plugin to "HotSpot StreamDock" - Contribution by @JKWTCN
  - PilotsDeck still is and will be primarily a Stream*Deck* Plugin
  - Advanced Features like Profile Mapping/Switching and Package Installation only work for StreamDeck Software
- Removed: The "--ignorestreamdeck" Commandline Option
- Fixed: not finding the StreamDeck Setup Path in Registry after SD 7.4.0
- Changed: Set StreamDeck Software 7.4.1 as recommended Target
- Changed: Set .NET 10.0.6 as Target

### Profile Manager

- Added: New Field 'removefiles' in package.json to remove outdated Files of the Package (Scripts and Images)
- Fixed: Profile Manager not installing Packages when passed through Commandline

### General

- New Release/Update Approach: there will be *only* Build from now on. No more Dev vs Release, it will always the "latest"
  - There will be a (Github) Release called "latest" always being updated when Changes are pushed
  - The PilotsDeck-Installer-latest.exe in the Project Files can still be used - it is the same Thing
  - Recent Changes are now tracked in CHANGES.md (which will also be added the Description of the "latest" Release)
  - When the Version increases, the Changes will be added to the CHANGELOG.md
  - The Installer will be scanned by VirusTotal every Time an Update is pushed - in Case you need a second Opinion on your Scanner saying its Malware ;)
