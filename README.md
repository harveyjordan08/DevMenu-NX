# Dev Menu

Dev Menu is a graphical Nintendo Switch homebrew diagnostics app built with
devkitPro/libnx. It uses a custom framebuffer dashboard, the Switch shared
system font for anti-aliased text, and illustrated hardware/status cards.
On launch, an animated Dev Menu title screen displays for about 2.8 seconds
before system services and the dashboard are initialized.

## Included checks

- Battery percentage, average battery voltage, charger type, sink-current limit,
  charge state, and battery temperature from the system power service
- System-reported power-supply sufficiency and battery voltage state; the
  service exposes current limits, not instantaneous rail-current measurements
- SoC temperature and system version
- Current Wi-Fi/internet connection state and signal strength, plus the system's
  current IP address and gateway
- A Wi-Fi connection check using NIFM-reported link status and IP configuration;
  it does not contact an external test host
- Bluetooth radio enabled state and live Player 1 Joy-Con diagrams colored from
  HID-reported controller colors, with live button and stick indicators
- Explicit indication that per-Joy-Con Bluetooth RSSI is not exposed by the
  public libnx APIs used here
- Full-height, smoothly scrolling left menu with 13 sections and a content
  preview for the highlighted section; it is not a set of summary cards
- In browse mode, D-pad/stick/swipe changes the highlighted option, tapping a
  sidebar row selects it, and A or tapping the content preview opens it. The
  sidebar collapses to a narrow rail while a section is open; B returns to the
  options menu
- The selected section's content is visible before activation; query values
  that have not been loaded or are unavailable are labelled as such
- An animated multicolour ring follows the highlighted sidebar option; the
  preview updates with it. The power-option selection also has a focus ring
- A top-right power button opens a centered Power Off / Reboot / Cancel menu;
  power requests use the documented applet APIs and display failures
- Thirteen sections in sidebar order: Application, Save Data, Controller,
  Accounts, Device, Network, Sound, Time Test, Debug, Error, Firmware,
  SD Storage, and Title Management
- Installed application catalog with title names, IDs, versions, publishers,
  and thumbnails decoded from the installed titles' Home Menu JPEG icons (up to
  64 entries per load)
- Title Management details for installed titles (name, publisher, ID, version),
  confirmed launch requests, and a separately confirmed delete request through
  the public libnx application-manager API
- A user-file manager in `sdmc:/switch/devmenu-user-files`, split into
  `homebrew` and `backup` folders; regular files with safe names can be viewed,
  and supported files can be copied between folders without overwriting or
  deleted after confirmation. The folders are created when the file manager is
  opened
- Read-only per-user save-record listing for the console's user save-data space;
  profile IDs are hidden and save payload files are never opened
- Account count, last-opened-user presence, and registration permission status,
  without displaying profile identifiers or changing accounts
- Configurable Console/Headphones/TV system volume and vibration master level,
  plus app-output state and counters
- Short, low-amplitude musical bleeps for menu movement, selection, and back
  navigation, plus a four-note melody when the main menu loads; audio output
  reclaims released buffers, queues input sounds, and reports playback errors
- User/network system-clock readings and their absolute difference
- Firmware version, product model, platform, and version hash
- Service/query result codes for the diagnostics error page
- A timed CPU arithmetic stress loop with checksum verification (1-5 second
  target); it stops at 65 C and caps at 500 ms if temperature telemetry is
  unavailable
- A six-pattern, 1 MB allocated-memory integrity check that does not depend on
  the temperature sensor
- An on-demand SD read/write round-trip using a temporary file in
  `sdmc:/switch/devmenu-diagnostics`; the test removes its file afterward
- A read-only file listing, limited to regular files directly inside
  `sdmc:/switch/devmenu-diagnostics` (up to 32 entries); file contents and
  other SD paths are not opened

## Interaction and read-only audit

The content preview displays the actual page for the selected sidebar option,
replacing the fixed dashboard summary cards. In browse mode, move the highlight
with the D-pad, stick, or a sidebar swipe; tap a sidebar row to select it, then
press A or tap the content preview to open it. While a section is open, the
sidebar collapses to a narrow rail and the page uses the wider screen area. B
returns to the full options menu; the D-pad operates the active section.

| Section | Working interaction | Read-only boundary |
| --- | --- | --- |
| Dashboard / Sidebar | In browse mode, the animated rainbow ring marks the highlighted option and the content previews its page. Tap a sidebar row to select it; press A or tap the content preview to enter. The column collapses to a narrow rail while active; B returns to the full options menu. Use the power icon or Minus to open Power Off / Reboot / Cancel; use left/right and A, touch, or B to choose/cancel. | Power requests use documented libnx applet APIs and show failures. |
| Application | The browse preview shows the installed-title catalog summary; opening the section uses the wider page layout. X refreshes the catalog. | Summary comes from the public application catalog; no title modifications. |
| Title Management | In the active section, browse installed titles with icons decoded from their system-provided Home Menu control data; Y opens title name/publisher/ID/version details; A requests a launch and A again confirms it through `appletRequestLaunchApplication`; ZR opens a deletion confirmation and A submits `nsDeleteApplicationCompletely`; X refreshes. Press R to open user files. In that view, use up/down or touch to select, left/right or tap the folder path to switch folders, A or the on-screen button to copy, Y or the details button to view details, and ZR or the delete button to open a deletion confirmation. Confirm with A or touch; X refreshes and B closes/backtracks. | Installed title content is never copied. User-file operations are limited to regular files directly inside the two app-owned SD folders, with safe names (letters, digits, spaces, `.`, `_`, and `-`). Copy and delete are allowed for `.nro`, `.elf`, `.ovl`, `.nacp`, `.json`, `.txt`, `.ini`, `.cfg`, `.md`, `.csv`, `.log`, `.png`, `.jpg`, `.jpeg`, `.bmp`, `.ttf`, and `.otf` files. Copies refuse overwrites, stream in chunks, and attempt to remove partial destinations after errors; cleanup errors are reported. Each folder list is capped at 64 entries. |
| Save Data | Left/right selects a local user; up/down browses that user's save records; X refreshes. | Uses the public save-data info reader for metadata in user storage. It does not mount a save filesystem or open, read, change, or delete save payload files; profile IDs are hidden. |
| Controller | In the active section, live Player 1 Joy-Con diagrams use controller colors reported by HID and show live button/stick input; D-pad up/down edits vibration level, A applies it through `setsysSetVibrationMasterVolume`, and X reloads it. Press B to return to the full options menu; use the stick there to move the highlighted preview, then press A or tap the preview to enter another section. | Joy-Con Bluetooth RSSI is not exposed by these public libnx APIs and is labelled unavailable. Controller mappings are not changed system-wide. |
| Accounts | X refreshes account status. | No profile identifiers are displayed and no account is created, deleted, or modified. |
| Device | X refreshes model, battery, thermal, and power-service status. | No PMIC, rail, register, or motherboard control is exposed. |
| Network | X refreshes the Wi-Fi connection check, current IP/gateway, Wi-Fi signal, and Bluetooth radio status. The check reports NIFM's system connection state and IP configuration. | No network scan/configuration, external-host probe, or Bluetooth radio toggle. The libnx Bluetooth enable/disable calls are documented for the Bluetooth system module, not used as app controls here. Per-Joy-Con Bluetooth RSSI is not exposed by the public API used by this app. |
| Sound | D-pad left/right selects Console, Headphones, or TV; up/down edits the stored level; A applies through `setsysSetAudioVolume` and verifies by reading it back; X reloads. Actual menu movement, selection, and back actions play queued bleeps, with a short melody on launch when audio output is available. | Output state, app output level, buffer count, and played-sample count are observations. Setter and menu-audio failures are shown, not treated as success. |
| Time Test | A twice confirms setting the user system clock to the network system clock through `timeSetCurrentTime`; X refreshes. | Clock comparison is read-only. Clock sync warns that changing time can affect timestamps and network validation, and reports the time service result. |
| Debug | Up/down sets a 1-5 second CPU duration; A runs the timed arithmetic stress test; X runs the allocated-memory patterns. | CPU runs stop at 65 C and are capped at 500 ms without temperature telemetry; RAM test uses app-allocated memory only. Neither is a manufacturer hardware diagnostic. |
| Error | X refreshes service and operation results. | This is Dev Menu's own result status, not the console crash-report or error-log store. |
| Firmware | X refreshes version/model metadata. | No firmware update, write, or system-partition access. |
| SD Storage | Browse file names and sizes in the app-owned diagnostics folder; A creates `sdmc:/switch/devmenu-diagnostics/sd-read-write.tmp` exclusively, verifies its contents, then removes it; X refreshes the listing. | The listing accepts any regular filename but only displays names and sizes; an `.nro` in this folder is not launched. At most 32 entries are displayed. The test does not overwrite an existing file or provide general SD access. SD operations reuse an existing `sdmc` mount and only unmount a mount created by that operation. |

Audio and vibration edits are sent to the documented system-settings APIs; the app retains no separate draft after exit. System service errors (including unsupported operations or denied access) are displayed and are never presented as successful applies.

Network checks query the system-reported connection state and IP configuration;
they do not probe external hosts. Bluetooth checks query radio state and
controller input/color data. They do not scan for nearby devices or pair.

Game-card writes, title installation from SD, copying installed title content,
account/save-data modification, firmware changes, raw NAND browsing or
modification, system-partition access, and flash-storage stress tests are not
implemented. The app does not open arbitrary files or mount system partitions.
The user-file manager only copies files between its two
`sdmc:/switch/devmenu-user-files` subfolders; it does not access internal
storage or installed-title content. Installed-title deletion is a separate,
explicitly confirmed action in Title Management.
Use the console's built-in Data Management for supported title storage moves;
the public libnx `nsMoveApplicationEntity` wrapper is legacy-only (firmware
through 9.2) and is not used as a copy operation here.
For homebrew you own, inspect its source, debug symbols, and local build
outputs; use the console's supported settings and backup tools for storage.

The CPU and RAM checks exercise user-mode computation and allocated memory;
they are not manufacturer-level silicon self-tests. Direct PMIC rail control,
raw motherboard register access, and unrestricted hardware writes are not
provided by this homebrew diagnostic.

## Build

Install the Switch FreeType library if needed, then build from the project root
in a devkitPro shell with `DEVKITPRO` configured:

```sh
pacman -S switch-freetype switch-libjpeg-turbo
make
```

The build produces `devmenu.nro`. The NRO icon is `icon.jpg`; the editable
vector artwork is in `logo.svg`.
