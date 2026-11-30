# Galaxy Buds Pro for Omarchy

[![CI](https://github.com/akafrmn/omarchy-galaxy-buds-pro/actions/workflows/ci.yml/badge.svg)](https://github.com/akafrmn/omarchy-galaxy-buds-pro/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Omarchy 4](https://img.shields.io/badge/Omarchy-4-black.svg)](https://omarchy.org/manual/shell-plugins/)

Samsung **Galaxy Buds Pro, Buds2 Pro, Buds3 Pro and Buds4 Pro** in the Omarchy
bar, including **firmware updates straight from your desktop — no phone, no
Galaxy Wearable**. Plus noise control, per-earbud and case battery, low battery
warnings, equalizer presets, the Bluetooth codec, 360 Audio, touch controls and
quick connect.

![The panel on a Galaxy Buds3 Pro: battery, noise control, settings, codec, and the installed firmware confirmed as the latest (sound was going to the laptop speakers, hence "Not the audio output")](preview.png)

The icon follows the earbuds, not the other way around: change the mode by
touching an earbud or from your phone and the bar updates immediately.

- **Firmware updates without a phone.** See the build each bud runs, get told
  when Samsung releases a newer one, and install it from the panel with live
  progress. Upgrade-only, with the image verified before a byte is sent.
  Tested on real hardware: a Buds3 Pro went from R630XXU0AZD2 to R630XXU0AZG2
  in about 3 minutes. [How it works](#firmware).
- **Nothing to install.** Uses the system Python that Omarchy already ships. No
  daemon, no systemd unit, no setup script, no GUI app running in the
  background, no root.
- **Honest battery.** A bud in the case reads **In case**, a bud that dropped
  off the link reads **—**. It never draws a fake red 0%, and it never warns
  about a battery that is simply not being reported.
- **One notification, not one per monitor**, when a bud runs low.

![Firmware updates in three steps: update found with an Install button, installing with live progress, then up to date](docs/firmware.png)

![The bar icon among the other Omarchy indicators](docs/bar.png)

Coming next: [blade light control for Buds3 Pro](#roadmap).

## Compatibility

| Model | Model no. | Noise control | 360 Audio | Charging flags | Status |
|---|---|---|---|---|---|
| Galaxy Buds Pro (2021) | SM-R190 | off / ANC / ambient | firmware 2+ | — | protocol-derived |
| Galaxy Buds2 Pro | SM-R510 | off / ANC / ambient | yes | yes | tested upstream |
| Galaxy Buds3 Pro | SM-R630 | off / ANC / ambient | yes | yes | **verified on hardware**, including a firmware install (R630XXU0AZD2 → AZG2) |
| Galaxy Buds4 Pro | SM-R640 | off / ANC / ambient | yes | yes | protocol-derived, cross-checked with live captures |

"Protocol-derived" means the byte layout comes from the protocol and from other
open-source clients but no maintainer owns that pair yet. If you do, a
[compatibility report](https://github.com/akafrmn/omarchy-galaxy-buds-pro/issues/new?template=compatibility.yml)
takes two minutes and moves the row to verified.

The rest of the family keeps working too (Buds, Buds+, Buds Live, Buds2, Buds
FE, Buds Core, Buds3, Buds3 FE, Buds4). Controls a model does not have are
hidden rather than shown dead.

The model is detected from the Samsung device id the earbuds publish (so a
renamed pair is still recognised), and from the Bluetooth name on the 2021 Buds
Pro, which publishes no id and cannot be renamed.

## Requirements

- Omarchy 4 (the Quickshell-based `omarchy-shell`)
- A pair of Galaxy Buds. Not paired yet? Open the panel while disconnected,
  open the case, hold the touch sensors on both earbuds for about 7 seconds
  until the light starts flickering, then hit **Search**.
- `/usr/bin/python3` with `python-dbus` and `python-gobject`. Both come with a
  stock Omarchy install.
- PipeWire with `pactl`, for the codec row only. Everything else works without it.

## Install

Review the repository, then:

```bash
omarchy plugin add https://github.com/akafrmn/omarchy-galaxy-buds-pro.git --enable
```

The widget lands in the right section of the bar. Put it next to audio:

```bash
omarchy bar move io.github.akafrmn.galaxy-buds-pro --before omarchy.audio
```

Coming from `aislandener.galaxy-buds` or another Buds plugin? Remove it first.
Only one program can hold the earbuds' control link at a time (see
[How it works](#how-it-works)).

## Update

```bash
omarchy plugin update io.github.akafrmn.galaxy-buds-pro
omarchy-restart-shell
```

Omarchy shows the diff, fast-forwards, and rolls back if the new version fails
validation. Restart the shell afterwards: the plugin's service stays loaded
across an update, so the new panel would otherwise talk to the old service. The
panel says so ("Plugin updated — restart the shell") until you do.

The panel shows the installed version at the bottom right (on the firmware
status line while the earbuds are connected), and with
`updateCheck` on (the default) whether it is the latest release:
`v2.5.0 · ✓ latest`, or `v2.5.0 · ↑ 2.6.0 available` in the warning colour.
Click the notice to open that release's notes. The check asks GitHub for this
plugin's latest release when the shell starts and at most every 12 hours,
sending nothing but the plugin version. `"updateCheck": false` turns it off and
the version is still shown.

## Remove

```bash
omarchy plugin remove io.github.akafrmn.galaxy-buds-pro
```

The plugin writes no files of its own, so nothing is left behind. The earbuds
keep whatever mode they were last set to.

## Keybinds

The plugin answers on its own IPC target, so a Hyprland bind can drive it
without opening the panel:

```
bind = SUPER SHIFT, A, exec, omarchy-shell io.github.akafrmn.galaxy-buds-pro cycle
bind = SUPER SHIFT, N, exec, omarchy-shell io.github.akafrmn.galaxy-buds-pro set anc
```

| Method | Does |
|---|---|
| `cycle` | Next noise mode the model supports |
| `set <off\|anc\|ambient>` | Set a noise mode |
| `eq <off\|bass\|soft\|dynamic\|clear\|treble>` | Set an equalizer preset |
| `codec <profile>` | Pin a PipeWire card profile |
| `status` | Print the current state as JSON |
| `open` / `close` / `toggle` | The panel |
| `testLowBattery` | Fire the low battery check now |
| `firmwareInstall <build>` | Install the offered update; the exact build is the confirmation |
| `firmwareCancel` / `firmwareDismiss` | Stop an install before the earbuds start installing / clear the result |
| `find` / `findStop` | Ring the earbuds (loud; see [Find earbuds](#find-earbuds)) / stop |

## Settings

Set these on the widget's entry in `~/.config/omarchy/shell.json`:

```json
{ "id": "io.github.akafrmn.galaxy-buds-pro",
  "lowBatteryWarning": true,
  "lowBatteryThreshold": 15,
  "firmwareCheck": true,
  "updateCheck": true,
  "labels": { "anc": "ANC", "inCase": "Im Etui" } }
```

| Key | Default | Meaning |
|---|---|---|
| `lowBatteryWarning` | `true` | Notify when either earbud reaches the threshold |
| `lowBatteryThreshold` | `15` | Percent, 1–50. Re-arms once the bud climbs 5% clear |
| `firmwareCheck` | `true` | Look up newer firmware for your model (see [Firmware](#firmware)) |
| `updateCheck` | `true` | Say whether this plugin is the latest release (see [Update](#update)) |
| `labels` | `{}` | Replace any visible string (see below) |

Earbuds that are charging, in the case or not connected are never counted
toward the warning.

### Labels

Every key is optional. Anything you leave out keeps its English text.

| Key | Default |
|---|---|
| `noiseControl` / `settings` / `codec` | Noise control / Settings / Codec |
| `off` / `anc` / `ambient` / `adaptive` | Off / ANC / Ambient / Adaptive |
| `spatial` / `touch` / `seamless` | 360 Audio / Touch controls / Quick connect |
| `eq` / `eqCustom` | Equalizer / Custom |
| `eqOff` / `eqBass` / `eqSoft` | Off / Bass boost / Soft |
| `eqDynamic` / `eqClear` / `eqTreble` | Dynamic / Clear / Treble boost |
| `left` / `right` / `case` / `inCase` | L / R / Case / In case |
| `ancOneBud` | ANC needs both earbuds in. Galaxy Wearable can allow it with one. |
| `notOutput` | Not the audio output |
| `disconnected` | Disconnected. Take them out of the case to reconnect. |
| `notPaired` | No Galaxy Buds paired. |
| `serviceOff` | The plugin service is not running. |
| `restartShell` | Plugin updated — restart the shell (omarchy-restart-shell) |
| `firmware` / `firmwareUpdate` | Firmware / Update available |
| `fwInstall` / `fwInstallNow` / `fwNotNow` / `fwCancel` / `fwDismiss` | Install / Install now / Not now / Cancel / OK |
| `fwConfirm` | The confirmation text before an install; `%1` is replaced by the build |
| `fwDownloading` … `fwRefused` | The install stages (see `installText()` in `Panel.qml`) |
| `fwStepDownload` / `fwStepSend` / `fwStepInstall` / `fwStepRestart` | Download / Send / Install / Restart |
| `fwLatest` / `fwChecked` / `fwChecking` / `fwUnknown` | Latest version / checked / Checking… / Couldn't check for updates |
| `fwOf` / `fwAbout` / `fwLeft` | of / about / left (as in `2.7 of 8.3 MB · about 20 s left`) |
| `firmwareMismatch` | Left and right run different firmware; updates can fail until they match. |
| `find` / `findRing` / `findStop` | Find earbuds / Ring earbuds / Stop |
| `findWarning` | Plays a loud sound. Take them out of your ears. |
| `findMuteLeft` / `findMuteRight` | Left / Right (the mute toggles, also used as `%1` below) |
| `findWorn` / `findOffline` | %1 bud is in your ear — muted / %1 bud is not connected and can't ring. |
| `findAutoStop` | Stops by itself in %1 s |
| `findNotConnected` / `findUnsupported` | The earbuds are not connected. / This model can't ring from here. |
| `findFirmware` / `findFirmwareStarted` | Not while a firmware update is running. / Stopped: a firmware update is starting. |
| `findBothWorn` | Both earbuds are in your ears. Take at least one out to ring them. |
| `findUnknownPlacement` | The earbuds haven't said yet whether they are in your ears. Try again in a moment. |
| `findNoneCanRing` | No earbud can ring: one in your ear stays muted, and one that is not connected can't play a sound. |
| `findNoConfirm` / `findUnsafeUnmute` | Stopped: the earbuds didn't confirm muting the bud in your ear. / Stopped: the earbuds unmuted the bud in your ear. |
| `findTimeout` / `findBudsStopped` | Stopped by itself after 90 s. / The earbuds stopped ringing. |

## Battery

Each earbud reports a placement: worn, out of the ear, in the case, or gone
from the link. A bud in the case, or one that has dropped off the link, sends a
battery of `0`, which means "no reading" and not "empty". The panel shows:

| Placement | Shows |
|---|---|
| worn / out of the ear | `64%`, red at 20% and below |
| in the case, reporting a charge | `In case · 󰂄 64%` |
| in the case, no reading | `In case` |
| in the closed case (sent just before the link drops) | `In case` |
| dropped off the link | `—` |

A charging bud counts as "in the case" even when its placement says otherwise.
Buds4 Pro reports a freshly docked bud as out of the ear for a moment. The case
only reports its own charge while at least one bud sits in it, so that row
comes and goes.

![Left bud worn, right bud charging in the open case, and why ANC is off](docs/in-case.png)

## Noise control with one earbud

With a single bud in, the firmware refuses ANC (it acks "Off") unless **Noise
controls with one earbud** is enabled in Galaxy Wearable. Ambient still works.
On Buds3, Buds3 Pro, Buds4 and Buds4 Pro the plugin reads that setting and
shows a hint under the mode buttons instead of a click that silently does
nothing. The panel always shows the mode the earbuds actually applied.

## Equalizer

The Equalizer section offers Samsung's six presets in two rows: **Off**, **Bass
boost**, **Soft**, **Dynamic**, **Clear** and **Treble boost**. The preset is
read from the earbuds when they connect, and the highlighted one is what the
earbuds acknowledged, not just what was clicked.

A custom curve set in Galaxy Wearable (value `6`, confirmed on a Buds3 Pro)
shows as `Equalizer · Custom` with no preset lit. The plugin cannot edit that
curve; picking a preset replaces it. GalaxyBudsClient reads custom as `7`
instead; a value the plugin does not know leaves every preset unlit, and the
presets still work.

The section shows on every model from Buds+ on. The original Galaxy Buds encode
their equalizer differently, so it is hidden there, as on a model the plugin
does not recognise.

## Codec

The codec row comes from PipeWire, not from the earbuds, so it works the same
on every model. **Auto** is PipeWire's generic A2DP profile: it negotiates the
best codec both ends support, and the header shows what it picked
(`Codec · AAC`). The other buttons pin a specific codec. AAC needs
`libfdk-aac`.

While something holds the microphone, PipeWire switches the card to a headset
profile and the row offers the call codecs instead (LC3-SWB, mSBC, CVSD),
marked with a mic glyph. PipeWire switches back when the mic is released.

## Find earbuds

**Ring earbuds** makes the earbuds play Samsung's Find My Earbuds sound so you
can find them, and on Buds3 Pro lights the blades. It starts with quiet chirps
and turns into a **loud** melody after about 3 seconds, so take them out of your
ears first. While it rings the panel shows **Stop**, a mute toggle per bud
(**Left** / **Right**), and when it stops by itself.

The safeguards live in the helper, not the panel, and are stricter than
GalaxyBudsClient's:

- A bud that reads as in your ear (or hasn't said where it is yet) is muted
  the moment the search starts and can't be unmuted. If the earbuds don't
  confirm that mute within 2 seconds, well before the loud part, the search
  is stopped.
- Where the buds sit is only trusted from the current connection: after a
  reconnect, or after the panel switches to another pair, Ring is refused
  until the earbuds have reported it again (a second or so).
- A bud that goes into your ear during a search is muted too, but by then it
  may already be loud, so this is best effort: if the mute isn't confirmed
  within about 1 second, the search stops. If both end up in your ears, or
  the only bud that could ring drops off the link, the search stops.
- With both buds in your ears, or none able to ring, it doesn't start and
  says why. A bud that has dropped off the link can't ring, and the panel
  says so.
- **Closing the panel stops ringing**, since there is no Stop button once
  it's closed. It also stops by itself after 90 seconds, and whenever you
  press Stop, the shell stops the helper, or a firmware install starts. If
  the link drops there is nothing left to stop, and the panel forgets the
  search. It can't be started during a firmware install.
- It never uses Samsung's "ring while wearing" command (166) and never sends
  the earbuds' mute report back to them.

From a keybind: `omarchy-shell io.github.akafrmn.galaxy-buds-pro find`, and
`findStop` to stop.

## Firmware

The earbuds report their build when they connect, and the panel shows it:
`Firmware · R630XXU0AZD2 (Apr 2026)`. Samsung's build strings read as model
(`R630`), region (`XX`), update type and bootloader (`U0`), a major letter, then
year (`Z` = 2026), month (`D` = April) and revision (`2`).

With `firmwareCheck` on (the default), the plugin looks up the newest build for
your model and says so under the version: `✓ Latest version · checked 02:29`,
`Checking…`, or `Couldn't check for updates`. When there is a newer build it
shows `Update available: R630XXU0AZG2 (Jul 2026).`, plus an **Install** button
when that exact build is one of the [installable builds](#installable-builds).
Any other build gets the notice only, with a pointer to Galaxy Wearable.

- **Where it looks:** the public build list at `fw.timschneeberger.me`, which
  the GalaxyBudsClient author keeps in sync with Samsung's servers.
- **What it sends:** one HTTPS request with only the model name (for example
  `Buds3Pro`), when the earbuds connect and then at most every 12 hours. TLS is
  verified. Nothing about you or your earbuds is sent.
- **If it fails** (offline, server down), it says `Couldn't check for updates`,
  nothing else breaks, and it tries again at the next connect or within the hour.
- **Turn it off** with `"firmwareCheck": false`. The installed build is still
  shown, and no request is ever made.
- **Different builds on the two buds** get a warning: Samsung's updater tends
  to fail until they match.

### Installing an update

Click **Install**, read the confirmation, and click **Install now**. No phone
and no Galaxy Wearable needed. On a Buds3 Pro the whole update took about
3 minutes: download, transfer, then the earbuds restart and come back on the
new build. The panel ticks off each step (Download, Send, Install, Restart)
with a live bar, MB sent and time left; where the earbuds report no
percentage, the bar slides. The panel can be closed; the install carries on.

The three stages, as shown at the [top](#galaxy-buds-pro-for-omarchy):
update found, installing (steps, live bar, MB sent and time left), up to date.

Before anything is sent, the plugin refuses unless all of this holds. The
helper checks it, not just the button:

- the build is pinned in the plugin source (see below), and the downloaded
  image matches its pinned size and SHA-256 byte for byte;
- the build is the one the panel offered, for your exact model, and **newer**
  than what is installed (no downgrades: that is where earbuds got bricked);
- both earbuds are connected, on the same build, with at least 30% battery,
  and not in the closed case;
- the downloaded image (kept in memory, never written to disk) has the right
  header, size and per-segment CRC32, names your model, and every build string
  inside it is the target build.

During the transfer nothing else is sent to the earbuds. If the connection
drops, it goes quiet for 30 seconds, or you press **Cancel**, the transfer
stops and the earbuds keep their current firmware. Success is only reported
once they restart and report the new build.

**The risk is real.** Neither Samsung nor anyone else offers a way to recover
earbuds whose install goes wrong. The guards above close the known ways that
happened (wrong model, downgrades, mismatched buds), but the install is
Samsung's code running on your earbuds. If you would rather not take any
risk, install from Galaxy Wearable on a phone.

### Installable builds

The download server supplies the bytes but not the trust. Only these images,
pinned in `PINNED_FIRMWARE` in `bin/galaxy-buds`, can be sent to earbuds. The
helper requests nothing else, follows no redirects, stops reading past the
pinned size and gives up after 5 minutes. A build is added only in a new plugin
release, so a change at the server cannot put different firmware on your earbuds.

| Model | Build | Bytes | SHA-256 | Installed by a maintainer |
|---|---|---|---|---|
| Buds Pro (SM-R190) | `R190XXU0AVF1` | 2339478 | `687011b78a2667d2e7d386c5968b09273a2876a91edf71893ce138f2137d8157` | no |
| Buds2 Pro (SM-R510) | `R510XXU0AZD1` | 6407748 | `e8085cf7d2227d4514c3020ee3bbf34d85fb868950106283e58123f89a2216b3` | no |
| Buds3 Pro (SM-R630) | `R630XXU0AZG2` | 8683104 | `2e1bd0151459c21daf2d669c6ff6b548821140a6247817fce9534a12299622ce` | yes, from R630XXU0AZD2 |

Each image was downloaded from
`https://fw.timschneeberger.me/v3/firmware/download/<build>` on 2026-09-28,
hashed, and checked with the same container, CRC32, model and build-string
checks the helper runs. Buds4 Pro (`R640XXU0AZD2`) is not pinned: its image also
names another build (`R640BCU0AZD1`), which those checks refuse, so Buds4 Pro
gets the update notice only.

From a keybind or script, the exact build acts as the confirmation:
`omarchy-shell io.github.akafrmn.galaxy-buds-pro firmwareInstall R630XXU0AZG2`.

## Microphone troubleshooting

The plugin does not touch audio routing, but the Pro line's mic trips people up
on Linux. What it usually is:

- **In A2DP the mic "does not exist."** WirePlumber exposes a placeholder
  source (`bluez_input.XX:XX:…`, colons) that switches the card to the headset
  profile when an app opens it. The real headset nodes use underscores
  (`bluez_input.XX_XX_….0`). This is by design, not missing hardware.
- **Expect about 1–1.5 s of silence** at the start of a recording that triggers
  the switch. You may also see a transient `Failure in Bluetooth audio transport`
  in the journal. It is normal as long as the node recovers.
- **The default source fell back to the laptop mic**, or the card got stuck on
  `headset-head-unit-cvsd` (8 kHz). Check
  `~/.local/state/wireplumber/{default-nodes,default-profile,bluetooth-autoswitch}`,
  fix the entry, then restart WirePlumber (logging out and back in works too).
  Buds2 Pro and later should land on `headset-head-unit` (LC3-SWB or mSBC).
- **Quiet ambient recordings are fine.** The earbuds gate noise hard. Test by
  speaking.
- **In-call audio barely audible?** The headset-profile route keeps its own
  volume. Raise it once while on a call.

## What it does on your system

- **Bluetooth**: registers an `org.bluez.Profile1` client on the system D-Bus
  and opens one RFCOMM socket to the earbuds. It talks to no other device.
- **Commands**: `/usr/bin/python3` (its own helper), `pactl` (list cards and
  sinks, set a card profile when you pick a codec), `omarchy-bluetooth-device`
  (only when you pair from the panel), and `omarchy-notification-send` (low
  battery).
- **Privileges**: your own user. It never elevates.
- **Files**: none written. Nothing is read outside its own folder.
- **Network**: one HTTPS GET to `fw.timschneeberger.me` with your model name,
  when the earbuds connect and at most every 12 hours, to check for newer
  firmware (`"firmwareCheck": false` turns it off); and, only when you click
  Install, the download of that firmware image (about 9 MB, kept in memory).
  And one HTTPS GET to `api.github.com` for this plugin's latest release, when
  the shell starts and at most every 12 hours (`"updateCheck": false` turns it
  off). Nothing else.
- **Background**: one helper process, started and stopped with the shell.
- **IPC**: the `io.github.akafrmn.galaxy-buds-pro` shell target. The plugin adds
  no keybindings of its own.

## Security

Omarchy plugins run unsandboxed inside `omarchy-shell`. Review the source and
the list above before installing. Report vulnerabilities privately as described
in [SECURITY.md](SECURITY.md).

## How it works

`bin/galaxy-buds` speaks Samsung's SPP protocol over an RFCOMM socket that
BlueZ hands over through the Profile1 API, the same path GalaxyBudsClient takes
on Linux. It prints the earbud state as JSON lines and reads commands as JSON
lines on stdin.

`Service.qml` runs that helper once per session. Bar widgets are mounted once
per monitor, so each monitor's widget reads from the one service rather than
starting its own helper.

**Only one program can hold that link.** GalaxyBudsClient, another Buds plugin,
or a second copy of the helper will take it away from this one. Drive the
plugin through its IPC target instead.

What differs per model lives in the `PROFILES` table in `bin/galaxy-buds`: the
service UUID, the noise command, where each field sits in the status message,
and which firmware revision started reporting it. Adding a model is a row and a
test. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

- **Blade light control (Buds3 Pro).** Buttons in the panel for the stem
  lights: always on, flicker, and the styles Galaxy Wearable offers (blinking,
  fade in and out, steady). The research is done and written up in
  [CONTRIBUTING.md](CONTRIBUTING.md#open-problem-buds3-pro-blade-lights):
  the lights can already be driven through Find My Earbuds, but that also
  plays its chirps, so it is not shipped. The missing piece is the command
  Galaxy Wearable itself sends. **Help wanted:** an Android Bluetooth HCI snoop
  log taken while changing *Earbud lights controls* in Galaxy Wearable would
  unlock it. Open an issue if you can capture one.
- **Firmware installs confirmed on every Pro model.** Verified on Buds3 Pro;
  Buds Pro, Buds2 Pro and Buds4 Pro use the same transfer. A report from an
  owner moves each to verified.

## FAQ

**Is it on the AUR?** No, on purpose. Omarchy loads third-party plugins only
from `~/.config/omarchy/plugins`, AUR packages must not write into home
directories, and the plugin validator rejects symlinks. A package could only
ship a "copy me in" script, which would then fight `omarchy plugin update`.
`omarchy plugin add` is the supported distribution channel.

**Custom equalizer?** Presets only (see [Equalizer](#equalizer)). The 9-band
custom curve exists only on the Buds3 and Buds4 generations, its bands cannot be
read back reliably, and keeping them would mean storing state, which this
plugin does not do. If a preset does not change the sound on your pair,
`tools/eq-probe.py` shows what the earbuds answer. Post what it prints in an
issue.

**Can it install firmware updates?** Yes, upgrades only, with the guards in
[Installing an update](#installing-an-update). Verified on a Buds3 Pro
(R630XXU0AZD2 → R630XXU0AZG2). Other Pro models use the same transfer but have
not been flashed by a maintainer yet. It never downgrades. With other tools,
wrong-model flashes and downgrades have permanently bricked Buds2 Pro. The
firmware itself is Samsung's: the plugin downloads it from the community
mirror when you click Install and never ships or stores it.

## Development

Clone the repository, then from its folder:

```bash
make check        # tests, manifest and QML checks, lint
```

The dev loop, the protocol notes and how to add a model are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

Inspired by and based on the work of **Aislan Dener Souza Vicentini** and
[aislandener/galaxy-buds-control](https://github.com/aislandener/galaxy-buds-control).
The protocol engine, framing, model table and panel are his. This repository
keeps his full commit history. See [CONTRIBUTORS.md](CONTRIBUTORS.md) for
everyone involved.

The firmware build list is served by Tim Schneeberger's
[FirmwareProviderAPI](https://github.com/timschneeb/FirmwareProviderAPI).

Protocol knowledge comes from
[GalaxyBudsClient](https://github.com/timschneeb/GalaxyBudsClient) by Tim
Schneeberger (read for reference, no code copied) and from the Buds4 Pro
captures in
[hmarquez-solutions/omarchy-buds](https://github.com/hmarquez-solutions/omarchy-buds).

Not affiliated with or endorsed by Samsung. "Galaxy Buds" is a trademark of
Samsung Electronics.

## License

[MIT](LICENSE). Copyright Aislan Dener Souza Vicentini and Oleksii Lysenko.
