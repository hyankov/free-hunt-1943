# Dedicated server

Host a game that runs on its own, with no screen and no player of its own: on a spare PC on your
own network, or on a cloud machine for players on the Internet. It is the game itself, so the world,
AI and rules are the same as when a player hosts.

It needs no download of its own: it is the game, started with `--dedicated`.

1. Download the [Windows or Linux game](https://github.com/hyankov/free-hunt-1943/releases/latest) and unzip it.
2. Open `server/server.cfg` and set `name` (it's required: the name the server lists show). Every other
   setting is explained in that file: co-op or DOGFIGHT, port, password, public list or LAN only,
   the daily world reset, fighters a side, AI pilots, the round's length.
3. Start the game itself (not the launcher script, so the log comes out on the console), from its folder:
   - Linux x86-64: `./freehunt1943.x86_64 --dedicated server/server.cfg` (in `freehunt1943/`; needs SDL2: `sudo apt install libsdl2-2.0-0`)
   - Linux ARM64 (Raspberry Pi 3 or newer on a 64-bit OS, Oracle Ampere ...): `./freehunt1943.aarch64 --dedicated server/server.cfg`
   - Windows: `freehunt1943.exe --dedicated server\server.cfg` from a Command Prompt or PowerShell (in `FreeHunt1943\`)
   - R36S, over SSH: it works (`cd ports/freehunt1943 && ./freehunt1943.aarch64 --dedicated server/server.cfg`), but it leaves the
     handheld little room for anything else.

   No desktop or graphics card is needed: with `--dedicated` the game opens no window and plays no sound.

Any setting can also go on the command line as `--sv-<setting> VALUE`, and the command line wins over the
file. That way one file can serve several servers started from scripts. Some examples (Linux x86-64 shown):

```
# Everything from server.cfg, the log kept in a file
./freehunt1943.x86_64 --dedicated server/server.cfg >> server.log

# No file at all: co-op, port 27943, on the public list
./freehunt1943.x86_64 --dedicated --sv-name "FRIDAY CO-OP"

# Friends only: a password, off the public list (joined by its code or your address)
./freehunt1943.x86_64 --dedicated server/server.cfg --sv-name "SQUADRON 303" --sv-password eagle42 --sv-visibility code

# Your own network only
./freehunt1943.x86_64 --dedicated server/server.cfg --sv-name "LAN PARTY" --sv-visibility lan

# A co-op world that never changes (one seed, no reset)
./freehunt1943.x86_64 --dedicated server/server.cfg --sv-name "THE OLD FRONT" --sv-seed 1943 --sv-reset-hours 0

# DOGFIGHT 5 a side with AI pilots, 10-minute rounds, starting once 2 players are in
./freehunt1943.x86_64 --dedicated server/server.cfg --sv-name "EU DOGFIGHT" --sv-mode dogfight --sv-fighters 5 --sv-round-minutes 10 --sv-wait 2

# DOGFIGHT, people only, 2 against 2
./freehunt1943.x86_64 --dedicated server/server.cfg --sv-name "DUEL CLUB" --sv-mode dogfight --sv-fighters 2 --sv-ai-pilots off --sv-wait 4

# Two servers on one machine, each on its own port
./freehunt1943.x86_64 --dedicated server/server.cfg --sv-name "EU CO-OP" --sv-port 27943 >> coop.log &
./freehunt1943.x86_64 --dedicated server/server.cfg --sv-name "EU DOGFIGHT" --sv-mode dogfight --sv-port 27944 >> dogfight.log &
```

On Windows the same lines work with `freehunt1943.exe` in place of `./freehunt1943.x86_64`
(without the `&`), for example in a `.bat` file. The `README.md` inside the zip lists every flag and more examples.

For Internet play, open or forward UDP port 27943 (or the one you set). Players find a public server
in MULTIPLAYER > FIND A GAME, marked with a server icon and sorted by ping.

The server writes nothing to disk. Its output is a log, one JSON line per event: who joined and left,
with call sign, IP address and UTC time, plus rounds and world resets. Cloud hosts read it as it is.
To keep it yourself, redirect it to a file: `... --dedicated server/server.cfg >> server.log`.
The `README.md` inside the zip covers running it as a service.

[Back to the README](../README.md)
