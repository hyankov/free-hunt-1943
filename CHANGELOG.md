# Changelog

What's new in the latest release of Free Hunt 1943. Only the newest release can be downloaded, from the
[Releases](../../releases) page; the notes of older ones are in this file's history.

## Next release

_Nothing yet._

## beta-2026.12.30-123 (30 December 2026)

- **Linux:** a new download, `freehunt1943-linux.zip`, for 64-bit PCs (x86 and ARM): full screen at your desktop's
  resolution, keys + mouse or a controller, and it updates itself like the other versions. Unzip and run `./FreeHunt1943.sh`.
- The dedicated server is now the game itself started with `--dedicated` (Windows, Linux, even the R36S): `server.cfg` and
  its how-to are in every download's `server` folder, and the separate server download is gone. On Windows its log shows
  in the Command Prompt it was started from.

## beta-2026.12.30-120 (30 December 2026)

- FIND A GAME's list fills the screen, shows the top 100 games and scrolls (up/down a row, left/right a page,
  or tap the arrows on a phone). [Y] searches the games' names, e.g. a friend's call sign; a game that isn't
  listed can still be joined by its code under JOIN A GAME.
- Dedicated servers: run a co-op or DOGFIGHT game on its own, with no screen and no player, on your own
  network or on the Internet. A new download, `freehunt1943-server.zip`, has Linux x86-64, Linux ARM64 and
  Windows versions. Set it up in `server.cfg`, or override any setting on the command line. A co-op world
  can be made anew every day with everyone staying in. DOGFIGHT rounds start, end and follow each other by
  themselves. Its log is JSON lines of who joined and left, with call sign, IP address and UTC time.
- Every multiplayer game has a name. A hosted game defaults to "YOUR CALL SIGN'S GAME"; change it on
  MULTIPLAYER > HOST A GAME > NAME. A game can't be hosted without a proper name.
- FIND A GAME is a table: name, game, players, lock and ping, sorted by ping from lowest to highest.
  Dedicated servers have a server icon, and official servers an OFFICIAL badge.
- A game you host from the menus keeps a daily log of who joined and left, beside your settings.
