# Free Hunt 1943 (beta)

![Free Hunt 1943](docs/title.png)

A free arcade WW2 air combat game for **Windows**, **Linux**, **Android** and the **R36S** (and other PortMaster handhelds).
Solo, co-op or team dogfights over the Internet or your own network.

Climb into a Spitfire, Hurricane, Mustang, Thunderbolt or even a Meteor jet and fly as long as you like over an endless world that is new every
time: green highlands, desert canyons, snowy peaks and open sea, through changing weather
from dawn to starry night. Hunt whatever you find down there and up there. There is no game
over and nobody tells you what to do: it is a sandbox, and we will let you discover the rest
for yourself.



[![Watch the trailer](docs/trailer.jpg)](https://github.com/hyankov/free-hunt-1943/raw/main/docs/free-hunt-1943-preview.mp4)

The trailer: **[watch the short cut](https://github.com/hyankov/free-hunt-1943/raw/main/docs/free-hunt-1943-preview.mp4)** (33 s) or
**[the full trailer](https://github.com/hyankov/free-hunt-1943/raw/main/docs/free-hunt-1943-trailer.mp4)** (98 s, MP4, 720p, 32 MB).

Gameplay, one unbroken take each, straight from the game with its own sound (MP4, 720p):
- **[Dogfight](https://github.com/hyankov/free-hunt-1943/raw/main/docs/gameplay-dogfight.mp4)**: a Mustang in a five-fighter furball (72 s, 26 MB)
- **[Ground attack](https://github.com/hyankov/free-hunt-1943/raw/main/docs/gameplay-ground-attack.mp4)**: a Thunderbolt's rockets into a tank column (44 s, 31 MB)
- **[Dogfight round](https://github.com/hyankov/free-hunt-1943/raw/main/docs/gameplay-dogfight-round.mp4)**: the last minute of a 2 v 2 DOGFIGHT round in a Spitfire, down to VICTORY (61 s, 27 MB)


| | |
|---|---|
| ![Over a thunderstorm](docs/above-the-storm.jpg) | ![Take-off](docs/take-off.jpg) |
| ![Dogfight](docs/dogfight.jpg) | ![An avalanche from the cockpit](docs/avalanche.jpg) |
| ![A destroyer going down](docs/destroyer.jpg) | ![Rockets into a wood](docs/woods-burning.jpg) |

> This repository is for players: downloads (on the Releases page) and the place to report
> bugs and share ideas. The game is in beta, so expect rough edges and please tell us about them.

## Download

Get the latest build from the **[Releases](../../releases)** page (these links always give the newest):

| | |
|---|---|
| Windows (64-bit) | [freehunt1943-windows.zip](https://github.com/hyankov/free-hunt-1943/releases/latest/download/freehunt1943-windows.zip) |
| Linux (64-bit x86 or ARM) | [freehunt1943-linux.zip](https://github.com/hyankov/free-hunt-1943/releases/latest/download/freehunt1943-linux.zip) |
| Android | [free-hunt-1943.apk](https://github.com/hyankov/free-hunt-1943/releases/latest/download/free-hunt-1943.apk) |
| R36S and other PortMaster handhelds | [freehunt1943.zip](https://github.com/hyankov/free-hunt-1943/releases/latest/download/freehunt1943.zip) |

A dedicated server is the Windows or Linux game started with `--dedicated`: see [Dedicated server](docs/dedicated-server.md).

What's new in the latest release: the **[Changelog](CHANGELOG.md)**.

## Quick start

- **Windows:** unzip anywhere and run `FreeHunt1943\freehunt1943.exe`. **Linux:** unzip and run `./FreeHunt1943.sh`
  (needs SDL2). **Android:** open the APK. **R36S:** copy `freehunt1943.zip` *still zipped* to
  `ports/PortMaster/autoinstall/` on the SD card, open PortMaster once and restart.
  More in [Installing](docs/install.md).
- The game updates itself: when a new version is out, the main menu says so; pick **ABOUT > UPDATE**.
  See [Updating](docs/updating.md).
- New to it? Fly the **TUTORIAL** from the main menu: it teaches your own controls.
- Windows and Linux start with keys + mouse: the mouse flies, left button guns, right button rockets, wheel throttle;
  plug in a controller and pick its preset in OPTIONS > CONTROLS.
- R36S essentials: left stick flies, R1 guns, L1 rockets, D-pad up/down throttle, L2 + R2 brakes, hold A for
  the map, Y changes the view, hold R3 to bail out. All the buttons: [Controls](docs/controls.md).

## Documentation

- [Installing](docs/install.md): Windows, Linux, Android, R36S (SD card or over Wi-Fi)
- [Updating](docs/updating.md): how the game updates itself
- [Controls](docs/controls.md): keyboard and mouse, Xbox and other gamepads, R36S, touch screen
- [Game manual](docs/manual.md): modes, flying, airfields, tasks, damage, bailing out, career
- [Multiplayer](docs/multiplayer.md): hosting, joining, game codes, finding a game
- [Dedicated server](docs/dedicated-server.md): running a server on a PC, a Raspberry Pi or in the cloud

## Report a bug or share an idea

- **Bugs:** open an [issue](../../issues/new/choose) with the *Bug report* form. The device,
  firmware and game version help a lot, and a photo or screenshot even more.
- **Slow game?** Use the *Performance* form and turn on **OPTIONS > VIDEO > FPS COUNTER**
  to tell us the number you see.
- **Ideas and questions:** use [Discussions](../../discussions) or the *Idea* form.

Please search the open issues first; a thumbs-up on an existing one counts too.

## Credits

Made by hyankov. All graphics and sounds are generated by the game itself.
Uses [SDL2](https://libsdl.org) (zlib license), [stb_image](https://github.com/nothings/stb) (public domain / MIT)
and [ENet](http://enet.bespin.org) (MIT) for multiplayer.

Free Hunt 1943 is free to download and play, and you may share the official release files
unchanged and for free. Selling it, bundling it on devices that are sold, or modifying it is
not allowed. See [LICENSE](LICENSE). The source code is not public.
