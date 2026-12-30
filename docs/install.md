# Installing Free Hunt 1943

## Windows

Unzip `freehunt1943-windows.zip` anywhere and run `FreeHunt1943\freehunt1943.exe`. Windows may warn that the app is
from an unknown publisher: choose **More info > Run anyway**. It starts full screen at your desktop's resolution (F11 or
Alt+Enter for a window), with keys + mouse; plug in an Xbox (or other) controller and pick its preset in OPTIONS > CONTROLS.
Your settings, logbook, world and `freehunt1943.log` are kept beside the exe, never in the download.

## Linux

Unzip `freehunt1943-linux.zip` anywhere and run `./FreeHunt1943.sh`. It runs on 64-bit x86 and ARM (it picks the right
one by itself) and needs SDL2:

- Debian, Ubuntu, Mint, Raspberry Pi OS: `sudo apt install libsdl2-2.0-0`
- Fedora: `sudo dnf install SDL2`
- Arch: `sudo pacman -S sdl2`

Like on Windows it starts full screen at your desktop's resolution (F11 or Alt+Enter for a window, or
`./FreeHunt1943.sh --windowed`), with keys + mouse; settings, logbook, world and `log.txt` are kept in its
`freehunt1943` folder, never in the download.

## R36S and other PortMaster handhelds (autoinstall)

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

## Android

Download the APK on the phone, open it and allow installs from that source when asked.

## The dedicated server

See [Dedicated server](dedicated-server.md).


[Back to the README](../README.md)
