# Free Hunt 1943 (beta)

![Free Hunt 1943](docs/title.png)

A free arcade WW2 air combat game for the **R36S** (PortMaster) and **Android**.

Climb into a Spitfire, Hurricane, Mustang, Thunderbolt or even a Meteor jet and fly as long as you like over an endless world that is new every
time: green highlands, desert canyons, snowy peaks and open sea, through changing weather
from dawn to starry night. Hunt whatever you find down there and up there. There is no game
over and nobody tells you what to do: it is a sandbox, and we will let you discover the rest
for yourself.



[![Watch the teaser](docs/teaser.jpg)](https://github.com/hyankov/free-hunt-1943/raw/main/docs/free-hunt-1943-preview.mp4)

The teaser: **[watch the short cut](https://github.com/hyankov/free-hunt-1943/raw/main/docs/free-hunt-1943-preview.mp4)** (24 s) or
**[the full teaser](https://github.com/hyankov/free-hunt-1943/raw/main/docs/free-hunt-1943-trailer.mp4)** (74 s, MP4, 720p, 24 MB).


| | |
|---|---|
| ![Dusk over the hills](docs/sunset.png) | ![Dogfight](docs/dogfight.png) |
| ![B-17s under attack](docs/fortresses.png) | ![Rockets on a tank column](docs/rockets.png) |
| ![Into a thunderstorm](docs/storm.png) | ![An airfield from above](docs/airfield.png) |

> This repository is for players: downloads (on the Releases page) and the place to report
> bugs and share ideas. The game is in beta, so expect rough edges and please tell us about them.

## Download

Get the latest build from the **[Releases](../../releases)** page:

- `freehunt1943.zip` for the R36S and other PortMaster handhelds (aarch64)
- `free-hunt-1943.apk` for Android phones
- `freehunt1943-windows.zip` for Windows PCs (64-bit)

The newest build is always at these fixed links:

- https://github.com/hyankov/free-hunt-1943/releases/latest/download/freehunt1943.zip
- https://github.com/hyankov/free-hunt-1943/releases/latest/download/free-hunt-1943.apk
- https://github.com/hyankov/free-hunt-1943/releases/latest/download/freehunt1943-windows.zip

What's new in each release: see the **[Changelog](CHANGELOG.md)**.

## Install

### R36S and other PortMaster handhelds (autoinstall)

1. Copy `freehunt1943.zip` **as it is, without unzipping it** to
   `ports/PortMaster/autoinstall/` on the SD card (on ArkOS the card with the
   `roms` folder, so `roms/ports/PortMaster/autoinstall/`).
2. Put the card back, open **PortMaster** from the Ports menu once. It installs the
   game and removes the zip.
3. Restart EmulationStation (or the console). **Free Hunt 1943** shows up under Ports.

**Over Wi-Fi instead of taking the card out** (ArkOS and similar, needs Wi-Fi on the device):

1. On the handheld, open **Options > Enable Remote Services** and note the IP address it shows.
2. On a computer on the same network, open the device's file share (Windows: `\\<IP>` in
   File Explorer; macOS: Finder > Go > Connect to Server > `smb://<IP>`), or its web file
   browser at `http://<IP>` if your firmware has one.
3. Copy `freehunt1943.zip` (still zipped) into `ports/PortMaster/autoinstall/` (inside the
   `roms` share on ArkOS), then open PortMaster once and restart, as above. Turn Remote
   Services off again afterwards.

### Android

Download the APK on the phone, open it and allow installs from that source when asked.

### Windows

Unzip `freehunt1943-windows.zip` anywhere and run `FreeHunt1943\freehunt1943.exe`. Windows may warn that the app is
from an unknown publisher: choose **More info > Run anyway**. Your settings and saves are kept beside the exe.

## Updating

The game updates itself. When the device is on Wi-Fi, it quietly asks GitHub at start whether a
newer version is out. If one is, the main menu says **NEW VERSION ... IS OUT - GET IT IN ABOUT**
under the title. Open **ABOUT** and pick **UPDATE**: the game downloads the new version, installs
it and starts again by itself. Your settings, logbook and world are kept. You can also pick
**CHECK FOR UPDATES** in ABOUT at any time.

- **R36S:** the download and install happen inside the game (it shows the megabytes as they come
  in; don't turn the device off while it says INSTALLING).
- **Android:** the first time, Android may ask you to allow the game to install apps: allow it,
  then go back and confirm. Later updates install without asking.

If an update fails, check the Wi-Fi and that the date and time on the device are right, then pick
UPDATE again.

The game only ever uses the network for this check and the download, only on a connected Wi-Fi,
and sends nothing about you, your device or your play. Don't want the check at start? Turn off
**OPTIONS > GAME > UPDATES AT START**: then the game only goes online when you pick CHECK FOR
UPDATES or UPDATE in ABOUT.

Coming from a version older than beta-2026.11.24-41? That one needs a manual update: install it
as in Install above (R36S: copy `freehunt1943.zip` into `ports/PortMaster/autoinstall/` again;
Android: install the new APK over the old one). Every update after it comes in by itself.

## Controls

### R36S / gamepad

![R36S controls: left stick flies (pitch and roll), right stick looks around, D-pad up/down throttle, D-pad left/right look left/right, R1 cannons, L1 rocket, L2/R2 rudder (both together brake), A big map, B sight zoom (tap) or panel zoom (hold), X look behind, Y camera, R3 hold to bail out or press to take up a task, Start menu](docs/controls-r36s.svg)

<details>
<summary>Controls as text</summary>

| Button | Action |
|---|---|
| Left stick | Fly: pitch and roll. Let go and the wings level by themselves |
| Right stick | Look around (the view springs back when you let go) |
| D-pad up / down | Throttle up / down (it keeps moving while you press) |
| D-pad left / right | Look left / right (hold) |
| R1 (hold) | Cannons (they overheat) |
| L1 | Rocket (a bomb in the B-25) |
| L2 / R2 | Rudder left / right. Hold both together: air brake in the air, wheel brakes on the ground |
| A (hold) | Big map. While you hold it, the left stick or D-pad moves it and the right stick, L1 or R1 zooms. In a fighter's cockpit it is the map on your lap |
| B | Tap: gunsight zoom in / out. Hold: zoom in on the instrument panel |
| X (hold) | Look behind, over the shoulder on the side of the nearest enemy |
| Y | Change camera: cockpit, clear view, chase. In the B-25, hold it to move to the next crew seat |
| R3 (press the right stick in) | Hold 1 s: bail out (in an emergency a press is enough). Press when a task is offered: take it up. Stopped at one of your airfields: open the hangar to change plane |
| A or B (after bailing out) | Open the parachute |
| Start | Menu / pause |
| Select + Start | Quit |

</details>

All buttons can be remapped in **OPTIONS > CONTROLS > BUTTONS**; stick dead zones and SWAP
STICKS are in **OPTIONS > CONTROLS > STICKS**.

### Windows (keyboard and mouse)

- **Fly:** move the mouse; it eases back to centre when you let go. **A / D** rudder.
- **Guns:** left mouse button. **Rockets / bombs:** right mouse button.
- **Throttle:** mouse wheel, or **W / S**. **Look around:** hold the middle mouse button and move the mouse.
- **Menus:** Enter picks, Esc goes back, or click. **F11** or **Alt+Enter** switches full screen.
- With an Xbox controller plugged in, pick **XBOX** as the PRESET in **OPTIONS > CONTROLS**.

### Android

- **Fly:** put your left thumb anywhere on the left part of the screen: that is the stick.
- **Throttle:** the lever bottom right (THR).
- **Buttons** in a column beside the lever, from the bottom: **BRAKE** (hold), **VIEW** (change
  camera), **CENTER**, **BEHIND** (hold: look behind) and, in the air, **BAIL** (hold to bail
  out; tap it to take up an offered task). **FIRE** (hold) and **ROCKET** are to their left.
- **Look around:** turn the phone (gyro) or drag on the right part of the screen. CENTER makes
  the way you hold the phone now "straight ahead". With **SWAP STICKS** the gyro flies the plane
  instead (OPTIONS > CONTROLS > STICKS); the gyro and its sensitivity are in
  OPTIONS > CONTROLS > FLYING.
- **Big map:** touch and hold the radar (in the cockpit, the radar on the instrument panel).
  On the MAP screen, drag to move and pinch to zoom.
- **Parachute:** after bailing out, tap CHUTE (where FIRE was).
- **Pause:** the button top right.

A connected gamepad works too (same buttons as above) and hides the touch controls.

## Run a dedicated server

Host a game that runs on its own, with no screen and no player of its own: on a spare PC on your
own network, or on a cloud machine for players on the Internet. It is the game itself, so the world,
AI and rules are the same as when a player hosts.

1. Download `freehunt1943-server.zip` from the [latest release](../../releases/latest) and unzip it.
2. Open `server.cfg` and set `name` (it's required: the name the server lists show). Every other
   setting is explained in that file: co-op or DOGFIGHT, port, password, public list or LAN only,
   the daily world reset, fighters a side, AI pilots, the round's length.
3. Start it:
   - Linux x86-64: `./freehunt1943-server.x86_64 --dedicated server.cfg`
     (needs SDL2: `sudo apt install libsdl2-2.0-0`)
   - Linux ARM64 (Raspberry Pi 3 or newer on a 64-bit OS, Oracle Ampere ...): `./freehunt1943-server.aarch64 --dedicated server.cfg`
   - Windows: `freehunt1943-server.exe --dedicated server.cfg` from a Command Prompt

Any setting can also go on the command line as `--sv-<setting> VALUE`, and the command line wins over the
file. That way one file can serve several servers started from scripts. Some examples (Linux x86-64 shown):

```
# Everything from server.cfg, the log kept in a file
./freehunt1943-server.x86_64 --dedicated server.cfg >> server.log

# No file at all: co-op, port 27943, on the public list
./freehunt1943-server.x86_64 --dedicated --sv-name "FRIDAY CO-OP"

# Friends only: a password, off the public list (joined by its code or your address)
./freehunt1943-server.x86_64 --dedicated server.cfg --sv-name "SQUADRON 303" --sv-password eagle42 --sv-visibility code

# Your own network only
./freehunt1943-server.x86_64 --dedicated server.cfg --sv-name "LAN PARTY" --sv-visibility lan

# A co-op world that never changes (one seed, no reset)
./freehunt1943-server.x86_64 --dedicated server.cfg --sv-name "THE OLD FRONT" --sv-seed 1943 --sv-reset-hours 0

# DOGFIGHT 5 a side with AI pilots, 10-minute rounds, starting once 2 players are in
./freehunt1943-server.x86_64 --dedicated server.cfg --sv-name "EU DOGFIGHT" --sv-mode dogfight --sv-fighters 5 --sv-round-minutes 10 --sv-wait 2

# DOGFIGHT, people only, 2 against 2
./freehunt1943-server.x86_64 --dedicated server.cfg --sv-name "DUEL CLUB" --sv-mode dogfight --sv-fighters 2 --sv-ai-pilots off --sv-wait 4

# Two servers on one machine, each on its own port
./freehunt1943-server.x86_64 --dedicated server.cfg --sv-name "EU CO-OP" --sv-port 27943 >> coop.log &
./freehunt1943-server.x86_64 --dedicated server.cfg --sv-name "EU DOGFIGHT" --sv-mode dogfight --sv-port 27944 >> dogfight.log &
```

On Windows the same lines work with `freehunt1943-server.exe` in place of `./freehunt1943-server.x86_64`
(without the `&`), for example in a `.bat` file. The `README.md` inside the zip lists every flag and more examples.

For Internet play, open or forward UDP port 27943 (or the one you set). Players find a public server
in MULTIPLAYER > FIND A GAME, marked with a server icon and sorted by ping.

The server writes nothing to disk. Its output is a log, one JSON line per event: who joined and left,
with call sign, IP address and UTC time, plus rounds and world resets. Cloud hosts read it as it is.
To keep it yourself, redirect it to a file: `... --dedicated server.cfg >> server.log`.
The `README.md` inside the zip covers running it as a service.

## Report a bug or share an idea

- **Bugs:** open an [issue](../../issues/new/choose) with the *Bug report* form. The device,
  firmware and game version help a lot, and a photo or screenshot even more.
- **Slow game?** Use the *Performance* form and turn on **OPTIONS > VIDEO > FPS COUNTER**
  to tell us the number you see.
- **Ideas and questions:** use [Discussions](../../discussions) or the *Idea* form.

Please search the open issues first; a thumbs-up on an existing one counts too.

## Credits

Made by hyankov. All graphics and sounds are generated by the game itself.
Uses [SDL2](https://libsdl.org) (zlib license) and
[stb_image](https://github.com/nothings/stb) (public domain / MIT).

Free Hunt 1943 is free to download and play, and you may share the official release files
unchanged and for free. Selling it, bundling it on devices that are sold, or modifying it is
not allowed. See [LICENSE](LICENSE). The source code is not public.
