# DDJ System EQ

Turn a Pioneer / AlphaTheta **DDJ** controller into a system-wide **isolator
EQ and master fader** for everything Windows plays — YouTube, SoundCloud,
Spotify, games, anything — without launching rekordbox.

- **HI / MID / LOW** knobs of one mixer channel → 3-band EQ on your output
  device, with the two curves of a DJM-A9's *EQ CURVE* switch: **ISOLATOR**
  (−∞…+6 dB, bands drop out) or **EQ** (−26…+6 dB) — switchable from the tray.
- **4-band modes** with the channel-EQ figures of the Pioneer **DJM-V10** and
  Allen & Heath **Xone:96** / **Xone:92 Mk2**: the CFX knob becomes **LO**,
  LOW → **LO MID**, MID → **HI MID**, HI → **HI** (the DJ filter is off while
  a 4-band mode is selected).
- **Channel fader** → master volume (log taper, mute at the bottom).
- **CFX / FILTER knob** → DJ filter: left sweeps a low-pass down to 80 Hz,
  right sweeps a high-pass up to 8 kHz, centre is off. 24 dB/oct with mild
  resonance (the resonance is a config key, like the DJM-A9's PARAMETER knob).
- **Steps aside for DJ software.** The moment rekordbox, Serato, djay,
  VirtualDJ or Traktor starts, the bridge releases the controller and
  flattens the EQ; when it exits, everything comes back.
- Runs from the **system tray**: pick the controller, the mixer channel
  (1–4), the EQ mode, bypass, or **MIDI-learn** the knobs on an unusual unit.
- Zero added latency: the DSP is [Equalizer APO](https://sourceforge.net/projects/equalizerapo/),
  which lives inside the Windows audio engine. The bridge just tells it what
  to do.

Tray colours: **green** active · **blue** bypassed · **purple** MIDI learn ·
**amber** yielded to DJ software · **grey** waiting for controller ·
**red** can't write APO's config (see log).

## Supported controllers

Every Pioneer/AlphaTheta controller uses the same mixer-section MIDI layout
(strip *N* on MIDI channel *N*, HI/MID/LOW = CC 7/11/15, fader = CC 19, with
fine-resolution pairs at +32), so this works out of the box on most of them.

| Model | Mixer channels | Status |
|---|---|---|
| DDJ-200 | 2 | **Tested** (USB; not Bluetooth) |
| DDJ-400, DDJ-FLX4, DDJ-FLX2, DDJ-SB3, DDJ-800 | 2 | Expected to work — please report |
| DDJ-FLX6, DDJ-1000 | 4 | Expected to work — please report |
| DDJ-FLX10, Opus-Quad, other 2024+ AlphaTheta units | 4 | **Not yet**: these stay silent until DJ software sends a wake-up handshake |
| Anything else with "DDJ", "XDJ" or "DJM" in its port name | 4 offered | Try it; use *MIDI learn* if a knob is on a different CC |

Own one of the untested ones? Run `--monitor` (below) and open a
[controller report](../../issues/new?template=controller-report.md).

## 1. Prerequisites

| Item | Notes |
|---|---|
| Windows 10/11 | |
| [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) | Install, then in **Configurator** tick every output device you listen through. Reboot once. Bluetooth outputs usually can't host APO. |
| The controller on **USB** | No vendor driver needed for the MIDI side. |

No Python needed if you use the release executables.

## 2. Install

Download `DDJBridge.exe` (tray app) and `DDJBridge-cli.exe` (console
helper) from **Releases** into a folder of your choice, e.g.
`C:\Tools\ddj-system-eq\dist\`. *(Upgrading from v1.6 or earlier: the program was called `DDJ200Bridge`; v1.7
renames it to `DDJBridge` and migrates your settings automatically on first
start. Re-run `install-autostart.ps1` so the logon task points at the new exe.)*

**Equalizer APO wiring is automatic.** On first start the bridge creates
`…\EqualizerAPO\config\ddjbridge.txt` and adds `Include: ddjbridge.txt` to
`config.txt` (and re-checks every couple of seconds, so Peace rewriting
`config.txt` can't break it). If you use Peace, its curve stays as the
baseline and the DDJ EQ stacks on top.

If the tray icon is **red**, your account can't write to APO's config folder
(plain APO install without Peace). Run once from an **Administrator**
PowerShell:

```bash
powershell -ExecutionPolicy Bypass -File .\setup-apo.ps1
```

## 3. Check the controller (1 minute)

Close any DJ software, plug the controller in, then:

```bash
.\dist\DDJBridge-cli.exe --monitor
```

Turn the HI, MID and LOW knobs and move the fader of the mixer channel you
want to use. Expect `ch N  CC 7 / 11 / 15` and `CC 19` (plus `CC 39/43/47/51`
fine-resolution pairs). The CFX knob shows as `ch 7  CC 23` (deck 1) or
`CC 24` (deck 2). Different numbers? Use **MIDI learn** in the tray later —
no editing needed. Ctrl+C to stop.

## 4. First run

```bash
.\dist\DDJBridge-cli.exe --console
```

Play something, turn the knobs. Centre detent = flat, fully left = kill,
fully right = boost. Launch rekordbox: the console prints *Yielded* within
about a second and the controller works normally there. Quit it: *Waiting
for controller* → *Active*.

## 5. Run at logon

```bash
powershell -ExecutionPolicy Bypass -File .\install-autostart.ps1 -StartNow
```

Registers a per-user Scheduled Task (at logon, 15 s delay) and starts the
tray app now. Quit from the tray icon. `-Remove` unregisters.

Windows SmartScreen may query the unsigned exe on first run — "Run anyway",
or build it yourself (below). Two `DDJBridge.exe` entries in Task Manager
are normal (PyInstaller launcher + app).

## Tray menu

```
● Active – DDJ-400, channel 2, isolator
───────────────
Controller      ▸  DDJ-400  –  DDJ-400 ✓ / …
Mixer channel   ▸  Channel 1 / Channel 2 ✓ / (3 / 4 on 4-channel decks)
EQ mode         ▸  ISOLATOR (DJM-A9 curve, −∞..+6 dB) ✓ / EQ (DJM-A9 curve, −26..+6 dB)
                   ISOLATOR (DJM-900NXS2 curve) / EQ (DJM-900NXS2 curve)
                   4-band DJM-V10 (CFX knob = LOW) / 4-band Xone:96 / 4-band Xone:92 Mk2
Filter resonance ▸ None (Q 0.7) / Mild (Q 1.0) ✓ / Medium (Q 1.4) / Strong (Q 2.0)
Fader curve     ▸  Concave (rises near the top) / Linear ✓ / Early ramp (rises near the bottom)
Response        ▸  Smooth (anti-click ramp) ✓ / Fast (one step, ~20 ms; may click on sustained bass)
Bass boost (auto-compensated) ▸ Off ✓ / +3 / +6 / +9 dB  ·  below 40 / 60 / 80 ✓ / 100 Hz
Bypass EQ          (toggle)
MIDI learn      ▸  HI knob / MID knob / LOW knob / Fader / Filter-CFX knob
Reset EQ to flat
───────────────
Open config folder · Open log · About · Quit
```

Everything chosen here is saved to `%LOCALAPPDATA%\DDJBridge\config.json`
and applies immediately, no restart.

## Tuning

Edit `config.json` (UTF-8, restart the bridge after hand edits).

| Key | Default | What it does |
|---|---|---|
| `eq_mode` | `isolator` | `isolator`, `eq`, `nxs2_isolator`, `nxs2_eq`, `djmv10`, `xone96` or `xone92`; each mode's curve lives under `eq_modes` |
| `eq_modes.nxs2_*` | LOW 150 Hz · MID 1 kHz · HI 6 kHz | DJM-900NXS2 curves (Pioneer specifies its ranges at 70 Hz / 1 kHz / 13 kHz, so the shelves sit closer in than the A9's) |
| `eq_modes.djmv10.bands` | LOW 200 Hz −∞/+6 · LOW MID 400 Hz −26/+6 · HI MID 1.2 kHz −26/+6 · HI 2 kHz −∞/+6 | DJM-V10 channel EQ (Pioneer manual) |
| `eq_modes.xone96.bands` | LO 180 Hz +6/−∞ · LO MID 350 Hz +10/−27 · HI MID 1.1 kHz +10/−27 · HI 3 kHz +6/−∞ | Xone:96 channel EQ, **matched to the response graphs in the A&H user guide** (within ~1 dB): the kills are gentle 12 dB/oct filters (`kill_edge_fc` 320 Hz / 2 kHz, `kill_edge_q`, `shelf_cap_db`), the +6 shelves reach full gain by ~100 Hz / ~3 kHz (`boost_fc`), and the mid bells are asymmetric — narrow boost `q_boost` 1.3, wide cut `q_cut` 0.8. `four_band: true` puts LO on the CFX knob |
| `eq_modes.xone92.bands` | LO 220 Hz +6/−∞ · LM 320 Hz +6/−30 · HM 1.8 kHz +6/−30 · HI 2.4 kHz +6/−∞ | Xone:92 Mk2 (A&H spec sheet) with the 96's shapes scaled to its frequencies — extrapolated, no 92 graphs to hand |
| `eq_modes.isolator.kill_db` / `boost_db` | −60 / +6 | DJM-A9 ISOLATOR range (−∞ rendered as −60 dB, band effectively gone) |
| `eq_modes.eq.kill_db` / `boost_db` | −26 / +6 | DJM-A9 EQ range (Pioneer specifies it at 20 kHz / 1 kHz / 20 Hz) |
| `eq_modes.*.bands.*.fc` | iso 200 / 1000 / 5000 Hz · eq 120 / 1000 / 8000 Hz | Low-shelf corner / mid centre / high-shelf corner. Pioneer doesn't publish corner frequencies; these are chosen to match the specified ranges |
| `eq_modes.*.bands.*.stages` | 3 (isolator) / 1 (eq) | Cascaded filters per band; 3 × 12 dB/oct = 36 dB/oct |
| *(−∞ kills)* | — | Any −∞-type LOW/HI band is a shelf down to `shelf_deep_db` (−24 default), then a high/low-pass sweeps in to `kill_edge_fc` as the knob reaches kill while the shelf relaxes to `shelf_cap_db`. Pioneer isolator modes use a steep 24 dB/oct edge at the crossover; the Xone modes use a gentle single 12 dB/oct edge above the crossover, as the A&H graphs show. The isolator MID is four staggered bells (`centres`, `bell_scale`) forming a flat-topped 200–5000 Hz band. All tuned from computed frequency responses and checked for monotonic knob travel — not by ear |
| `eq_modes.*.auto_preamp` | off | When on, the preamp drops by the largest boost so flat = bypass loudness (makes boosts feel weak). Keep Windows volume under 100 % when off |
| `fader_min_db` | −60 | Quietest level just above the fader's bottom stop |
| `bass_boost_db` / `bass_boost_hz` | 0 / 80 | Low-shelf bass boost (tray → *Bass boost*). **Auto-compensated**: the preamp drops by the boost amount so it cannot clip — overall level is a little lower while it's on |
| `fader_curve` | `linear` | Like the DJM-A9's CH FADER CURVE switch: `concave` (level arrives near the top), `linear` (audio taper, −6 dB at half), `early_ramp` (near full by a third of the way up — for cuts) |
| `filter_q` | 1.0 | Filter resonance (tray → *Filter resonance* on units without a PARAMETER knob): 0.707 none, 1.0 mild, 1.4 medium, 2.0 strong — watch headroom |
| `filter_stages` | 2 | 12 dB/oct per stage; 2 = 24 dB/oct |
| `filter_lp_min_hz` / `filter_hp_max_hz` | 80 / 8000 | Cutoff reached at full left / full right |
| `filter_channel` / `filter_cc_base` | 7 / 23 | Where the CFX knob lives; CC = base + strip − 1. `filter_cc` (set by MIDI learn) overrides |
| `max_filter_step_per_tick` | 0.12 | Filter glide speed (fraction of travel per update) |
| `response` / `response_presets` | `smooth` | Tray → *Response*. `smooth` = 12 dB per update at 40 Hz (a full kill takes ~125 ms, never clicks); `fast` = 60 dB at 60 Hz (~20 ms, can click on sustained bass). Edit the presets to taste |
| `max_db_step_per_tick` / `write_rate_hz` | 12 dB / 40 | Legacy top-level ramp values, used only when the active preset lacks a key |
| `dj_software_process_names` | rekordbox, Serato, djay, VirtualDJ, Traktor | Any of these running → bridge yields |
| `restore_on_start` | true | Re-apply the last curve on start; knobs are absolute, so the first touch snaps to the physical position |

## Build from source

```bash
python -m venv .venv; .\.venv\Scripts\python.exe -m pip install -r requirements.txt pyinstaller; powershell -ExecutionPolicy Bypass -File .\build.ps1
```

Python 3.10+. MIDI is read through Windows' own WinMM API (`winmidi.py`) and
processes through Toolhelp (`winproc.py`) via ctypes, so the only packages
are `pystray` and `Pillow` for the tray icon. Tagged pushes build the exes on
GitHub Actions and attach them to the release.

## Troubleshooting

- **EQ has no effect but the file changes** (green icon, `ddjbridge.txt`
  updates when you turn a knob, sound unchanged) — Equalizer APO isn't
  installed on the output device in use. Open **Equalizer APO →
  Configurator** (admin), tick the device you actually listen through, OK,
  reboot. A driver or Windows update can silently drop this registration
  even if Peace is installed.
- **APO is ticked but still does nothing** (test: write `Preamp: -60 dB`
  into `ddjbridge.txt` by hand — no change in loudness) — some drivers, the
  Focusrite USB driver among them, ignore APO's default SFX/EFX install slots
  and only honour LFX/GFX. From an admin PowerShell:
  `.\apo-endpoint-lfx.ps1 -List` to see your devices, then
  `.\apo-endpoint-lfx.ps1 -Device "Speakers"` (part of the name). It backs
  up the registry keys, switches the slots, restarts Windows Audio;
  `-Revert` undoes it. Pause/resume playback afterwards.
- **It worked, then stopped after an audio-driver or Windows update** —
  the update rebuilt your output device's endpoint, and Equalizer APO's
  registration lives on the endpoint, so the new one has none. Symptom: the
  tray is green and `ddjbridge.txt` changes when you move a knob, but the sound
  doesn't. Fix from an admin PowerShell: `.\apo-endpoint-lfx.ps1 -List` (the
  device shows no APO slots), then `.\apo-endpoint-lfx.ps1 -Device "<name>"`,
  pause/resume playback.
- **Grey icon with the controller plugged in** — another app holds the MIDI
  port (DJ software not in the yield list, a browser tab using Web MIDI…),
  or the port name doesn't contain "DDJ" (`--list-ports`; set
  `midi_port_match`).
- **A knob does nothing / wrong knob** — tray → *MIDI learn* → pick the
  control → turn it. Saved instantly.
- **No tray icon although it's running** — Windows can drop a tray icon
  when the taskbar is rebuilt (explorer restart, ExplorerPatcher, display
  changes). Since v1.7.1 the bridge checks every few seconds and puts its
  icon back by itself, and launching `DDJBridge.exe` again makes the running
  copy re-show its icon with a balloon saying where it is. If the log says
  *running headless*, the tray could not start at all; quit via Task Manager
  and start it again.
- **Clicks on fast knob moves** — lower `max_db_step_per_tick`.
- **Config edited but ignored** — it must be UTF-8; the log will say
  "Config unreadable" if it isn't valid JSON.

Log: `%LOCALAPPDATA%\DDJBridge\bridge.log`. Early-start breadcrumbs:
`%TEMP%\DDJBridge-boot.log`.

## How it works

`bridge.py` opens the controller's MIDI input, maps the chosen strip's three
EQ knobs and fader to decibels, ramps the live values a few dB per update to
avoid clicks, and rewrites a five-to-eleven-line Equalizer APO include file
at up to 40 Hz. APO reloads it on the file-change notification. A supervisor
thread watches the process list every 0.5 s; when DJ software appears it
closes the port and writes a flat file, and reverses that when the software
exits. Nothing in the audio path is added: APO already sits in the Windows
audio engine, so the EQ costs no latency and video stays in sync.

## Licence

MIT.
