# Ryuka: Extron CrossPoint Ultra 88 HVA and DXP 84 control reference

## Scope and source coverage

This is a programming reference for a host-side Python service, not a bench-test report. The CrossPoint command details below were checked against the full Extron-authored **CrossPoint 450 Plus / CrossPoint Ultra / MAV Plus User Guide, 68-521-20 Rev C (2010)**, available from a mirror, and Extron's current-hosted **Setup Guide, 68-521-50 Rev C (2019)**. A Rev F full-guide mirror was found but returned HTTP 403, so it was not used for command verification.[3][11][12]

For the DXP family, all **DXP 84 HDMI**, **DXP 84 HD 4K**, and **DXP 84 HD 4K PLUS** are separate hardware generations. The names below are the exact names in Extron's manuals. A **DXP 84 DVI Pro** also exists in the original DXP guide but is a DVI product, not an HDMI variant; the **DTP CrossPoint 84** is a different scaling presentation switcher and is outside this document.[5][26]

| Unit | Correct identity and important capability boundary |
|---|---|
| CrossPoint Ultra 88 HVA | 8×8 RGBHV/RGBS/component/composite-compatible analog video plus stereo audio matrix, part number `60-336-21`. IP Link Ethernet is **standard**, not optional; Extron says all Ultra models include front-panel, RS-232/422, and IP Link control.[2][3] |
| DXP 84 HDMI | Original 8×4 HDMI matrix, part `60-881-01`, HDMI 1.3 generation, up to 1080p or 1920×1200 at 60 Hz and 6.75 Gbps. It has no de-embedded audio outputs and no USB control port.[5][22] |
| DXP 84 HD 4K | 8×4 4K matrix, part `60-1494-01`, HDMI 1.4/HDCP 1.4, 10.2 Gbps; 4K at 30 Hz with 4:4:4 or 60 Hz with 4:2:0. It adds two analog and two S/PDIF de-embedded outputs, front mini-USB, and richer signal/HDCP/EDID commands.[1][21] |
| DXP 84 HD 4K PLUS | Current 8×4 generation, part `60-1494-21`, HDMI 2.0b up to 18 Gbps and 4K/60 4:4:4, currently documented as HDCP 2.3. It has two analog and two S/PDIF de-embedded outputs and front mini-USB.[23][26] |

**Do not silently treat “DXP 84 HD” as a complete model name.** Identify the rear-panel label or query the part number with `N` before selecting EDID, audio, or preset behavior.

---

## 1. Byte and notation conventions used below

- `ESC` means byte **hex `1B`**, not the three ASCII letters `E`, `S`, `C`.
- `CR` means carriage return, **hex `0D`**. `CRLF` means **hex `0D 0A`**.
- In the Extron PDFs, `E` or `W` is the escape-key glyph, `}` is command-side CR, and `]` is response-side CRLF. These PDF glyphs have been converted to the unambiguous notation above.[1][3]
- Simple routing/mute/query commands require no special start or end character. Extended escape-sequence commands end in `CR`. Device responses end in `CRLF`. Sending one command and reading its complete response before the next is the safest service implementation.[1][3]
- Numbers can be unpadded on older models, but responses are commonly padded. For example, the documented response to `1*3!` is `Out03 In01 All`; do not write a parser that requires exactly two digits everywhere. In verbose modes 2/3, query responses become tagged forms such as `Out03 In01 All`, while untagged queries can return only `01`.[1][3]
- Do not send spaces between the ASCII tokens shown inside a command, except spaces that are actually part of a name or password.

### Shared verbose-mode command

For every unit covered here, use:

```text
ESC3CVCR
```

Bytes: `1B 33 43 56 0D`. Expected acknowledgement: `Vrb3` followed by CRLF.[1][3][26]

| Mode | Meaning | Why it matters |
|---|---|---|
| `0` | Clear/no unsolicited notices; default on Telnet/LAN | Queries are shorter, but front-panel changes can be missed. |
| `1` | Unsolicited change notices; default on older serial connections | Receive notices, but many queries return an untagged value. |
| `2` | Tagged query responses, without enabling unsolicited notices | Use only if events are handled elsewhere. |
| `3` | Unsolicited notices **and** tagged query responses | Best default for a Python state machine. |

Query the current setting with the actual wire command **`ESCCVCR`** (bytes `1B 43 56 0D`).[1][3]

---

# 2. CrossPoint Ultra 88 HVA

## 2.1 Physical control ports

| Interface | Connector and defaults | Configuration / relevance to Ryuka |
|---|---|---|
| Rear Remote serial | Female DE-9, bidirectional RS-232 **or RS-422**. RS-232 pinout is device `2=Tx`, `3=Rx`, `5=GND`; RS-422 is `2=Tx−`, `3=Rx−`, `5=GND`, `7=Rx+`, `8=Tx+`. Default is **9600 baud, 8 data bits, no parity, 1 stop bit, no flow control** (`9600 8-N-1`).[3] | Baud can be 9600, 19200, 38400, or 115200. SIS framing can also change parity, data bits, stop bits, and flow control. Extron recommends leaving the port at 9600.[3] |
| Front Configuration serial | RS-232-only **2.5 mm TRS mini-jack**. Extron cable `70-335-01` maps TRS tip to computer Rx / DE-9 pin 2, ring to computer Tx / pin 3, sleeve to ground / pin 5. Same default 9600 8-N-1.[3] | Independent of the rear port; both can be active simultaneously. Its protocol is changed through SIS rather than through the rear-port front-panel procedure.[3] |
| IP Link Ethernet | Rear RJ-45, 10/100Base-T. **Standard on the Ultra 88 HVA.** Telnet SIS on TCP **23** (configurable) and factory-installed HTML pages. Defaults: **192.168.254.254**, subnet **255.255.0.0**, gateway **0.0.0.0**, DHCP off.[2][3] | HTTP and Telnet share a documented total of **200 TCP connections**. Current setup guide says factory passwords are the **device serial number**; a complete reset leaves no password. The CrossPoint web login requires a password only, **no username**.[3][12] |
| USB | **None documented.** The manual lists two serial ports and LAN control only.[3] | For a host without native serial, use Ethernet or a supported USB-to-RS-232 adapter. |

## 2.2 Routing, untying, and querying ties

The normal response is shown after each command; every response below is followed by CRLF.[3]

| Operation | Command | Response / notes |
|---|---|---|
| Video+audio tie | `1*3!` | `Out03 In01 All`: input 1 to output 3. |
| RGBHV-only tie | `10*4&` | `Out04 In10 RGB`. `&` and `%` are interchangeable on this matrix. |
| Video-only tie | `7*5%` | `Out05 In07 Vid`. Use this to leave the existing audio route alone. |
| Audio-only tie | `24*04$` | `Out04 In24 Aud`. For Ryuka's eight-input unit, substitute an input from 1–8. |
| Untie one output | `0*3!` | Input `0` means untied; use `%` or `$` instead to clear only video or audio. **This is a write, not a query.**[3] |
| Tie input to every output | `5*!`, `5*%`, `5*$` | Video+audio, video-only, audio-only respectively. `0*!` therefore unties every output for video+audio and is destructive. |
| Query both levels on output 3 | `3!` | Untagged: tied input number, `00` if untied. Tagged: `Out03 In<nn> All`. |
| Query video on output 3 | `3%` or `3&` | Untagged: tied video input. Tagged: `Out03 In<nn> Vid` (or RGB form). |
| Query audio on output 3 | `3$` | Untagged: tied audio input. Tagged: `Out03 In<nn> Aud`. |
| Query all 16 video positions | `ESC0*1*1VCCR` | Preset `0` means current configuration; the response contains 16 input positions ending `Vid`. The 88 uses the first eight; other models can use `--` placeholders. |
| Query all 16 audio positions | `ESC0*1*2VCCR` | Same structure ending `Aud`. |
| Quick multiple ties | `ESC+Q3*4!3*5%3*6$CR` | Acknowledged as `Qik`; makes the listed video+audio, video-only, and audio-only ties as one quick-tie operation. |

A service should not confuse the `Out01 In03 All` response format with a request. Requests are terse (`1*3!`, `3!`, `0LS`), while `Out...` is a response/tag produced by the switcher.[3]

## 2.3 Presets, names, lockout, and information queries

| Operation | Command and expected response | Constraints |
|---|---|---|
| Save current ties as global preset 9 | `9,` → `Spr09` | The command character is a comma. |
| Recall global preset 5 | `5.` → `Rpr05` | The command character is a period. Recalling an unsaved preset returns `E11`. |
| View preset 4, video | `ESC4*1*1VCCR` | Use preset `0` for current ties. |
| Name preset 1 `Security 1` | `ESC1,Security 1NGCR` → `Nmg01,Security 1` | 12 characters maximum. Read with `ESC1NGCR`. |
| Name input 1 `Podium cam` | `ESC1,Podium camNICR` → `Nmi01,Podium cam` | 12 characters maximum. Read with `ESC1NICR`. |
| Name output 1 `Main PJ1` | `ESC1,Main PJ1NOCR` → `Nmo01,Main PJ1` | 12 characters maximum. Read with `ESC1NOCR`. |
| Lock everything | `1X` → `Exe1` | Executive lock mode 1. |
| Lock advanced functions only | `2X` → `Exe2` | Basic front-panel operation remains available. |
| Unlock | `0X` → `Exe0`; query with `X` | Returns lock mode 0, 1, or 2. |
| Matrix dimensions | `I` | HVA response form is `V08X08 A08X08`; the separator is a space on the wire. |
| Part number | `N` | Expected part for this model is `60-336-21`. |
| Controller firmware | `Q` | Example manual response is `1.23`. |
| Detailed firmware set | `0Q` | Returns Ethernet firmware, controller firmware, and any updated firmware; `*` identifies the running update. |
| Voltage/temp/fan/power status | `S` | Multi-field status response; useful for health monitoring. |

The Ultra 88 has **32 global presets** through SIS. Up to 20 can be selected from this model's front-panel buttons; presets beyond the front-panel range remain accessible by serial or Ethernet.[3]

If directly writing a preset instead of saving current ties, clear it first (`ESC+9P0*!CR`) and then write it (`ESC+9P<ties>CR`). Otherwise old ties not overwritten by the new command remain in the preset. Direct preset writes can time out with `E17`.[3]

## 2.4 Audio gain, output volume, and mutes

| Operation | Command | Range / response |
|---|---|---|
| Set input 1 gain to +2 dB | `1*2G` | `In01 Aud+02`; gain range is 0–24 dB. Uppercase `G` sets positive gain. |
| Attenuate an input | `<input>*<1–18>g` | Lowercase `g` is required when setting attenuation; input range is −18 to +24 dB overall. `G` and `g` are case-sensitive here. |
| Increment / decrement input gain | `5+G`, `7-G` | Adjusts in 1 dB steps. Query with `5G`; example negative response is `-02`. |
| Mute / unmute audio output 3 | `3*1Z`, `3*0Z` | `Amt03*1` / `Amt03*0`; query with `3Z`. |
| Mute / unmute every audio output | `1*Z`, `0*Z` | `Amt1` / `Amt0`. |
| Mute / unmute video output 3 | `3*1B`, `3*0B` | `Vmt03*1` / `Vmt03*0`; query with `3B`. |
| Mute / unmute every video output | `1*B`, `0*B` | `Vmt1` / `Vmt0`. |
| Set output 1 volume to step 50 | `1*50v` | `Out01 Vol50`: 79% of maximum / 14 dB attenuation. Volume scale is `0–64`, default `64=0 dB`; step 1 is special, with a 22 dB jump from step 0. |
| Change / query output volume | `1+V`, `1-V`, `1V` | One step up/down or raw 0–64 query. |
| View all output mutes | **`ESCVMCR`** (bytes `1B 56 4D 0D`) | One digit per output: `0=none`, `1=video`, `2=audio`, `3=both`; tagged form begins `Mut` in modes 2/3. |

All commands and ranges in this table come directly from the Ultra/MAV command and volume tables.[3]

## 2.5 Signal presence and console power-on detection

**Supported: DSVP (Digital Sync Validation Processing).** The Ultra scans sync inputs and exposes both presence and rates.[2][3]

| Query | Response and use |
|---|---|
| `0LS` | One presence digit per input, beginning with input 1: `0=no input detected`, `1=input detected`. For the 88, parse eight digits. This is the cheapest console-on detector. |
| `2LS` | Horizontal then vertical frequency for input 2. Manual example: `031.50,060.00` = 31.50 kHz / 60.00 Hz. Absence or an inapplicable rate is `000.00,000.00`.[3] |

**Important limitation:** no Telnet DSVP-specific event is listed among the switcher-initiated messages. The HTML DSVP page is explicitly a snapshot refreshed every 30 seconds, so the robust service design is to poll `0LS`, then query `<input>LS` only for newly active inputs. Extron does support e-mail events for input fail/missing and fixed/restored states, but that is a notification mechanism, not a documented low-latency Telnet push stream.[3]

## 2.6 Unsolicited messages and resynchronization

In verbose 1 or 3, Telnet can report front-panel operations and SIS changes made from other sockets or serial. Relevant messages include:[3]

| Event | Message | Service action |
|---|---|---|
| Front-panel routing change | `Qik` | Re-read ties; this does not contain the complete new matrix. |
| Front-panel preset saved / recalled | `Spr<nn>` / `Rpr<nn>` | Update saved-preset metadata or refresh all ties after recall. |
| Input audio level changed | `In<nn> Aud<xx>` | Update that input's level. |
| Output volume changed | `Out<nn> Vol<xx>` | Update that output's volume. |
| Video/audio mute changed | `Vmt<nn>*<0|1>` / `Amt<nn>*<0|1>` | Update mute state. |
| Executive lock changed | `Exe<0|1|2>` | Update lockout state. |

On connect, do not assume cached state. Send `I`, `N`, `Q`, `0LS`, and both current-configuration VC queries, then enable verbose 3. Reconnect and repeat after a timeout.[3]

## 2.7 CrossPoint gotchas

- **Five-minute idle disconnect:** default is 300 seconds (`TC` value 30 in ten-second units). Extron recommends issuing `Q` periodically or reconnecting after long idle periods. A 60-second `Q` heartbeat is a conservative implementation choice.[3][12]
- **Connection ceiling:** 200 HTTP+Telnet sockets total. At the ceiling, new sockets are refused silently in the connection section even though `E26` also exists in the error table. Keep one long-lived socket per unit.[3]
- **Passwords:** the Telnet prompt is `Password:` and expects the administrator or user password plus CR; success is `Login Administrator` or `Login User`. Repeated bad passwords redraw the prompt. The current setup guide identifies the factory password as the serial number and reset clears it.[3][12]
- **Timeout command:** current-port timeout is `ESC0*<units>TCCR`; query with `ESC0TCCR`; global IP default uses `ESC1*<units>TCCR` / `ESC1TCCR`. Units are 10 seconds.[3]
- **Errors:** `E01` bad input, `E10` invalid command, `E11` bad/unsaved preset, `E12` bad output, `E13` out of range, `E14` invalid for configuration, `E17` direct-preset-write timeout, `E21` bad room, `E22` busy, `E24` privilege violation, `E25` device absent, `E26` too many connections, `E28` bad filename.[3]
- **Privilege:** users can view/read, create ties and presets, and mute, but configuration tasks such as IP/password changes require administrator privileges. Do not automatically retry `E24` as if it were a transient failure.[3]

---

# 3. DXP 84 family control

## 3.1 Physical control by generation

| Feature | DXP 84 HDMI | DXP 84 HD 4K | DXP 84 HD 4K PLUS |
|---|---|---|---|
| Rear RS-232/422 | Female DE-9, RS-232 or RS-422. RS-232 `2=Tx`, `3=Rx`, `5=GND`; RS-422 `2=Tx−`, `3=Rx−`, `5=GND`, `7=Rx+`, `8=Tx+`. Default 9600 8-N-1, no flow control; selectable baud up to 115200.[5][22] | **Not the same connector:** rear 3-pole 3.5 mm captive-screw RS-232 only, `1=Tx`, `2=Rx`, `3=GND`, crossed Tx↔Rx to host. Default 9600 8-N-1; other baud/framing settings configurable.[1][21] | Same 3-pole captive-screw RS-232 and defaults as HD 4K. SIS exposes 9600/19200/38400/115200, 7/8 data bits, 1/2 stop bits, and odd/even/none/mark/space parity.[26] |
| Additional local control | Front **2.5 mm TRS RS-232**, same 9600 8-N-1; optional cable `70-335-01`, tip Tx, ring Rx, sleeve GND. No USB.[5][22] | Front **USB mini-B**, USB 2.0 low speed for SIS, PCS, firmware. A dedicated Extron USB driver is documented for Windows; Linux/macOS class-driver behavior is **UNVERIFIED** and should be tested before choosing it over LAN.[1][21] | Same front **USB mini-B** for SIS/PCS/firmware. Front USB and rear serial can be active simultaneously; first command received is handled first. Linux/macOS driver behavior is **UNVERIFIED**.[26] |
| Ethernet | Standard RJ-45, 10/100, Telnet TCP 23 and embedded HTML. Default **192.168.254.254 / 255.255.0.0 / 0.0.0.0**, DHCP off.[5][22] | RJ-45, 10/100, embedded HTML, Telnet; protocol list also includes HTTPS, SSH, SFTP, SNMP and others. Same default IP and DHCP off.[1][21] | RJ-45, embedded HTML, Telnet TCP **23**, and current manual explicitly documents **SSH on TCP 22023**. Same default IP; full reset disables DHCP.[26] |
| Password behavior | Factory password for all accounts is device serial number; absolute reset clears to no password. Case-sensitive.[5] | Same serial-number default and reset behavior; web UI accepts username `user` or `admin`.[1] | Same serial-number default and reset behavior; web UI accepts `user` or `admin`.[26] |
| Web/Telnet capacity | Up to 200 total HTTP/Telnet TCP connections; five-minute default idle timeout.[5] | Same 200 total and five-minute default.[1] | Same 200 total and five-minute default.[26] |

Use LAN SIS as the portable common denominator. An old DXP HDMI's two serial ports are useful fallbacks, but it has no USB connector to plug directly into the rack host.[5][22]

## 3.2 Routing commands shared by all three generations

The following syntax is common across all three manuals; the **safe common video character is `%`**, because `&` is shown as an RGB alias on the original and some later revisions.[1][5][26]

| Operation | Command | Notes |
|---|---|---|
| Video+audio tie | `1*3!` | Input 1 to output 3, response form `Out03 In01 All` (padding varies by model/revision). HDMI plus associated audio where supported. |
| HDMI/video-only tie | `7*5%` | `Out05 In07 Vid`; leaves audio breakaway alone. |
| Audio-only tie | `6*4$` | `Out04 In06 Aud`; controls separate audio outputs on 4K models. On 4K PLUS, independent audio-only routing is specifically **audio output 2 only** for the 44/84/88 series.[26] |
| Untie one output | `0*4!` | Example PLUS response is `Out4 In0 All`. Use `%` for only video or `$` for only audio. **Do not use this as a status query.** |
| Route to all outputs | `5*!`, `5*%`, `5*$` | `0*!` unties all outputs for video+audio; this is not a read. |
| Query output 3 all/video/audio | `3!`, `3%`, `3$` | Untagged: input number. Tagged modes 2/3: `Out03 In<n> All/Vid/Aud`. |
| Current video configuration | `ESC0*1*1VCCR` | Preset 0 is current state. Returns input positions, then `Vid`, normally padded to 16 positions with `--` for non-existent outputs. |
| Current audio configuration | `ESC0*1*2VCCR` | Same concept ending `Aud`; on the 84, only physical de-embedded output positions are meaningful. |
| Quick ties | `ESC+Q<tie><tie>...CR` | Allows multiple tie operations in one extended command and returns `Qik`. Use the exact examples in the target generation's manual when constructing de-embedded-audio quick ties. |

## 3.3 Presets, names, lockout, and identity queries

| Operation | Command | Generation-specific behavior |
|---|---|---|
| Save / recall global preset | `9,` / `5.` | Responses `Spr09` / `Rpr05`; unsaved recall gives `E11`. |
| View a global preset | `ESC4*1*1VCCR` (video), `ESC4*1*2VCCR` (audio) | Use `0` for current configuration. |
| Global preset capacity | Same save/recall syntax | **DXP 84 HDMI: 32** via SIS. **DXP 84 HD 4K: 16. DXP 84 HD 4K PLUS: 16.** Front-panel count can be lower on older models even though all 32 are available via remote commands.[1][5][26] |
| Name input | `ESC1,Podium camNICR` | Original: 12 chars; 4K/PLUS: up to 16 chars. Query: `ESC1NICR`; response tagged `Nmi...` in modes 2/3. |
| Name output | `ESC1,Main PJ1NOCR` | Same length limits; query `ESC1NOCR`. |
| Name global preset | `ESC1,Security 1NGCR` | Same length limits; query `ESC1NGCR`. |
| Lock / query front panel | `1X`, `2X`, `0X`, `X` | Mode 1 is complete lockout; mode 2 permits only basic tie/preset functions; mode 0 unlocks. |
| Matrix dimensions | `I` | Example 8×4 PLUS guide response is `V08X04 A08X02` because it has two de-embedded audio outputs. |
| Part number | `N` | Use it to distinguish physical generations; do not infer it just from matrix size. |
| Firmware | `Q`, `0Q`, and on 4K/PLUS `*Q` | `Q` is short version, `0Q` detailed firmware set, `*Q` firmware and build. |
| Model name on PLUS | `1I` | Returns `DXP 84 HD 4K Plus` for the 84; `2I` returns the series description; `19i` returns serial number.[26] |

All command forms above appear in the respective command tables.[1][5][26]

## 3.4 Audio levels and mutes: generation differences matter

| Capability | DXP 84 HDMI | DXP 84 HD 4K / HD 4K PLUS |
|---|---|---|
| HDMI video mute | `3*1B` / `3*0B`; all outputs `1*B` / `0*B` | Same basic idea, but later models also allow `2=video and sync mute` with `<output>*2B`. Query `<output>B`.[1][5][26] |
| Audio mute | `3*1Z` / `3*0Z`; all `1*Z` / `0*Z`; query `3Z` | Later syntax is `<output>*<mask>Z`. On the 84, outputs 1–2 accept mask 0–7: `1=HDMI`, `2=analog`, `4=S/PDIF`, `3=HDMI+analog`, `7=all three`. Outputs 3–4 are HDMI-only and use mask 0/1. Global mute is `1*Z` and global unmute is `0*Z`.[1][26] |
| Input gain/attenuation | **Not documented** as adjustable | Later models expose input attenuation from −20 to 0 dB and query with `<input>G`. Current PLUS command grammar is `<input>*-<00–20>G`; use the model's exact attenuation sign convention and handle `E13` for invalid values.[1][26] |
| Output volume | **Not documented:** there are no separate analog/S/PDIF outputs | Later analog and S/PDIF outputs support `<output>*<0–100>V`, `<output>+V`, `<output>-V`, `<output>V`. 100 is default. Current PLUS documents approximately 1.28 dB steps and MKP alternate range 0–64. This does not create a volume control for the original HDMI unit.[1][26] |
| Audio routing | Audio follows HDMI; `$` is still present in the shared matrix grammar | Both 4K models have analog/S/PDIF breakaway. **PLUS restriction:** output 1 always follows its video input; only analog and S/PDIF **output 2** can independently break away. High-bit-rate input audio should be muted at S/PDIF outputs.[26] |

### Concrete PLUS mute examples

These are direct substitutions into the PLUS row `<output>*<mask>Z`, not additional protocols:

- `3*1Z`: mute HDMI audio on output 3.
- `2*7Z`: mute HDMI, analog, and S/PDIF audio associated with output 2.
- `2*0Z`: unmute those paths.[26]

## 3.5 Signal presence / input sync detection

**All three generations support an all-input `0LS` query. Use polling for deterministic console detection.** The bitmap encoding changed between the original and 4K families.[1][5][26]

| Model | Command | Bitmap encoding | Extra signal information |
|---|---|---|---|
| DXP 84 HDMI | `0LS` | One digit per input, starting at input 1: **0=no sync, 3=signal present**. Do not interpret presence as Boolean without converting `3` to true. | No per-input sync-rate query equivalent to the analog CrossPoint `<input>LS` was found in this generation's DSVP table. Tagged example is `IN0 00000000` in verbose 2/3.[5] |
| DXP 84 HD 4K | `0LS` | One digit per input: **0=no signal, 1=input signal detected**. Tagged response in modes 2/3 is `Frq00 <bitmap>`. | `<input>*\` (input number, asterisk, backslash) queries input video format: 0=no signal; DVI RGB444, HDMI RGB444 full/limited, HDMI YUV 444 or 422 variants.[1] |
| DXP 84 HD 4K PLUS | `0LS` | Same **0/1** encoding and `Frq00` tagged form as HD 4K. | Also supports input-format query and `Reconfig` when the selected input frequency changes. Current verbose notes explicitly mention unsolicited value/setting changes resulting from a signal change, but `0LS` polling remains the simpler deterministic implementation.[26] |

`HplgO<n>` is an **output** hot-plug notice, not an all-input console power event. It should trigger status/HDCP re-evaluation of a display path, not be treated as a replacement for the `0LS` input bitmap.[1][26]

## 3.6 DXP presets, verbose notices, and resync behavior

Common device-generated messages are `Qik` (front-panel routing), `Rpr<n>` and `Spr<n>` (preset recall/save), output mutes, `Exe<n>` (lock mode), and `HplgO<n>` (output hot plug). PLUS additionally documents `Reconfig` for selected-input frequency changes and general signal-driven unsolicited notices.[1][5][26]

Recommended event policy:

1. Enable verbose 3.
2. On `Qik`, re-read all current ties. Do not assume a fixed route follows from the event alone.
3. On `Rpr`, re-read ties and relevant names, because a preset recall changes current state.
4. On `Reconfig`, query `0LS` and the affected input's format.
5. On timeout/reconnect, obtain identities and all state again rather than replaying stale state.

## 3.7 DXP gotchas and errors

- **No required command suffix on simple SIS:** responses are CRLF; extended escape commands end in CR. Do not build a parser around one response per TCP packet, because packet boundaries can split or join commands. The manuals describe a character stream, not a datagram protocol.[1][5]
- **Five-minute idle timeout:** send `Q` more frequently than every 300 seconds or reconnect on demand. Port timeout is in 10-second units, default 30. Use `ESC0TCCR` to inspect the current socket value.[1][5][26]
- **200 shared connections:** keep the Python service as the single owner of one Telnet socket per matrix rather than opening a socket for every Stream Deck action.[1][5][26]
- **`E17` changed meaning:** CrossPoint/original DXP uses it for a direct-global-preset-write timeout; PLUS uses it for an invalid command for the signal type. PLUS uses `E18` for system/command timeout.[3][5][26]
- **Other common errors:** `E01/E12` invalid input/output, `E10` invalid command, `E11` invalid or unsaved preset, `E13` invalid value, `E14` unavailable for this configuration, `E21` room, `E22` busy, `E24` privilege, `E25` absent device, `E26` connection limit, `E28` filename/missing file. Original DXP additionally lists `E30` hardware failure and `E31` invalid port pass-through break.[1][5]
- **Preset direct writes are not replacements unless cleared first.** Clear old ties or old entries can remain. Prefer saving a known-good current configuration as a preset for the one-button workflows.[1][3][26]
- **Leading-zero and tagged-response variance:** accept `Out3`, `Out03`, bare `3`, and bare `03` numerically. Tagged verbose responses are easier to associate with a query, but asynchronous messages can still arrive between a command and its response.[1][3][26]

---

# 4. EDID and HDCP for OLED + capture-card output

## 4.1 Model-specific EDID controls

| Generation | EDID slots and commands | Practical meaning |
|---|---|---|
| DXP 84 HDMI | Assign an EDID reference to an input with `ESCA<input>*<slot>EDIDCR` (actual wire has no spaces: `ESC` + `A` + input + `*` + slot + `EDID` + `CR`). Query with `ESCA<input>EDIDCR`. Slots 1–4 reference outputs 1–4, 9–36 are factory EDIDs, 37–40 are user EDIDs. Default reference **32 = 720p60, 2-channel audio**. Only output 1's EDID can be saved into user slots 37–40 with `ESCS<37–40>EDIDCR`. Export/import uses 256-byte binary blocks.[5] | Slot 33 = 1080p60 multichannel audio; 34 = 1080i60 2-channel; 35 = 1080p50 2-channel; **36 = 1080p60 2-channel**. Thus `ESCA36*EDIDCR` is the documented all-input command pattern for the latter, not a recommendation to apply blindly. |
| DXP 84 HD 4K | `ESCA<input>*<slot>EDIDCR` assigns; query with the corresponding view command. On an 84, **1–17 are factory**, **18–21 are sink EDID slots from outputs 1–4**, **26–33 are user-loaded**. Default **9 = 720p60 2-channel**; slot **11 = 1080p60 2-channel**, slot **16 = 1080p60 S/PDIF**, slot **12/17 = 4K30 2-channel or S/PDIF**. Save output EDID to a custom slot with `ESCS<output>*<slot>EDIDCR`.[1] | Per-input assignment lets MiSTer and each scaler have a different fixed EDID. Output EDID can be captured from either the TV or capture sink and then explicitly selected. |
| DXP 84 HD 4K PLUS | Inputs 1–8 are editable EDID stores, default populated with `EXN_HDMI_1080p60_2Ch.bin`; **9–12 are automatically populated sink-EDID copies from outputs 1–4**. Current commands view input EDID hex with `ESCR<input>EDIDCR`, view native resolution/rate with `ESCN<input>EDIDCR`, and import/export with `ESCI<slot>,<filename>EDIDCR` / `ESCE<slot>,<filename>EDIDCR`. PCS assigns automatic/manual EDID behavior.[26] | The PLUS guide does **not** present the older `EdidA` slot-assignment command. Use PCS to populate a particular input store or import a `.bin` into that store; do not send the HD 4K assignment syntax just because both are DXP matrices. |

**No generation documents a lowest-common-denominator EDID merge across the OLED and capture card.** EDID Minder presents a display EDID to every source even when it is not currently routed, but the target input has one assigned EDID at a time. This is especially important when one source is fanned out to two sinks with different resolution, refresh, HDR, and audio capabilities.[5][26]

## 4.2 HDCP behavior and capture

- On 4K/PLUS, per-input **HDCP Authorized Device** makes that input appear HDCP-capable or not to the source. Setting 0 blocks encryption and is useful only for sources/content that do not require protection; Extron explicitly states protected material is not passed in non-HDCP mode. The default setting is 1.[1][26]
- Command: `ESCE<input>*<0|1>HDCPCR`; query with `ESCE<input>HDCPCR`. Input HDCP status is queried with `ESCI<input>HDCPCR` or all inputs with `ESCIHDCPCR`.[1][26]
- 4K/PLUS output mode defaults to **Auto / follow input**; command `ESCS<output>*0HDCPCR` selects Auto, `ESCS<output>*1HDCPCR` forces always encrypt. Query with `ESCS<output>HDCPCR`; inspect sink status with `ESCO<output>HDCPCR` or all outputs with `ESCOHDCPCR`.[1][26]
- On the original DXP HDMI, the manual documents per-input authorization and input/output HDCP status, not the later output Auto/On controls. If a source requires HDCP, its authorization must remain on.[5]
- **A DXP is not an HDCP stripper.** On HD 4K, protected content sent to a non-compliant sink produces a full-screen green notification. Current PLUS has configurable green (default) or black notification. This tells you the protected picture cannot be viewed; it does not make an unsupported capture path legal or functional.[1][26]

### Ryuka configuration guidance

1. **Start with unencrypted MiSTer/scaler content.** If a source unnecessarily encrypts everything when it sees an HDCP sink, disabling authorization on that one input can prevent unnecessary encryption. Do not disable it on an input that must carry protected content.[1][26]
2. **Give each source a mutually useful fixed EDID.** For 1080p60 stereo work, original slot 36 and HD 4K slot 11 are 1080p60/two-channel references; the PLUS default input store is already 1080p60/two-channel. The actual OLED and capture-card modes are **UNVERIFIED**, so confirm both sinks accept that timing before locking every source to it.[1][5][26]
3. **Do not assume the TV's EDID is right for capture.** A TV may advertise HDR, high refresh, and multichannel formats the capture card cannot ingest. Use per-input fixed EDIDs, or capture the intended sink EDID into a user/reference slot and test each source independently. Actual card capabilities are **UNVERIFIED**.
4. **Monitor both status planes.** Poll `0LS` for signal presence and use the input/output HDCP queries to distinguish “no console signal” from “signal exists but HDCP negotiation/authorization failed.” On 4K/PLUS, output status distinguishes no sink, non-HDCP sink, capable but not encrypted, and actively encrypted sinks.[1][26]
5. **Use video-only ties for independent audio paths.** If capture and listening audio are not meant to follow the same route as the OLED, use `%` for the HDMI route and `$` only for the supported de-embedded audio route. On the 84 PLUS, the independent de-embedded breakaway is output 2; output 1 follows video.[26]

---

# 5. Existing software and what is reusable

## 5.1 Bitfocus Companion

| Module | What it actually supports | Unit applicability and limitations |
|---|---|---|
| **`extron-dxp`** — `bitfocus/companion-module-extron-dxp` | Telnet port 23, optional password login and 60-second heartbeat. Actions: input→output with `!/%/$`, input→all, save preset, recall preset.[6][20] | Basic commands are also valid CrossPoint syntax, so it can be a **basic route/preset starting point** for the Ultra 88, but Ultra compatibility is not claimed or hardware-tested by that module. CrossPoint-specific support is **UNVERIFIED**. No route variables/feedbacks, DSVP polling, EDID, HDCP, or verbose-state sync in `index.js`. Its HELP calls for no password and warns of the default five-minute timeout, while source does have a password field and heartbeat.[6][20] |
| **`extron-dxp-hd-4k-plus` v1.0.0**, inspected at commit `aa6533f` | Advertises variable matrix sizes, routes, save/recall, disconnect, info, front-panel lock, volume/mute, labels, route feedback and variables.[7] | **Do not deploy this revision unmodified.** Source issues are itemized below. It is specifically for 4K PLUS, not the CrossPoint or earlier DXP generations. |
| CrossPoint Ultra-specific Companion module | None was found in the Bitfocus/web searches used for this research. | **UNVERIFIED** that no third-party module exists elsewhere. The legacy generic DXP module is the only Bitfocus module found whose core commands directly overlap this analog matrix. |

### Source-verified defects in `extron-dxp-hd-4k-plus` commit `aa6533f`

- On connection and for **Get Routing Status**, it sends `0*!`; the Extron manual defines this as an all-output audio/video **untie**, not a read. Connecting can therefore disrupt current routing. Replace status reads with the documented per-output queries or `ESC0*1*1VCCR` and audio equivalent.[10][18][19]
- Its **Set Audio Volume** constructs `<volume>*<output>V` after converting percentage to 0–64; 4K PLUS expects `<output>*<level>V`, normally in 0–100 (or MKP mode). Operands and range are wrong.[19][26]
- Its mute action sends `<output>*Z` or lowercase `*z`; the manual requires mute mask 0/1 or 0–7, e.g. `<output>*7Z`. Its “Reset Device” sends `1Z`, which is not a documented reset sequence.[19][26]
- It permits presets 1–32 for every selected model, but the DXP 84 PLUS supports 1–16.[19][26]
- Its configuration has no password field or banner login state machine and does not enable verbose 3. Its list also names 6×6 and 12×12 models absent from Extron's current PLUS model list (42/44/84/88/168/1616).[18][26]

## 5.2 Python, Home Assistant, and other open-source controllers

| Project | Fit for Ryuka |
|---|---|
| `zombielinux/pyextron` | A synchronous Telnet library explicit for **MAV88 audio/composite**, not a general DXP or Ultra driver. The Home Assistant discussion says it was experimental and no HA integration had been built. Not a verified solution for this hardware.[9][15] |
| `Tycho-MEC/extron_mav` | Home Assistant custom integration using asyncio Telnet, per-output entities, tie reads/writes, optional password and configurable matrix dimensions. Its README claims possible operation with other SIS matrices but **hardware-verified only on MAV Plus 1616 SVA**, not CrossPoint Ultra or DXP. Separate audio levels, volume, custom names, and device-type identification remain roadmap items.[16] |
| `NitorCreations/pyextron` + `ha-extron` | Modern-looking asyncio packages, but their explicit supported devices are SSP 200 and SW HD 4K PLUS switchers, not DXP or CrossPoint. `ha-extron` similarly supports those basics only. Not a drop-in Ryuka backend.[8][25] |
| `Dartmouth-OpenAV/microservice-extron-sis` | Go-based OpenAV REST microservice with direct Telnet/SSH and a generic Matrix Switcher type. It is self-declared **work-in-progress Alpha**, so possible reusable connection code, not a validated model-complete DXP/CrossPoint driver.[17] |
| `6XGate/bridgecmdr` | Highly relevant retro-gaming controller for Extron CrossPoint plus Sony BVM/PVM systems. Its SIS driver sends a video `%` tie and an independent audio `$` tie over the connection; power operations are no-ops. Useful as working TypeScript protocol/UI prior art, but it is a Raspberry Pi touchscreen application, not a headless Python rack service. It does not implement the DSVP/sync-polling service Ryuka needs.[14][27] |
| `gabepar123/extron-crt-control-dynamic` | Browser-based dynamic CrossPoint controller that generates HTTP `?cmd=` requests and can be uploaded to the matrix web server. Supports video-only, audio-only, and combined ties plus optional clear-all. Limitations: static local configuration, assumes inputs carry both audio and video, no documented state/event synchronization. Good UI/HTTP prior art, not the preferred Telnet state machine.[13] |

**Bottom line:** there is no verified mature Python library in this source set that covers both units' identities, sync detection, generation-specific EDID/HDCP, and unsolicited state. BridgeCmdr is the most domain-relevant controller prior art; the legacy Companion DXP module is useful only as a small action-string reference. A purpose-built Python driver should own the socket, parser, and state cache.[8][14][20]

---

# 6. Recommended Python-service behavior

This is an implementation recommendation derived from the documented commands, not an additional Extron feature.

## 6.1 Startup

1. Open TCP 23 to the configured static IP. Read the banner through CRLF, handling the timestamp as a separate line.[3][26]
2. If `Password:` appears, send the appropriate password plus CR and require `Login Administrator` or `Login User` before continuing.[3][26]
3. Query `I`, `N`, and `Q` to select the correct generation-specific behavior. On PLUS also query `1I` and `19i`.[3][26]
4. Send the verbose-3 command bytes `1B 33 43 56 0D`; require `Vrb3`.[3][26]
5. Read all current ties (`!`, `%`, `$` per output or the two VC current-configuration queries), all mutes needed by the UI, and `0LS`.[3][26]
6. Start a `Q` heartbeat well below the five-minute timeout and an input sync poller. A one-second `0LS` interval is a practical starting point, not an Extron requirement.[3][26]
7. Serialize commands through one writer and demultiplex query responses from unsolicited messages by message content, not TCP packet boundaries.

## 6.2 State normalization

Keep separate state for:

```text
identity:       model, part number, firmware, matrix dimensions
routes:         video[input→output], audio[input→output]
signal:         per-input presence bitmap (plus CrossPoint rates when active)
audio:          input level/attenuation, output volume, output mute masks
configuration:  presets, names, front-panel lock
network:        authenticated, last response, last keepalive, reconnect count
hdmi (DXP):     per-input format, EDID assignment, HDCP status per input/output
```

Treat all of these as untrusted snapshots: a front-panel `Qik`, `Rpr`, disconnect, or reconnect invalidates relevant cached state.[3][26]

## 6.3 Safety rules for one-button switching

- Use `input*output!` only when audio+video should change together. Use `%` for HDMI/video only and `$` for independent audio breakaway.[3][26]
- **Never issue `0*!` during discovery or status refresh.** It clears the complete current matrix for video+audio.[3][26]
- Prefer documented presets for deterministic multi-output snapshots. Saving is `n,`; recalling is `n.`. Use 1–16 for the 84 4K/PLUS and 1–32 for the CrossPoint/original DXP HDMI.[1][3][26]
- After a preset recall, verify the resulting routes before triggering dependent OBS scenes. The switcher controls routing; it does not guarantee that the scaler, OLED, capture card, or OBS has settled.
- For capture/display failures, check `0LS`, HDCP status, and output hot-plug events separately before changing the route again.[1][26]

## 6.4 Remaining UNVERIFIED items

1. All literal protocol claims above are sourced, but no physical Ryuka unit was exercised during this research.
2. USB mini-B operation with native Linux/macOS drivers is not documented in the retrieved manuals; use Ethernet until tested.
3. Actual OLED/capture-card EDID and HDCP capabilities, including the capture card's accepted HDCP version, are unknown. The suggested 1080p60 stereo EDID is a reference starting point, not a compatibility guarantee.
4. Modern browser compatibility with the legacy embedded HTML pages was not tested. Telnet is the documented and more deterministic control path.
5. No CrossPoint Ultra-specific Companion module or mature cross-generation Python driver was found in the searched sources, but absence outside those sources is **UNVERIFIED**.

## Sources

[1] https://media.extron.com/public/download/files/userman/68-2759-01_EDXPHD4K.pdf — Extron DXP HD 4K Series User Guide, Rev E
[2] https://media.extron.com/public/download/files/brochure/crosspoint_ultra_series_revA.pdf — Extron CrossPoint Ultra Series brochure and specifications
[3] https://qed-productions.com/downloads/extron/crosspoint-ultra-88-user-manual.pdf — Extron CrossPoint 450 Plus / CrossPoint Ultra / MAV Plus User Guide, Rev C (mirror)
[5] https://media.extron.com/public/download/files/userman/68-1370-01_F_DXP_DVI_Pro_UG.pdf — Extron DXP DVI Pro and DXP HDMI Series User Guide, Rev F
[6] https://github.com/bitfocus/companion-module-extron-dxp/blob/master/HELP.md — Bitfocus Companion extron-dxp HELP
[7] https://github.com/bitfocus/companion-module-extron-dxp-hd-4k-plus — Bitfocus Companion extron-dxp-hd-4k-plus module
[8] https://github.com/NitorCreations/ha-extron — NitorCreations ha-extron
[9] https://community.home-assistant.io/t/extron-network-lan-serial-protocol/174595 — Home Assistant Extron LAN/serial protocol discussion
[10] https://media.extron.com/public/download/files/userman/68-2939-01_revQ.pdf — Extron DXP HD 4K PLUS User Guide Rev Q
[11] https://manuals.plus/m/1372665b629473439ca787524680932556dbb22c5ec88dd0b4dcd39880be414c.pdf — Extron CrossPoint Ultra / MAV Plus User Guide Rev F (mirror)
[12] https://media.extron.com/public/download/files/userman/68-521-50_C.pdf — Extron CrossPoint Ultra / MAV Plus Setup Guide Rev C
[13] https://github.com/gabepar123/extron-crt-control-dynamic — CRT-Control Dynamic for Extron CrossPoint
[14] https://github.com/6XGate/bridgecmdr — BridgeCmdr retro gaming AV controller
[15] https://github.com/zombielinux/pyextron — zombielinux pyextron Telnet library
[16] https://github.com/Tycho-MEC/extron_mav — Tycho-MEC Home Assistant Extron MAV integration
[17] https://github.com/Dartmouth-OpenAV/microservice-extron-sis — Dartmouth OpenAV Extron SIS microservice
[18] https://github.com/bitfocus/companion-module-extron-dxp-hd-4k-plus/blob/aa6533f01757e120e0d4b0122a34602bb87bb673/src/main.ts — DXP 4K PLUS Companion main source, inspected revision
[19] https://github.com/bitfocus/companion-module-extron-dxp-hd-4k-plus/blob/aa6533f01757e120e0d4b0122a34602bb87bb673/src/actions.ts — DXP 4K PLUS Companion actions source, inspected revision
[20] https://github.com/bitfocus/companion-module-extron-dxp/blob/bd828bb24dfcff5883af0dd2e40e1e059246d71f/index.js — Legacy Extron DXP Companion index.js, inspected revision
[21] https://media.extron.com/public/download/files/specs/dxp_hd_4k_ser_5377-D10.pdf — Extron DXP HD 4K Series specifications
[22] https://media.extron.com/public/download/files/specs/DXP_HDMI_Series_D12_060115.pdf — Extron DXP HDMI Series specifications
[23] https://www.extron.com/product/dxphd4kplus — Extron DXP HD 4K PLUS product page
[25] https://github.com/NitorCreations/pyextron — NitorCreations pyextron library
[26] https://media.extron.com/public/download/files/userman/68-2939-01_revR.pdf — Extron DXP HD 4K PLUS User Guide Rev R, May 2026
[27] https://github.com/6XGate/bridgecmdr/blob/42f0ede72e9597d4fe777e845e0b5389164f31b6/src/main/services/protocols/extronSis.ts — BridgeCmdr Extron SIS protocol source, inspected revision
