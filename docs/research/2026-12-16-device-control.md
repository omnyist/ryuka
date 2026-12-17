# Project Ryuka: device automation reference

Source check: **2026-12-16**. Scope is the original OSSC, OSSC Pro, MiSTer on DE10-Nano, current Bitfocus Companion, and OBS Studio's built-in obs-websocket v5 server. **UNVERIFIED** means the item was not established by an official page or extracted project documentation; it is not a recommendation to guess an endpoint, port, command, or IR code.

## Architecture at a glance

| Target | Best supported control path | State/confirmation available |
|---|---|---|
| OSSC classic | NEC IR through a blaster; alternatively the new JTAG UART `input`/`prof` commands in firmware 1.22 | No native query command is listed; IR gives no application-level acknowledgement [1][42] |
| OSSC Pro | NEC IR through a blaster; alternatively JTAG UART in firmware 0.83 | No native query command is listed; IR gives no application-level acknowledgement [2][43] |
| MiSTer | Zaparoo Core JSON-RPC `run`; subscribe to `media.started`/`media.stopped` and re-read `media.active` on reconnect | Yes: indexed media identity/path plus launch/stop notifications [6][7][8] |
| Existing Companion workflow | `POST` the documented location press endpoint, or set a custom variable and let a trigger run actions | Relationship status and module variables can be read; verify the controlled device separately [16][17] |
| OBS 28+ | Direct WebSocket `SetCurrentProgramScene` | Request response plus `CurrentProgramSceneChanged` [21][22] |

For Ryuka, a rack service can use **Zaparoo for launch and now-playing**, **obs-websocket directly for OBS**, and either **Companion HTTP for the pre-existing Extron/CRT buttons** or direct device protocols. Treat OSSC IR as a one-way command path unless hardware feedback is added.

---

## 1. OSSC classic

### 1.1 Control interfaces

| Interface | What is documented | Ryuka implication |
|---|---|---|
| Front-panel controls and IR | IR is the normal remote-control mechanism. `PROFILE_LOAD` quick-loads a profile; invoking it again enables selection of profile 10 and above. | Practical automation is a network-controlled NEC IR emitter placed in line of sight [1] |
| Learning another IR remote | The OSSC can learn any remote using the common NEC IR protocol. The setup procedure is initiated by power-cycling while holding PCB `BTN1`; each key is pressed twice to confirm and the resulting keymap is saved. | A blaster can either reproduce the stock NEC keymap or use a deliberately learned, non-conflicting keymap [1] |
| JTAG UART serial | Firmware 1.22's release notes add input/profile selection through JTAG UART. The wiki lists `input <1...9>`, `prof <0...14>`, and `rc <0|1>` through a **JTAG UART serial console using a USB Blaster programmer**, not through an ordinary USB gadget interface. | This is a wired development-interface integration, not a normal network or consumer USB-serial feature. `prof` addresses **internal flash profiles only** [1][42] |
| Network/HTTP/WebSocket | **No such interface is documented for the original OSSC.** Its official documented external controls are IR, front-panel buttons, and JTAG UART. | Do not design around an invented OSSC REST endpoint or port [1] |

The 1.22 release is the first source located that explicitly adds input/profile selection over JTAG UART; a rack deployment using it needs the matching firmware and a USB Blaster, not assumptions about an unpopulated serial header [42].

### 1.2 NEC protocol and published L336 code list

The official L336 page expresses keycodes in **16-bit NEC IR format**, with the inverted value used for checksumming ignored. The original OSSC uses several address prefixes rather than one uniform prefix; the following table reproduces its published physical L336 button codes [3].

| L336 button(s) | Code | L336 button(s) | Code |
|---|---:|---|---:|
| 1 | `0x3E29` | 2 | `0x3EA9` |
| 3 | `0x3E69` | 4 | `0x3EE9` |
| 5 | `0x3E19` | 6 | `0x3E99` |
| 7 | `0x3E59` | 8 | `0x3ED9` |
| 9 | `0x3E39` | 0 | `0x3EC9` |
| 10+ | `0x3EB9` | TOGGLE/RETURN | `0x3E79` |
| PIC/CANCEL | `0x3E8D` | MENU | `0x3E4D` |
| EXIT | `0x3EED` | INFO | `0x3E65` |
| CLOCK, EJECT | `0x3ED1` | REWIND | `0x3E61` |
| FORWARD | `0x3EE1` | L/R | `0x3EB5` |
| PAUSE, ZOOM | `0x3EC1` | CHAPTER- | `0x3E9D` |
| CHAPTER+ | `0x3E5D` | STOP | `0x3EA1` |
| PLAY | `0x3E41` | LEFT | `0x3EAD` |
| RIGHT | `0x3E6D` | UP | `0x3E2D` |
| DOWN | `0x3ECD` | OK | `0x3E1D` |
| POWER | `0x3E01` | VOL- | `0x1CF0` |
| VOL+ | `0x1C70` | MUTE | `0x1C18` |
| CH+ | `0x1C50` | CH- | `0x1CD0` |
| TV/AV | `0x1CC8` | PNS | `0x1C48` |
| TONE- | `0x5ED8` | TONE+ | `0x5E58` |

The declared prefixes are `0x3E` (Yamaha DVD), `0x1C` (Toshiba TV), and `0x5E` (Yamaha AV receiver) [3]. **The list labels physical remote buttons; it is not a complete table mapping every label to an OSSC function.** The exact stock physical key for `PROFILE_LOAD`, and therefore a text-only code-to-function mapping, is **UNVERIFIED** here. Verify against the remote/keymap image or learn that key directly—do not assign a code by guesswork.

### 1.3 Selecting profiles by IR

1. Send the verified `PROFILE_LOAD` keycode to enter quick-load; press it again if selecting a profile at 10 or above. The wiki also documents paged profile browsing for SD profiles [1].
2. Select the required profile using the verified numeric/navigation and confirmation sequence.
3. For SD profiles, use the `SD Load profile` browser rather than assuming the JTAG `prof` command can access SD slots. The documented JTAG command loads internal flash slot `0...14` [1].

Exact inter-key delays, the multi-digit timeout, and Bryan's physical-profile-to-slot table are **UNVERIFIED** and should be measured on his firmware before encoding them into an orchestration service.

### 1.4 Broadlink and ESP32/ESPHome emitters

| Approach | Supported mechanism | Integration note |
|---|---|---|
| Broadlink through Home Assistant | Home Assistant supports Broadlink universal remotes and both `remote.learn_command` and `remote.send_command`; learned commands and raw base64 packets can be sent. | Learning the real OSSC keys avoids translating the wiki's checksum-elided notation into Broadlink's packet format [24] |
| ESP32/ESPHome | `remote_transmitter` sends IR/RF signals and includes `remote_transmitter.transmit_nec` with `address`, `command`, and `command_repeats`; ESP32 RMT hardware is the recommended timing path. | ESPHome requires 16-bit address/command fields and does **not** auto-generate parity bits or pad values; converting the L336 shorthand must be proven with a receiver or logic capture rather than splitting values by assumption [23] |

A forum implementation for the Scalable Video Switch describes storing one or more IR commands per input and blasting original OSSC or OSSC Pro when the input changes. This is useful community confirmation of the sequence-based IR approach, not an extra OSSC API [41].

### 1.5 Profiles on SD and firmware status

| Item | Current documented behavior |
|---|---|
| Internal profiles | `Load profile`/`Save profile` cover internal profile settings and advanced timing parameters; the selected profile is subsequently loaded at startup. JTAG documents internal slots `0...14` [1] |
| SD import/load (firmware 1.20+) | Put a compatible profile on the SD card, then use `SD Load profile`; `P.LOAD` supports paged browsing [1] |
| SD export/save (firmware 1.20+) | `SD Save profile` writes the selected SD slot; non-profile settings are saved simultaneously to a separate SD file [1] |
| Names | Root-level `prof_n_i.txt` supplies one name per line for internal profiles and `prof_n.txt` does the same for SD profiles, with 13 characters maximum per name on classic OSSC [1] |
| Legacy <=1.12 import/export | The old import reads web-app profiles from SD. `Export settings` can produce a FAT16 `.bin` or RAW image, but the wiki warns that the operation formats the card and erases existing data. This is not the current 1.20+ workflow [1] |
| Current firmware | **v1.22**, tagged latest and dated 2026-09-13; changes include input/profile select via JTAG UART. SD profile save/load issues in 1.20 were followed by a fix in 1.21, so avoid deploying a new SD-profile workflow on 1.20 [4][42] |

There is no documented network profile import/export service: SD transfer is the supported interchange mechanism [1].

### 1.6 Classic automation gaps

- JTAG UART connector details, serial terminal settings, acknowledged response framing, and a realistic always-attached service design are **UNVERIFIED** here. Do not invent baud rates or response packets.
- Whether any third-party network bridge has become a maintained de facto OSSC control service is **UNVERIFIED**. Official documentation provides no native network API [1].
- The mapping of every L336 button label to firmware function is **UNVERIFIED** in this text-only reference, especially `PROFILE_LOAD` [1][3].

---

## 2. OSSC Pro

### 2.1 Control surfaces and explicit non-features

| Surface | Supported/documented | Caveat |
|---|---|---|
| Dedicated IR remote, L336, or learned NEC remote | Officially supported. `P.LOAD` opens a profile-loading menu; settings include learning a remote and assigning extra key functions. | Same line-of-sight, sequence-based automation model as classic [2] |
| Power/input/profile over JTAG UART | `input <0...16>`, `prof <0...14>`, `rc <0|1>`, `poweroff`, and `poweron`, through a USB Blaster JTAG UART console. | These were added as **basic JTAG UART serial commands** in 0.83; `prof` is internal flash only [2][43] |
| Buttons/mini-joystick | Local operation without the remote. | Not a remote automation interface [2] |
| Full-speed USB port | Listed by the official feature table as **for future expandability**. | Do **not** treat this as a USB serial control port, USB network adapter, or documented host API [2] |
| Ethernet, Wi-Fi, HTTP, REST, WebSocket, MQTT | **No native interface of any of these kinds is documented in the official feature/control documentation.** | Do not plan around one. There is also no documented `get profile`, status subscription, or now-active-profile response in the published JTAG command list [2] |

The community evidence located for Pro automation is principally IR sequencing through external hardware, not a network control protocol [41]. Absence of an undocumented third-party bridge somewhere cannot be proven; its existence and maintenance are **UNVERIFIED**.

### 2.2 Profiles and remote selection

- Internal profiles can be loaded/saved from the settings menu, with slot 0 loaded at power-up; `P.LOAD` provides paged profile browsing [2].
- `SD Load profile` and `SD Save profile` perform equivalent selection/save against the SD card; non-profile settings occupy a separate file [2].
- Internal-name overrides use root-level `prof_n_i.txt`, SD-name overrides use `prof_n.txt`, one name per line, with up to 17 characters on Pro [2].
- The external JTAG `prof <0...14>` path selects only internal flash, while SD loading remains a menu/IR workflow in the public command documentation [2].
- Exact direct-key behavior for every profile slot, paging behavior when both internal and SD profiles exist, and required IR delays are **UNVERIFIED** for the intended installation.

### 2.3 Published L336 Pro code list

L336 remotes sold by VideoGamePerfection after January 2022 include Pro codes in the remote's `DVB` profile. The same official 16-bit NEC notation and checksum caveat applies. Pro uses prefix `0x0A` (Hitachi TV) [3].

| L336 button(s) | Code | L336 button(s) | Code |
|---|---:|---|---:|
| POWER | `0x0AE8` | TONE- | `0x0A18` |
| TONE+ | `0x0A98` | TV/AV | `0x0A7A` |
| MUTE | `0x0AD0` | PNS | `0x0A50` |
| CH+ | `0x0A48` | CH- | `0x0AA8` |
| MENU | `0x0ACA` | L/R | `0x0AC5` |
| PIC/CANCEL, EXIT | `0x0A26` | LEFT | `0x0ACE` |
| RIGHT | `0x0A4E` | UP | `0x0A0E` |
| DOWN | `0x0A8E` | OK, TOGGLE/RETURN | `0x0ACC` |
| INFO | `0x0A08` | PAUSE | `0x0A32` |
| PLAY | `0x0AA2` | STOP | `0x0A62` |
| EJECT | `0x0AE2` | 1 | `0x0AB0` |
| 2 | `0x0A70` | 3 | `0x0AF0` |
| 4 | `0x0A38` | 5 | `0x0AB8` |
| 6 | `0x0A78` | 7 | `0x0AF8` |
| 8 | `0x0A20` | 9 | `0x0AA0` |
| 0 | `0x0A30` | 10+ | `0x0A88` |

Use the same Broadlink-learn or receiver-proven ESPHome conversion discipline as classic; the official list is not itself an ESPHome-ready pair of 16-bit address/command values [3][23][24].

### 2.4 Firmware status

**v0.83** is tagged latest, dated 2026-07-26, and adds the basic JTAG UART serial commands alongside scaler/audio fixes [43]. The upstream repository has further commits, so the project remains active [5]. Profile generation/editing should stay on the target firmware rather than assuming all classic/Pro or older/newer profile files are interchangeable; no universal cross-device conversion guarantee was found (**UNVERIFIED**).

---

## 3. MiSTer FPGA (DE10-Nano)

### 3.1 Zaparoo Core (formerly TapTo)

Zaparoo is a direct TapTo replacement; existing cards continue to work, and the old `tapto.sh` startup entry should be removed to avoid double launches and detection conflicts. On MiSTer it can be installed through **Update All → Tools & Scripts**, then run once from Scripts and enabled as a startup service. Core can run in the background while the standard MiSTer menu remains in use [28].

#### Core API transport and addresses

| Capability | Documented contract |
|---|---|
| Main API | JSON-RPC 2.0 over standard WebSocket at `ws://<host>:7497/api/v0.1`; port `7497` is the configurable default. Target `/api/v0.1` rather than unversioned aliases for stable compatibility [6] |
| HTTP method calls | The same JSON-RPC payload can be sent as HTTP `POST` with `Content-Type: application/json` to `/api/v0.1`; HTTP calls do not deliver notifications [6] |
| Push-only HTTP | Server-Sent Events at `/api/v0.1/events` carries the same JSON-RPC notification objects [6] |
| Simple launch endpoint | `GET /run/<ZapScript>` (alias `/r/`; `/l/` is deprecated). Remote use requires `allow_run`; this endpoint acknowledges acceptance, not execution success. Use JSON-RPC `run` when the orchestrator needs the result [6][40] |

#### Methods needed by Ryuka

| Method | Purpose and essential fields |
|---|---|
| `run` | Emulates a token scan. Parameters may be a string or an object containing `text` (ZapScript), `uid`, or `data`; at least one must be populated. It waits for script completion and returns `null` on success or a structured error. Success does not prove the game is still running afterward. `launch` is a deprecated alias [7] |
| `media.active` | Returns the primary active media or `null`; the object includes `launcherId`, `systemId`, `systemName`, `mediaPath`, `mediaName`, `started`, and `zapScript`, with optional slot and launcher-control fields [7] |
| `media.search` / `media.generate` | Search the media index and start index generation, respectively. Prefer searching/using Core's launcher knowledge over hand-maintaining a second game catalogue [6] |
| `stop` | Kills the active launcher where possible [6] |
| `systems` / `launchers` | Lists indexed/supported systems and known launchers [6] |

A launch payload follows the official method shape:

```json
{
  "jsonrpc": "2.0",
  "id": "52f6242e-7a5a-11ef-bf93-020304050607",
  "method": "run",
  "params": {
    "text": "**launch.system:snes"
  }
}
```

That is the documentation's example, not a claim about Bryan's desired game; substitute an indexed media path or reviewed ZapScript for the actual Ryuka button [7].

#### Notifications and now-playing

- WebSocket and SSE deliver JSON-RPC notifications without request IDs. `media.started` reports `systemId`, `systemName`, `mediaPath`, and `mediaName`; `media.stopped` also includes `launcherId`, elapsed seconds, and optional slot/reason [8].
- Other documented events include reader/token additions/removals, media indexing/scraping, update state, and device changes. For game automation, `media.started` and `media.stopped` are the relevant lifecycle feed [6][8].
- Notification streams are not durable state. On initial connection and after reconnect, query `media.active`, then apply live notifications; a MiSTer compatibility path, `/tmp/ACTIVEGAME`, exists but is not the recommended new cross-platform API [27].
- To detect games launched from the stock MiSTer menu as well as through Zaparoo, set `recents=1` and `log_file_entry=1` in `/media/fat/MiSTer.ini` and reboot. Zaparoo's own MiSTer Main build can report the running game directly instead [28].

#### Authentication and remote access

The current documentation distinguishes several access states, so "no password" is not an adequate design rule [6][40]:

| Access mode | Behavior relevant to a rack service |
|---|---|
| Localhost plaintext | Generally anonymous and full-access, subject to platform/privilege rules [6] |
| Paired WebSocket encryption | With `encryption=true`, remote clients pair once using a six-digit PIN and encrypt frames with per-session AES-256-GCM keys. HTTP POST/SSE are separate transports [40] |
| Static API key | A configured key is an admin credential; `Authorization: Bearer <key>` or a `?key=` query parameter is supported. It is an escape hatch for clients that cannot do paired encryption, and plaintext WebSocket use requires `encryption=false` [9][40] |
| MiSTer legacy remote access | MiSTer is among platforms that retain an unauthenticated **legacy** compatibility state for selected grandfathered capabilities. New methods/capabilities do not automatically inherit this access; do not make it the security model for a new service [6] |
| HTTP POST/SSE allowlist | `allowed_ips` controls remote HTTP/REST access (localhost is always allowed); an empty list blocks remote HTTP by default. WebSocket routes are instead governed by API keys/paired encryption rules, not `allowed_ips` [9] |

For Ryuka over Tailscale, the robust choices are **paired encrypted WebSocket** or **an API-key-authenticated WebSocket with deliberately reviewed encryption settings**. API keys alone are basic access control, not transport encryption; the docs warn that plaintext keys can be intercepted on untrusted networks [9].

### 3.2 MiSTer Remote (wizzomafizzo/mrext)

Remote is **actively maintained and not simply superseded**. The project recommends Zaparoo Core's public API for new search, launch, tracking, and automation integrations, while retaining Remote for existing clients and MiSTer-specific administration such as INI editing, wallpapers, and menu-file management. Their REST/WebSocket contracts are not interchangeable [27][39].

| Remote surface | Documented contract |
|---|---|
| Base REST URL | `http://<host>:8182/api` on a default installation [10] |
| Search/index | `POST /games/search` and `POST /games/index` [10][27] |
| Launch game | `POST /games/launch` with JSON `path` set to an absolute game-file path; optional `rbf` selects a non-default core or MGL launcher [10] |
| Current game/core | `GET /games/playing` returns `core`, `system`, `systemName`, `game`, `gameName`, and session times; values are empty in the menu/no-game state [10] |
| System information | `GET /sysinfo` exposes MiSTer network, hostname, update, and disk information [10] |
| Push interface | WebSocket `/ws` on the same service. Initial and changed status messages include `coreRunning:<name>`, `gameRunning:<system>/<name>`, index status, and menu navigation [10] |

Remote's `coreRunning`/`gameRunning` messages provide an alternative push feed, but a new Ryuka integration should use Zaparoo unless it needs Remote-specific administration [10][27]. **Remote's API has no password**; its trusted-origin checks are browser-request protection, not authentication for a private service token. Do not expose port `8182` broadly through a tailnet without a separate access-control decision [39].

### 3.3 Tailscale on MiSTer

The official MiSTer networking guide supplies both a scripted-install link and manual instructions. Manual installation uses an ARMv7 static Tailscale package, with binaries under `/media/fat/linux/tailscale/` [11].

Its documented DE10-Nano daemon invocation is:

```sh
/media/fat/linux/tailscale/tailscaled \
  --tun=userspace-networking \
  --statedir=/media/fat/linux/tailscale/.state/
```

The guide says userspace networking is needed because that MiSTer kernel lacks TUN support and the state directory keeps cold boots from failing against a read-only root filesystem. `tailscale up --accept-routes` joins the tailnet, and a `tailstart.sh` invoked from `/media/fat/linux/user-startup.sh` restores it on boot [11].

**UNVERIFIED:** the guide establishes Tailscale connectivity, not an end-to-end Ryuka test of Zaparoo at `<tailnet-host>:7497` or Remote at `<tailnet-host>:8182`. Validate service bind/access policy and tailnet ACLs on the actual MiSTer; prefer exposing only the required API, and do not mistake a tailnet address for application authentication [9][39].

### 3.4 CIFS/SMB game library

The official `cifs_mount.sh` helper supports mounting a CIFS share at `/media/fat/cifs`; MiSTer gives that location preference when resolving game folders [11]. Place the script in `/media/fat/Scripts`, and put overrides in a same-basename INI—normally `/media/fat/Scripts/cifs_mount.ini` [15].

Illustrative keys from the shipped script (replace every placeholder; do not commit real NAS credentials):

```ini
SERVER=your-nas-name-or-address
SHARE=MiSTer
SHARE_DIRECTORY=
USERNAME=your-user
PASSWORD=your-password
DOMAIN=
LOCAL_DIR=cifs
ADDITIONAL_MOUNT_OPTIONS=vers=3.0
WAIT_FOR_SERVER=true
MOUNT_AT_BOOT=true
```

`LOCAL_DIR=cifs` mounts `//SERVER/SHARE` (and optional `SHARE_DIRECTORY`) at `/media/fat/cifs`; other directory lists and wildcard modes support per-folder or bind mounts. The script also supports guest access, SMB-version overrides (`vers=2.0` or `vers=3.0`), and current boot integration through `linux/user-startup.sh` where available [15].

For the normal layout, network games resolve at **`/media/fat/cifs/games/<CORE>`**, versus local **`/media/fat/games/<CORE>`**. Core lookup priority is USB roots/games, `/media/network` roots/games, `/media/fat/cifs` roots/games, then `/media/fat` roots/games [31]. The networking guide warns of Samba kernel-oplock problems affecting at least ao486 and NeoGeo in some share configurations; test those cores before committing them to NAS-only storage [11].

### 3.5 Saves and savestates on SD

| Type | Typical path and behavior |
|---|---|
| Normal/battery-backed save | `/media/fat/saves/<CORE>/`; NES documentation gives `<game>.sav` in `/media/fat/saves/NES/`. Folder names follow the corresponding game/core naming [29][30] |
| Savestate | `/media/fat/savestates/<CORE>/`; NES gives `<game>_<slot>.ss`, slots 1–4. Exact support and naming remain core-specific, so consult each core's README [30] |
| Normal-save write timing | In-game saving is not necessarily immediate SD persistence. Open the OSD and select **Save Backup RAM**, or enable a core's Autosave option where available; most cores do not autosave by default [12] |

Back up both directory trees off the microSD; MiSTer's own documentation recommends regular off-card backups [12].

### 3.6 Update All and MGL launch files

**Update All** is theypsilon's all-in-one community updater that wraps MiSTer Downloader, adds selectable databases, and self-updates after its initial script installation. Install `update_all.sh` into `/Scripts`; Zaparoo is available through its Tools & Scripts selection [14][28].

`.mgl` files are XML launch descriptors usable from the stock menu. A file can sit at SD root or in an underscore-prefixed menu folder. `<rbf>` is required and names the core path without extension/timestamp; optional `<file>` entries supply `delay`, `type` (`f` memory-load or `s` mount), `index`, and game path relative to the core's game folder; optional `<setname>` changes the core/config identity [13].

```xml
<mistergamedescription>
    <rbf>_console/snes</rbf>
    <file delay="2" type="f" index="0" path="puzzles/dummy.sfc"/>
</mistergamedescription>
```

Not every core supports MGL; arcade cores use MRA launch shortcuts rather than MGL. MGL is useful for precomputed stock-menu launchers, while Zaparoo `run` is the cleaner rack-service control plane and supplies tracking [7][13][27].

---

## 4. Bitfocus Companion

### 4.1 Version and Stream Deck XL

The current major version is **5**; GitHub marks **v5.1.4** latest, released 2026-12-06 [20]. The Elgato surface module explicitly supports **Stream Deck XL**, and direct connection is recommended when individual decks should have different layouts [36]. The current docs also cover surface integrations and joining two Stream Deck XLs into one logical 16×4 surface group [26].

A headless/Docker install normally exposes admin UI and web API on port **8000**; Satellite uses 16622/TCP and 16623/WebSocket. USB passthrough is not supported by the documented Docker install—use Satellite for remote USB surfaces [32].

### 4.2 Generic TCP versus inbound control

| Direction | Name and capabilities |
|---|---|
| Companion → another device | **Generic — TCP and UDP Requests** sends printable or hex commands with optional termination. Target host/port and TCP versus UDP are configured per connection; the last TCP response can be stored in `$(NAME:tcp_response)` [25] |
| External service → Companion | The built-in TCP/UDP remote-control listener must be enabled and assigned ports in Settings. v5.1 supports `LOCATION <page>/<row>/<column> PRESS|DOWN|UP`, surface page changes, style changes, and `CUSTOM-VARIABLE <name> SET-VALUE <value>`; TCP commands require newline termination [33] |

Do not reuse historical listening-port examples without checking Bryan's v5.1 Settings; current remote-control docs make the ports a setup choice, while the web UI/API default is 8000 [32][33].

### 4.3 HTTP and REST control

The established HTTP remote-control API uses the same IP/port as Companion. Relevant calls include [16]:

| Operation | Method and path |
|---|---|
| Press and release (down + up actions) | `POST /api/location/<page>/<row>/<column>/press` |
| Hold or release | `POST .../down` or `POST .../up` |
| Set custom variable by query | `POST /api/custom-variable/<name>/value?value=<value>` |
| Set custom variable by body | `POST /api/custom-variable/<name>/value` |
| Read custom variable | `GET /api/custom-variable/<name>/value` |
| Read module variable | `GET /api/variable/<Connection Label>/<name>/value` |
| List connections / get status | `GET /api/connections` and `GET /api/connections/<id>/status` |

Coordinates are **page/row/column**, and the docs' example `/api/location/1/0/2/press` confirms zero-based row/column indexing. Old `/press/bank/...` and `/set/custom-variable/...` forms are deprecated and require compatibility support to be enabled [16].

Companion 5.1 also has a separate, versioned **REST API under `/api/v2`** for scripted configuration. It is disabled by default and uses scoped API keys; Companion serves interactive docs and OpenAPI schema when enabled. It will eventually replace the older HTTP remote API but currently has different/limited coverage, so the location press endpoint remains the documented simple way for Ryuka to press an existing button [16][35].

### 4.4 Triggers and modules

Triggers have three parts: **events**, optional **conditions**, and **actions**. Documented events include time interval, random interval, and variable change; any button action can run, including `Button: Trigger press and release`, allowing external variable writes to fan out into existing workflows [17].

| Connection name shown by Bitfocus | Relevance |
|---|---|
| **Extron — DXP Matrix** | Telnet/SIS input→output, input→all outputs, preset save/recall [18] |
| **Extron — SMX Matrix** | Telnet routing and plane/global preset save/recall [34] |
| **Extron — XTP II Crosspoint 3200 Matrix** | Telnet/SIS routes and global-preset recall [37] |
| **Extron — MMX 42/62 Series** | Extron SIS over RS232 through a generic TCP serial adapter; routing, mutes, levels, lock controls [38] |
| **Generic — TCP and UDP Requests** | Fallback for another Extron model with a known SIS command set; it is not automatic proof of model compatibility [25] |
| **OBS — Studio** | Uses OBS's built-in WebSocket and exposes scene program/preview switching plus extensive output/source actions and feedback [19] |

The exact Extron matrix model in the old Ryuka rack and its compatibility with the DXP module are **UNVERIFIED**. Do not substitute an XTP/MMX/SMX module merely because the device is branded Extron; verify SIS dialect and serial/Telnet interface first.

---

## 5. OBS Studio built-in obs-websocket v5

obs-websocket is included by default in **OBS Studio 28.0.0 and newer**. Its v5 server uses port **4455** by default, configurable in Tools → WebSocket Server Settings [22]. OBS recommends password authentication; the server generates an initial password automatically [22].

### 5.1 Connection and authentication

1. Connect a WebSocket client (normally `ws://<obs-host>:4455`).
2. Server sends OpCode 0 `Hello`; client returns OpCode 1 `Identify` with negotiated `rpcVersion`, optional authentication string, and event-subscription bitmask. Server answers OpCode 2 `Identified` [21].
3. When authentication is required, `Hello` supplies a salt and challenge. The client computes base64(SHA256(password+salt)), then base64(SHA256(base64_secret+challenge)), and returns that string in `Identify` [21].
4. Requests use OpCode 6 and responses OpCode 7; events use OpCode 5. OpCode 3 `Reidentify` can change event subscriptions [21].

Use a maintained v5 client library rather than hand-rolling the challenge and wire lifecycle; v5 is not the old 4.x protocol [22].

### 5.2 Scene requests

| Request | Purpose / key fields |
|---|---|
| `GetSceneList` | Lists scenes and current program/preview identities [21] |
| `GetCurrentProgramScene` | Returns current `sceneName` and `sceneUuid` (newer fields preferred over deprecated `currentProgram*` duplicates) [21] |
| `SetCurrentProgramScene` | Switches program output; request data accepts `sceneName` or `sceneUuid` [21] |
| `GetCurrentPreviewScene` / `SetCurrentPreviewScene` | Read/set preview scene; Studio Mode is required [21] |
| `CurrentProgramSceneChanged` | Event containing new program `sceneName` and `sceneUuid` [21] |
| `CurrentPreviewSceneChanged` | Equivalent preview-change event [21] |

Example request from the v5 protocol shape:

```json
{
  "op": 6,
  "d": {
    "requestType": "SetCurrentProgramScene",
    "requestId": "ryuka-scene-change-1",
    "requestData": {
      "sceneName": "Your Console Scene"
    }
  }
}
```

The request type, operation, fields, and response/event model are documented; the illustrative ID and scene name are placeholders to replace in Ryuka configuration [21].

### 5.3 Event subscriptions

`Identify.d.eventSubscriptions` is a bitmask. If omitted it defaults to `EventSubscription::All`, which includes all **non-high-volume** categories; high-volume events must be requested explicitly [21].

| Category | Identifier | Default `All`? |
|---|---:|---|
| None (disable all events) | `0` | No |
| General | `(1 << 0)` | Yes |
| Config | `(1 << 1)` | Yes |
| Scenes | `(1 << 2)` | Yes |
| Inputs | `(1 << 3)` | Yes |
| Transitions | `(1 << 4)` | Yes |
| Filters | `(1 << 5)` | Yes |
| Outputs | `(1 << 6)` | Yes |
| SceneItems | `(1 << 7)` | Yes |
| MediaInputs | `(1 << 8)` | Yes |
| Vendors | `(1 << 9)` | Yes |
| Ui | `(1 << 10)` | Yes |
| Canvases | `(1 << 11)` | Yes |
| InputVolumeMeters | `(1 << 16)` | No—high volume |
| InputActiveStateChanged | `(1 << 17)` | No—high volume |
| InputShowStateChanged | `(1 << 18)` | No—high volume |
| SceneItemTransformChanged | `(1 << 19)` | No—high volume |

For Ryuka scene following, subscribe at least to `Scenes`; add `General` for top-level lifecycle signals as needed, then correlate request responses with `CurrentProgramSceneChanged` [21].

---

## 6. Ryuka implementation cautions and unverified register

| Item to settle before coding | Status |
|---|---|
| Exact physical L336/stock-remote keycodes for `PROFILE_LOAD` on classic and direct `P.LOAD` workflows on Pro, plus timing and profile-slot numbering | **UNVERIFIED** from text sources; capture/verify on hardware [1][2][3] |
| ESPHome conversion of the wiki's checksum-elided 16-bit codes | **UNVERIFIED**; learn/receive proper address+command instead of guessing [3][23] |
| Permanent JTAG UART wiring, connector, terminal settings, responses, and reliability | **UNVERIFIED**; only commands and USB Blaster path are documented [1][2][42][43] |
| Native OSSC/OSSC Pro network API | None is documented. Do not invent one; any undocumented community bridge is **UNVERIFIED** [1][2] |
| End-to-end Zaparoo/Remote reachability through the intended Tailscale configuration and ACLs | **UNVERIFIED**; verify on hardware, and do not expose unauthenticated Remote casually [9][11][39] |
| Bryan's exact Extron model and selected Companion module | **UNVERIFIED** [18][34][37][38] |
| Profile-file compatibility across classic/Pro versions and devices | No general guarantee found—**UNVERIFIED**; use matching target firmware [1][2] |
| Companion current version | Verified v5.1.4 latest at source-check time; recheck release notes when upgrading an old configuration [20] |

## Sources

[1] https://junkerhq.net/xrgb/index.php/OSSC
[2] https://junkerhq.net/xrgb/index.php/OSSC_Pro
[3] https://junkerhq.net/xrgb/index.php/OSSC_L336
[4] https://github.com/marqs85/ossc/releases
[5] https://github.com/marqs85/ossc_pro/releases
[6] https://zaparoo.org/docs/core/api
[7] https://zaparoo.org/docs/core/api/methods
[8] https://zaparoo.org/docs/core/api/notifications
[9] https://zaparoo.org/docs/core/config/service
[10] https://raw.githubusercontent.com/wizzomafizzo/mrext/main/docs/remote-api.md
[11] https://mister-devel.github.io/MkDocs_MiSTer/advanced/network
[12] https://mister-devel.github.io/MkDocs_MiSTer/basics/saves
[13] https://mister-devel.github.io/MkDocs_MiSTer/advanced/mgl
[14] https://github.com/theypsilon/Update_All_MiSTer
[15] https://raw.githubusercontent.com/MiSTer-devel/Scripts_MiSTer/master/cifs_mount.sh
[16] https://companion.free/user-guide/v5.1/remote-control/http-remote-control
[17] https://companion.free/user-guide/v5.1/config/triggers
[18] https://bitfocus.io/connections/extron-dxp
[19] https://bitfocus.io/connections/obs-studio
[20] https://github.com/bitfocus/companion/releases
[21] https://raw.githubusercontent.com/obsproject/obs-websocket/master/docs/generated/protocol.md
[22] https://github.com/obsproject/obs-websocket
[23] https://esphome.io/components/remote_transmitter
[24] https://www.home-assistant.io/integrations/broadlink
[25] https://bitfocus.io/connections/generic-tcp-udp
[26] https://companion.free/user-guide/v5.1/config/surfaces
[27] https://raw.githubusercontent.com/wizzomafizzo/mrext/main/MIGRATE.md
[28] https://zaparoo.org/docs/platforms/mister
[29] https://github.com/MiSTer-devel/Wiki_MiSTer/wiki/Folders-and-File-naming
[30] https://github.com/MiSTer-devel/NES_MiSTer
[31] https://mister-devel.github.io/MkDocs_MiSTer/cores/paths
[32] https://companion.free/user-guide/v5.1/getting-started/Installation
[33] https://companion.free/user-guide/v5.1/remote-control/tcp-udp
[34] https://bitfocus.io/connections/extron-smx
[35] https://companion.free/user-guide/v5.1/remote-control/rest-api
[36] https://raw.githubusercontent.com/bitfocus/companion-surface-elgato-stream-deck/main/companion/HELP.md
[37] https://bitfocus.io/connections/extron-xtp-3200
[38] https://bitfocus.io/connections/extron-mmx-tcp
[39] https://raw.githubusercontent.com/wizzomafizzo/mrext/main/docs/remote.md
[40] https://zaparoo.org/docs/core/api/encryption
[41] https://shmups.system11.org/viewtopic.php?t=75148
[42] https://github.com/marqs85/ossc/releases/tag/v1.22
[43] https://github.com/marqs85/ossc_pro/releases/tag/v0.83
