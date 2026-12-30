# Updating the game

The game updates itself. When the device has a network (Wi-Fi or mobile data), it quietly asks GitHub at start whether a
newer version is out. If one is, the main menu says **NEW VERSION ... IS OUT - GET IT IN ABOUT**
under the title. Open **ABOUT** and pick **UPDATE**: the game downloads the new version, installs
it and starts again by itself. Your settings, logbook and world are kept. You can also pick
**CHECK FOR UPDATES** in ABOUT at any time.

- **Windows and Linux:** the new files go in over the old ones in the game's folder (the old ones are kept
  until it has started again), then the game starts again by itself.
- **R36S:** the download and install happen inside the game (it shows the megabytes as they come
  in; don't turn the device off while it says INSTALLING).
- **Android:** the first time, Android may ask you to allow the game to install apps: allow it,
  then go back and confirm. Later updates install without asking.

If an update fails, check the network and that the date and time on the device are right, then pick
UPDATE again.

Apart from multiplayer games you start yourself, the game only uses the network for this check and the
download, and sends nothing about you, your device or your play. Don't want the check at start? Turn off
**OPTIONS > GAME > UPDATES AT START**: then the game only goes online when you pick CHECK FOR
UPDATES or UPDATE in ABOUT.

Coming from a version older than beta-2026.11.24-41? That one needs a manual update: install it
as in [Installing](install.md) (R36S: copy `freehunt1943.zip` into `ports/PortMaster/autoinstall/` again;
Android: install the new APK over the old one). Every update after it comes in by itself.

[Back to the README](../README.md)
