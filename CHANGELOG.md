# Changelog

What changed in each release of Free Hunt 1943, newest first. The version you have is shown
under the title in the game (BETA 2026.11.11-10 and so on). Only the newest release can be
downloaded, from the [Releases](../../releases) page.

## Next release

_Nothing yet._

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

## beta-2026.12.30-114 (30 December 2026)

Multiplayer

- Other players are shown on every map as white planes in their side's green or red outline.
- In co-op, a player who leaves or loses his connection leaves his plane behind with a dead pilot; when he comes back he gets a new plane.
- A DOGFIGHT round that has already started can't be joined and no longer shows in FIND A GAME or the LAN list.
- Planes leaving or returning to the parked line now look the same in every player's game.

Fixes

- Fixed a crash when a ship was hit many times.
- Fixed a stutter when rock formations and landmarks came into view.

## beta-2026.12.29-113 (29 December 2026)

Multiplayer

- A crash's explosion and crater now depend on the plane's size, its speed, the fuel left and the rockets and bombs
  still on board, the same for you, the AI and other players.
- Damage to bridges, railway trestles and dams that are still standing is now shared by everyone in the game.
- Lightning, hits on standing things and avalanches can no longer be lost on a bad connection.
- Players on older versions must update to join games of this version.

## beta-2026.12.29-112 (29 December 2026)

Multiplayer

- DOGFIGHT 2 v 2 pairs by who is playing: a player alone on his side gets an AI wingman, a side of two players flies
  without one and the AI side is an ace with his wingman. Bigger rounds have no fixed pairs: the AI forms up and
  works together on its own. Single player is unchanged.
- No AI wingmen in co-op Free Hunt.
- "X JOINED THE GAME" and "X LEFT THE GAME" notices, with a chime of their own (SOUND > PLAYER CHIME).
- The pause menu no longer shuts your engine off in a multiplayer game.
- TASK OFFERS is always on in a multiplayer game, and the settings a game holds are greyed out instead of flashing
  a message.
- Co-op: more enemies wherever more players fly together, and a fair share round a player who splits off.
- Shell holes on ships show for everyone in the game.
- Everyone in a game now sees the same world: lightning bolts, a pilot bailing out and his empty plane falling,
  searchlights and flak following the same plane, critical hits and fuel tanks going up on falling planes, hits on
  houses, hangars and gun sites, avalanches, craters and scorch marks, belly landing furrows, and trees, vehicles and
  fuel burning.
- You can only join a game of the same version. FIND A GAME shows another version's game with its version, and
  joining one tells you which version the host has and which you have.

## beta-2026.12.29-111 (29 December 2026)

Multiplayer

- Everyone in a game sees every shot: rockets, bombs, flak, ships' and tanks' guns, gunners' tracers. Players' and AI
  planes smoke and burn the same in every game.
- One time of day for everyone: no hours pass on a respawn in multiplayer, and the host's clock and weather keep all
  games in step.
- Players' planes make their own radio calls (wheels up, bingo fuel, taking heavy damage, engaging, on final, bailing
  out).
- Co-op tasks are everyone's: when one player accepts, the task is the whole group's; each player is credited for his
  own part.
- Co-op takes up to 8 players; a DOGFIGHT side takes as many players as the round has fighters a side.
- In co-op, other players are white on the radar, and the map's legend shows how many players are in.
- In a DOGFIGHT everyone starts the round together, once all games have loaded.
- Other players' and the host's planes, vehicles and ships look the same in every game: shot-away wheels, dead
  engines, holes, where they burn, a jettisoned canopy, knocked-out guns and ship damage all show.
- Players' ranks show as insignia, never words; players on their wheels show on the airfield plan.
- HOST page: VISIBILITY - PUBLIC / CODE ONLY / PRIVATE; the address shown is the right one on Windows.

Also

- The cockpit's rear-view mirror shows a real picture of what is behind you (clouds and rain in it too). VIDEO > REAL
  MIRROR, on by default on Windows and Android, off on the R36S.
- In the clear and chase views, speed, height, throttle, fuel and rockets are dashboard lamps bottom right.
- The menu scene's windsock is the game's own, flying in the scene's wind.
- The update check works over any network, mobile data included, not only Wi-Fi.

## beta-2026.12.29-109 (29 December 2026)

Multiplayer (new: START - MULTIPLAYER)

- Play Free Hunt together (co-op) or a team DOGFIGHT with friends, humans on either side, with or without AI pilots
  filling the teams.
- HOST A GAME: pick co-op or DOGFIGHT, the world, AI pilots and an optional password. JOIN A GAME by address or by a
  six-letter game code. FIND A GAME lists the open games on the Internet, and games on your own Wi-Fi first.
- Joining works through home routers with nothing to set up; for strict routers the game falls back to a relay, so
  no port forwarding is needed.
- Other players' boxes and map marks show their rank and call sign with a white diamond; a call sign already taken
  gets a number. Friendly players are always on your map.
- In co-op you start on one runway together and respawn near a friend; what is destroyed, and what you explore on the
  map, is shared by everyone.
- In a multiplayer game auto aim is off, markers are WITHIN VIEW, there is no pause and no kill camera, and the
  host's clock and weather rule. Your own settings come back when you leave.
- A dropped connection reconnects by itself for 45 seconds while you fly on; the game says when there is no network,
  no answer, a wrong password or a full game, and shows a NETWORK card when the link lags.

## beta-2026.12.29-106 (29 December 2026)

Your plane

- Wheels fold up into their wells and come down again instead of popping in and out of sight.
- Touch down without the wheels fully down and it is a belly landing: you may walk away from it, but it breaks the
  undercarriage and, by chance, more of the plane, and leaves a furrow in the ground behind you. The same for the AI.
- The undercarriage can be hit: wheels jammed up or down, or one wheel shot away.
- The air brake can be hit too: sluggish, jammed, or working on one side only, which pulls the plane round when you
  use it. On every plane, yours and theirs.
- Flying through a tree is no longer always fatal: slow, you mow through it and take damage.
- The damage to your plane is shown as a row of dashboard lamps in the top right corner (engine, fuel leak, airframe,
  wing, tail, guns, undercarriage, air brake, electrics, radar), yellow through orange to deep red, with a count when
  several of one kind are hurt. The AIRFRAME card is gone.
- On a carrier's deck your plane moves with the ship, as the AI's do, and leaving the deck keeps her speed.

Bomber

- The bomb aimer's sight has one mark: the cross is where a bomb let go now would land. It has a dark outline so it
  reads against any ground.
- Bombs leave the bay only when they would fall clear of it: in a banked turn yes, inverted, in a pushover or a hard
  skid no.
- The bomb aimer's look comes back as FREE LOOK RESET says, like every other view.

Map and HUD

- The radar is the cockpit's scope in every view. Planes and big ships further than 2 km show as red or green arcs on
  its rim, longer and brighter the nearer they are.

Looks

- Rivers are drawn as smooth water along their curves instead of stepped banks, lakes and the sea no longer show
  straight lines across them, shores are sharper, and far desert cliffs shift less as you come closer.
- Runway lights carry much further through fog, rain and cloud, glow in the murk around them, and stand on proper
  light fittings. The white boxes along the runways are gone.

Controls

- The tutorial's words name the right keys and mouse buttons with KEYS + MOUSE.

## beta-2026.12.28-105 (28 December 2026)

Windows

- Free Hunt 1943 now runs on Windows. Download `freehunt1943-windows.zip`, unzip it anywhere and run
  `FreeHunt1943\freehunt1943.exe`. It starts full screen at your desktop's resolution (F11 or Alt+Enter for a window),
  uses your processor's cores and starts with the view distance, terrain and trees turned up.
- A new KEYS + MOUSE controller preset, the default on Windows: the mouse flies the plane, left button fires the guns,
  right button the rockets, the wheel (or W and S) sets the throttle, A and D the rudder, and the middle button held
  looks around. Plug in an Xbox controller and pick XBOX on the CONTROLS page. Menus work with Enter, Esc and the mouse.
- ABOUT > CHECK FOR UPDATES works on Windows too.

Controls

- The CONTROLS page has presets: R36S, XBOX and CUSTOM. XBOX puts every button where it is on the R36S, so your hands
  know the way, with the bumpers on the rudder and the triggers on guns and rockets. BUTTON NAMES and MENU SELECT let
  CUSTOM name the buttons and pick which one selects in menus. Android starts on XBOX.

Looks

- Avalanches are a solid mass of snow rushing down the slope under a cloud of powder, and leave a real scar behind:
  the broken edge where the slab let go, the scoured track, heaped snow, blocks and broken trees.
- Trees come in four looks of every kind (oak, beech, birch, bushes; spruce, pine, fir; palms, cacti and more), better
  painted, at the same speed.
- New models for fuel dumps and ammunition dumps.
- Spitfire cockpit: no more gap of sky between the canopy and the side of the cockpit.

Combat

- Anything in an avalanche's way is swept away and destroyed, planes flying low in front of it too.
- New achievement SNIPER: hit an enemy plane with a rocket from 1 km or more. DEAD EYE, its Ace version, asks for a
  fighter.
- The kill camera no longer films rocket hits from close range, runs at twice the frame rate, replays more smoothly
  and stays clear of the fireball.
- DOGFIGHT: if you and the enemy's last plane go down within 5 seconds of each other, it is a draw.
- The ground crew only refuels, repairs and rearms with the throttle at 0, for you and the AI alike.

Map and HUD

- A lost radar contact disappears as soon as anyone on your side sees the plane again, and its ghost lasts 10 seconds,
  not 45.
- FOE MARKERS and FRIEND MARKERS go back to WITHIN VIEW once.

## beta-2026.12.28-103 (28 December 2026)

Speed

- R36S: flying near and above the clouds should no longer slow the game down. Over 1,200 m it could drop to about half
  its usual frame rate.
- Fewer hitches when new things come into view: craters, roads, bridges, railways, runways, dams, rock formations and
  landmarks are now built in the background, and parachutes, ships, tanks and guns are made ready while the game loads.

Android

- Fixed: the inside of the cockpits was black on phones.

Looks

- Every mystery landmark (the ? on the map) has a new, detailed model: shipwrecks, the U-boat, the flying boat, the
  lighthouse, the radar station, the rocket site, castles, the airship, the observatory, the mine and the rest.
- Planes burn at their engines and fuel tanks as they go down, and the tanks may blow up one after another on the way.
  Trees near an explosion can catch fire, and the fire can spread.
- The B-25's tail gunner and bomb aimer have proper positions of their own.
- Muzzle fire sits in front of the guns, not back over the wings, and looks right from the cockpit, clear and chase
  views.
- Shells from flak, ships, tanks and shore guns fly as glowing shells with a thin fading tail, not as bars of light.

Combat

- Fighters on both sides now head home when they run short of fuel. If they can't make it, they land in a field or bail
  out. Badly damaged ones may go home for repairs. In DOGFIGHT too.
- Field strips and roads shake the plane less than open ground does, and landing on a road is as safe as on a runway.

Messages and sound

- Points for a kill show next to what you destroyed, not in the message list. OPTIONS > GAME > SCORE LABELS turns them
  off.
- Critical hits are one word: ENGINE, WING, TAIL, BRIDGE and so on. Damage to your own plane shows only on the AIRFRAME
  card.
- When the enemy calls for fighters, it is a radio message in red from whoever is calling. Radio lines are shorter, and
  there is less chatter in DOGFIGHT.
- A soft chime when you score. OPTIONS > SOUND has switches for it (KILL CHIME) and for the clang of your hits (HIT
  SOUND).
- OPTIONS > GAME > TASK OFFERS: turn it off and no tasks are offered.
- The map marks our transports in COVER THE DROP and our tanks in SUPPORT OUR ARMOUR.
- The screen after a crash says what the game is loading.

## beta-2026.12.26-102 (26 December 2026)

- Mustang, Thunderbolt, Hurricane, Meteor and B-25: the inside of the cockpit is all new, as the Spitfire's was last time.
  Each has its own instrument panel, dials, side walls, seat, stick or wheel, throttles and windscreen frame. They run as
  fast as before.
- Trees come up far ahead and fade in when you fly low, instead of springing up close in front of you.

## beta-2026.12.26-101 (26 December 2026)

- Spitfire: the inside of the cockpit is all new. Instruments with real glass, bezels and readable faces, worn paint,
  switches, throttle quadrant, compass, seat, stick, gunsight and windscreen frame. It runs as fast as before. The other
  planes are next.

## beta-2026.12.26-100 (26 December 2026)

- R36S: VIDEO > DETAILED GROUND is now on by default: fields, river banks and canyon rims are sharper. A benchmark on a
  real R36S held 59 to 60 FPS with it low over the ground, round a town, in a storm, in a ten-plane fight and with 18
  bombs going off. Your saved settings take it over once; you can turn it off again under OPTIONS > VIDEO.

## beta-2026.12.26-99 (26 December 2026)

- PLANES: the concrete under the big planes is now one seamless piece.
- UPDATE shows how far the download is: megabytes, percent and a bar. A download that breaks off carries on from where
  it was.

## beta-2026.12.26-98 (26 December 2026)

About 60 FPS on the R36S

- Finished pictures are now put on the screen separately, while the game already works on the next one. In the
  benchmark on a real R36S, flying, storms, ten-plane fights, bombing and the maps all run at 59 to 60 FPS.
  The cockpit view ran at 39 before. No graphics were cut for it.
- Less work for the processor in every frame: distant ground, radar, ships, vehicles and propellers.

Maps and loading

- The big map shows every square in view at once, rough at first, then sharp. No more waiting for empty squares.
- Game sounds no longer play over the loading screen.

Combat

- Damage is damage: bullets, rockets, bombs and flak hurt whatever they hit, on either side. Friendly flak can hurt
  you too.
- Computer pilots, gunners, flak crews, tanks and ships hold their fire when one of their own is in the way.
- Fuel and ammunition blowing up on the ground now hurts you if you fly too close.
- Tank shells now hurt planes, men, ships and houses. Burning fuel, avalanches and the flood from a broken dam hurt
  whatever they reach.
- Computer planes crash into houses, hangars, bridges, trucks and ships, the same as you do. Ramming and hard landings
  follow the same rules for everyone.
- An explosion near a man under a parachute throws him aside and leaves him swinging. That includes you.

Free Hunt

- You start, and start again after going down, lined up on the runway and ready to take off. After changing planes you
  still taxi from the hangar.

Main menu

- The scene behind the menu has its own weather and time of day each time: sunrise, day or sunset, clear to stormy.
- The flak bursts are gone from it, and the banks round the plane look like real grass.
- The small platforms beside the big planes now join the large one cleanly.

## beta-2026.12.25-97 (25 December 2026)

Faster on the R36S

- The game itself now comes before its background work. It used to wait for it, which showed as short freezes,
  even in calm flight.
- Far less work for the graphics driver in every frame, and the processor and graphics chip now work at the
  same time instead of taking turns.
- A building that falls no longer freezes the game for a moment.
- Dogfights with many planes are lighter.

Starting a game

- The runway, towns, trees and rocks round you are built behind the loading screen, not in front of your eyes.

## beta-2026.12.25-96 (25 December 2026)

Free Hunt

- Army bases: army camps and ammunition depots now stand in Free Hunt on both sides, guarded by heavy and
  light flak, with the owner's flag and tanks. When a base changes hands it gets the new side's flag and tanks.
- New tasks: bomb one of their army bases, or save one of ours from enemy bombers. Silencing flak, the para drop
  tasks, the front and passing bomber raids now take army bases in too.
- Bombing runs (bridges, dams, factories, depots, army bases, coastal batteries, the carrier) are only offered
  when you fly the bomber. Fighters still get convoys, trains, tanks, flak and the air and escort work.
- Because the world generator changed, a saved world is replaced by a new one the first time you start.

Tutorial

- The training island is a military island: a naval base at the port, an army camp with barracks, huts and a
  parade ground, an ammunition depot, and no towns or crop fields.
- Achievements can be earned in the tutorial, by the same rules as anywhere else.
- Failing the last lesson starts you again in the air, just before the weather turns, instead of on the runway.
- Starting again in the air no longer plays the engine start sound when the engine is already running.

Flying and HUD

- The lead ring now has the same dotted line to its target plane as the lead box.
- Holding B to look at the panel always comes in on the panel's centre, wherever you were looking.

## beta-2026.12.25-95 (25 December 2026)

Tutorial

- The training island is redrawn on the game's own land: farmland round the airfield, a snow-topped range,
  a long lake, a pass and a fjord, a river down to the bay, heath and sea cliffs.
- The island has a port, Port Merrin, with a quay, a pier, cranes and one of our destroyers, and roads with
  our convoys from the port through the villages to the airfield. They are ours: hitting them is friendly fire.
- The course balloons are real WW2 barrage balloons, painted white and orange with a big black number, each
  with its winch lorry that raises and lowers it.
- The landing lesson has a single gold mark: the airfield pointer.
- The course flies in fair weather with scattered clouds, never fog or rain, until the storm of the last lesson.
- The lessons, the Tower and the FLYING page now name your controls as you have them set: your buttons,
  swapped sticks, inverted pitch, auto level and the rest.

World and combat

- Wrecks are solid. Planes, vehicles, trains and ships go round what is left of others, and running into a
  wreck hurts. A plane shot down on a runway blocks it until it is cleared.
- A critical hit can knock out the radar of a plane or a ship. If it is yours, the radar goes dark until the
  ground crew mends it.

Map and HUD

- The big map's fog of war now shows what you can see yourself. Outside it you see your radar's contacts
  and what nearby friends report.
- The map on your lap always zooms to what you can see; on an airfield it shows the field's plan.
- The FPS counter sits in the top left corner beside the radar.
- The aim lead ring is thinner, the same as the red box, with no dot in the middle.

## beta-2026.12.24-94 (24 December 2026)

New land

- **Your saved Free Hunt world starts over.** The land is made in a new way, so the old map, captures and
  ruins no longer fit it. Your career, logbook and achievements stay.
- Rivers are real rivers now: streams join into bigger ones and run down to a sea or a lake. They no longer
  go round in rings, run uphill or stop at the edge of the snow or the desert.
- Mountains, hills and valleys belong together: ridges stand between the rivers, and every gully runs
  down to the water below it.
- Green country, snow and desert are one land that changes its look, not separate lands side by side.
- Coasts are more ragged, with more bays and headlands, and snow country has shores too.
- River banks look smooth from high up instead of stepped.

Fixes

- A dam no longer moves when the land round it changes hands.

## beta-2026.12.24-93 (24 December 2026)

Faster on the R36S

- The game no longer draws what is off the screen: planes behind you, the far side of an airfield, the
  end of a town past the edge of the picture. The new models had made this slow, most of all in the main menu.
- Planes, buildings, ships and vehicles take much less work to draw. They look the same.
- The big map's fog of war is drawn in a way that suits the R36S better.

Fixes

- The ground no longer keeps shifting in front of you when you fly in a canyon.
- A dam's gates, power houses and lake towers can be hit. Rockets used to fly through them.

## beta-2026.12.24-92 (24 December 2026)

Fixes

- Pale sheets no longer cover mountains and slow the game down, and airfields no longer lose their
  tarmac. Both came with version 90.
- LOOK BEHIND works again: it looks back only while you hold the button, over the side the enemy is on.
- Friendly planes rolling on an airfield stop behind you instead of ramming you. If one still bumps
  you, you are not blamed for it.
- Streams in the desert canyons are smooth bands instead of jagged zigzags.

## beta-2026.12.24-91 (24 December 2026)

New ground

- The ground has a new look: turf, gravel, bushes, stones and cracked rock, sharp even from high up.
  The camouflage-like blotches and the pattern that repeated in the distance are gone.
- Mountains look like rock. The texture lies on the slopes instead of smearing down them, and
  cliffs have ribs and gullies.
- Valleys are darker and ridges are lighter, so hills stand out. The greens are calmer.
- Android and the R36S now have the same ground. VIDEO > DETAILED GROUND only makes river banks and
  field edges sharper.

## beta-2026.12.24-90 (24 December 2026)

New models

- Every plane is rebuilt at its real size, from real measurements: a Bf 109 is small, a
  Thunderbolt is big, a Ju 52 has its full 29 m of wing. Better markings, canopies and paint, and
  some Bf 109s wear desert camouflage.
- New ships, control towers, hangars, tents, AA guns, trucks, trains and flak wagons.
- New bridges: stone arches, steel trusses and timber trestles. Railways have rails and sleepers.
- Train stations have a platform, a canopy, a station house and a signal box.
- Works have a trade: munitions, oil, gas or heavy industry, with storage tanks, gas holders,
  silos and ammunition bunkers.
- Towns have a town hall, a church or a mosque, gardens, trees, street lamps and a market square.
- New pilots and parachutes. New craters, burn marks and bullet marks.
- The PLANES screen has a new scene.

Explosions and damage

- One set of physics for every explosion. Anything that holds fuel or ammunition can catch fire and
  blow up, and set off what stands next to it, so a hit on an oil works can take the whole yard.
- A bomb going off now reaches planes further away. Keep your distance.
- Hits follow the shape of the new models. A hit in the right place can stop a tank, a train or a
  ship without destroying it.
- Flying close to a big fireball no longer slows the game to a crawl.

Planes and flying

- Enemy and friendly planes now fly, stall, break, run dry and overheat by exactly the same rules
  as yours. Climb rates follow the real planes.
- Wingmen and formations keep their places better.

Sky, sound and sight

- You can climb out of a storm: thick cloud on the way up, then clear sun or stars above a solid
  dark blanket of cloud. Nobody sees through it, and searchlights stop at it and light it up.
- Sounds carry as far as they should and arrive at the speed of sound. An avalanche is no longer
  heard from kilometres away.
- Red boxes no longer show through smoke with FOE MARKERS on WITHIN VIEW.
- DOGFIGHT no longer picks night, fog or bad weather by itself. It is still there if you choose it.

Fixes

- Saves survive the power being cut while the game writes them, and a failed update is undone.
- Several crashes and slowdowns fixed.

## beta-2026.12.23-89 (23 December 2026)

- A plane waiting at the hold-short line no longer sits there for a minute and a half while you stand still on the apron after the tower cleared you. The tower now sends him first and clears you again once you get moving.
- Rivers have cut their own beds: a steep earth bank runs down to the water, with a gravel line at the edge and deeper, darker water in the middle. Wide rivers no longer look like shallow flood water. Lakes keep their beaches.
- Because the rivers changed the land, your saved Free Hunt world will be generated anew on first start.

## beta-2026.12.23-88 (23 December 2026)

- AUTO AIM now works on anything with a red box: ground vehicles, trains, guns, dumps, parked
  planes, bunkers and ships too, not just planes. On a dive it leads a moving target and lets go
  in time for you to pull out.
- AUTO AIM now also works in the TUTORIAL, on the balloons and the tanks.
- LEAD MARKER BOX: a dotted line joins the aim box to its plane, and the critical-hit word stays
  by the plane itself, not the aim box.
- The weather no longer changes quickly in front of you when a DOGFIGHT round, a Free Hunt, the
  TUTORIAL or a respawn starts. It is settled before you see it.
- Your wingman forms up on you even while you circle, instead of trailing a few kilometres behind
  or overshooting and flying off.

## beta-2026.12.23-87 (23 December 2026)

- AUTO AIM (OPTIONS > GAME, off by default): once your nose is close to a target's lead, it helps
  hold your aim on it, using only the stick and rudder you have (it can't out-turn physics or
  damage), and lets go if the target shakes you off, goes down or you pull against it. While it is
  on you earn no merit, promotions or shooting achievements, though you can still lose points. It
  asks before turning on and is never active in the TUTORIAL.
- LEAD MARKER (OPTIONS > GAME): RING (the default) or BOX, which moves the target's red box itself
  to where you should shoot; its label stays under the plane.
- The lead ring is now a plain red ring with a thin dark edge, easy to see against bright sky,
  cloud and snow, and stays red when your nose is on it.
- The cockpit's orange reticle is drawn over the red lead ring and boxes, as the sight glass is
  nearer to you.
- Chase view: the free look now turns all the way round, 360 degrees, in flight and under the
  parachute. Cockpit and clear views keep the head's limit.
- The radar is always on: the MINIMAP option is gone. With the electrics dead the corner radar goes
  dark, its rings unlit grey, just like the one on the cockpit panel.
- RADIO CALLS (OPTIONS > GAME) now has three choices: AUDIO + MSG, MESSAGE ONLY (the words without
  the radio static) and OFF.
- DOGFIGHT: the zoomed-out map no longer shades red and green zones of influence.
- FOE / FRIEND MARKERS: a missing or broken setting falls back to WITHIN VIEW.

## beta-2026.12.23-86 (23 December 2026)

- TUTORIAL: balloons in the air now show on the radar, the course's marker balloons in green and
  the barrage balloons you shoot at in red.
- TUTORIAL, last lesson: the storm hits you with one lightning bolt as planned, then behaves like an
  ordinary thunderstorm instead of striking you again and again.
- TUTORIAL: when a lesson starts again (after a crash, landing under the chute or RESTART LESSON),
  the sky is reset to clear while the big word is still on screen, so you don't fly back in under a
  storm that is still clearing.
- DOGFIGHT 10 v 10 runs much smoother, above all with the map open or held on your lap in the
  cockpit.

## beta-2026.12.22-85 (22 December 2026)

- The moon no longer pops in and out of view at night. Clouds used to switch on and off in a single
  frame as the weather changed, and at night a dark cloud is nearly invisible, so the moon behind it
  seemed to pop out of nowhere. Clouds now fade in and out, and inside a cloud the moon dims only as
  much as the sky round it whitens.
- Clouds and sky: fair-weather cumulus all the way to the horizon, different kinds of cloud (flat
  decks in still air, towering dark clouds with sunlit tops), high cirrus and altocumulus lit gold
  and pink at sunset, clouds lit by the moon at night, and now and then a shooting star.
- A pilot killed in his seat now slumps onto the stick: his plane dives or zooms up into a stall.
  Planes keep their side's red or green until they hit the ground; they only go pale once the pilot
  has bailed out.
- Hitting anything of our own side gets you yelled at on the radio.
- With the electrics dead after a lightning strike, the stall horn, warning beeps, low fuel chime,
  lock tone and other cockpit sounds go silent too.
- With FOE/FRIEND MARKERS OFF, the gold task marks round those boxes and their gold off-screen arrows
  go too. Gold marks are hidden by the cockpit like the red and green boxes.
- DOGFIGHT: no penalty for any parachute kill; 2 v 2 is two pairs (you and a wingman against an ace
  and his wingman).
- Ships only throw a bow wave and wake while under way.
- TUTORIAL: the targets are boxed in red like real enemies; run out of rockets in the rocket lesson
  and you fly back to rearm, then carry on; shot balloons burn up in the air instead of falling on
  the ships; a crash or death under the chute in the last lesson restarts that lesson.

## beta-2026.12.22-84 (22 December 2026)

- The loading screen now says what the game is doing at that moment (BUILDING TERRAIN ... and so
  on) instead of a progress bar that couldn't really tell how far along it was.
- TUTORIAL: lining up for take-off is now a wide gold frame laid on the runway: stop anywhere in it,
  roughly along the runway, and it counts.
- Distances on markers (boxes, off-screen arrows, the task's mark, rocket crates and the tutorial's
  gold marks) are now measured from your plane, not from the chase camera behind it.

## beta-2026.12.22-83 (22 December 2026)

- Main menu: MAP now sits under START - FREE HUNT, next to CONTINUE and NEW WORLD (dim until you
  have a saved world).
- TUTORIAL: the first lesson starts clear of the hangar with the first taxi marker straight ahead,
  and asks you to switch to the chase view and look round first. The tower gives one instruction
  per radio call, and tells you over the radio that rockets come in their own lesson.
- TUTORIAL: the marker balloons are winched up ahead of you and back down once passed, never
  vanishing or hiding where you can fly into them, on a new course up the river gorge and round
  the mountain.
- TUTORIAL: the storm you meet out at sea clears once you are back over the island, and stays away.
- A lightning strike now puts out every light of your plane: the instrument lighting, the gunsight
  lamp and the navigation lights on the wings.

## beta-2026.12.22-82 (22 December 2026)

- TUTORIAL reworked: the tower coaches you over the radio, new steps for the views, the map and
  the sight zoom, marker balloons on the map, rockets only from their lesson, approach speed and
  glide rings for the landing, a short take-off, a storm that builds up gradually, and an area
  limit. Flying into a balloon hurts and bursts it, and shooting your own side fails the lesson. The
  tutorial always gives you a Spitfire, and at the end offers START OVER or MAIN MENU.
- A lightning strike now kills your electrics: no radar and no radio in or out, so the fog of war is
  down to your own eyes, for our own planes, ships and vehicles too.
- Fog of war on the map: no more black border, just a darker veil fading out towards our cover.
- With the engine off, one tap of throttle up always gives idle (3%), so you can pivot on the spot.
- DOGFIGHT setup page: it fades while you turn the plane, and its rows sit clear under the
  fighter's card.
- Loading screen: no fake progress bar, just LOADING with stepping dots and the current stage.
- LUMBERJACK counts only trees you bring down yourself, and an achievement that was taken away no
  longer comes straight back. In DOGFIGHT, killing a man in his chute is fair game.

## beta-2026.12.22-81 (22 December 2026)

- New world generator (your saved world is replaced by a new one on the first start): great
  lowland rivers with wide flood plains, crossed by steel truss bridges on stone piers (they can be
  dropped, and anything on them falls in the river), and no more towns in canyons.
- TUTORIAL, from the main menu: eight lessons on a hand-built island that teach your own controls,
  from taxiing and take-off through flying, speed control, gunnery on barrage balloons, rockets,
  landing and rearming, to a last lesson with a surprise in it.
- Fog of war: each side knows only what its radar, its eyes and its radio picture show, for you
  and the AI alike. The big map fogs everything outside our cover, with lost contacts as ghosts.
  Radar stations are neutral landmarks.
- Destruction now stays in your saved world: buildings, wiped-out places, bridges, dams, guns,
  dumps and airfield buildings stay down. A place with every building down has its name struck
  through on the map.
- Wingman: now and then one of our fighters flies on your wing and covers your six, sometimes
  taking off right behind you from the field. Every plane now flies in formation and steers clear of
  others.
- DOGFIGHT: bigger islands, home fields on random bearings, and the enemy's field hidden on the
  map until you find it. ATOLL is now an archipelago with empty islands to keep you guessing. The
  map opens closer in, and the round starts with most planes already up.
- Big guns on destroyers, tanks and the coast throw white smoke. Destroyers have four 5-inch mounts
  that train and elevate, and both destroyers and carriers have much more detail.
- Our fields scramble their fighters when strafed, and enemy raids sometimes go for our airfields.
- The big map groups things close together into one icon with a count.
- Menus: every choice that does something is now a button.
- Fixes and tweaks: an offered task you have not taken up is withdrawn when you go down; only your
  own hits clang; after a crash the camera pulls out of the blast; no radio once you are out of
  the plane; an enemy ship can fish you out of the sea (captured); enemy pilots who bail out fly on
  a moment first.

## beta-2026.12.16-80 (16 December 2026)

- New world generator (your saved world is replaced by a new one on the first start): mesas,
  buttes and rock arches stay clear of canyons, water and shores, and stand firmly on the ground.
- Random encounters in Free Hunt: every so often you run into something already under way ahead
  of you, such as a bomber raid with a horde of fighters coming up to meet it (either side), or a
  big furball. They are not tasks; join in or fly on.
- Tank battles: tanks fire at the other side's convoys, guns and trains, and opposing tank columns
  leave the road to fight it out in the open. New task SUPPORT OUR ARMOUR.
- TASK LOST now shows under the big word before you respawn, not after.

## beta-2026.12.16-78 (16 December 2026)

- R36S: D-pad left/right now LOOK LEFT/RIGHT while held, snapping back when you let go. Brakes are
  L2+R2 together. This update resets any custom button bindings to the new defaults.
- A stopped propeller now rocks back and forth as the airflow and your rolls push it, and more in
  a storm, instead of standing dead still.

## beta-2026.12.16-77 (16 December 2026)

- New VIDEO > VEGETATION setting: how far away trees are drawn, from 1.2 km up to 5 km. The default
  is 1.2 km on the R36S and 3 km on Android.
- A safe chute landing in enemy land now reads CAPTURED / BEHIND ENEMY LINES.
- No radar while you are bailed out, in any view.

## beta-2026.12.16-76 (16 December 2026)

- Taxiways now look like the runway, so they are easy to see.
- Grass field strips are dirt, and the wheels shake hard on dirt and hardly at all on asphalt.
- Better view over the nose from the cockpit: the nose sits lower under the sight line, and the
  pilot cranes up over it when the target you are aiming at drops just under it.
- Off-screen arrows all look the same, sit at the screen border and show at most 3 at a time
  (task first, then enemies, flak, home).

## beta-2026.12.16-75 (16 December 2026)

- Updating runs to the end by itself: once you press UPDATE there are no Install/Restart prompts
  and no going back. The game saves and restarts on its own.
- Knocking out the control tower at a main base now stops its air raid siren.
- When you are blinded by the sun or a searchlight, the cockpit radar washes out with the rest of
  the cockpit.
- No penalty when the blast of your own crash kills a man in his parachute.
- No STALL warning after you bail out.
- Fixed the cockpit radar flickering when you look around.

## beta-2026.12.16-74 (16 December 2026)

- In a fighter's cockpit the big map is now a paper sheet on your lap: hold the map button and the
  view swings down onto it.
- Cockpit panel radar: bigger red and green dots, and no radio icons on it.
- Fixed a radio icon sometimes showing on the radar with no dot beside it.
- Critical-hit words now appear on the side of the box opposite its label.
- DOGFIGHT: named pilots and carriers get two-row labels (name, then model and distance). Call
  signs show only on a box of one; a group box reads like any group (SPITFIRE X2, FIGHTERS).

## beta-2026.12.15-73 (15 December 2026)

- New VIDEO option DETAILED GROUND: the new unique ground, now light enough for the R36S. Off by
  default on the R36S, on for Android.
- R36S: the detailed ground is prepared without the extra GPU work that slowed release -70.

## beta-2026.12.15-72 (15 December 2026)

- R36S: fixed bright red patches on farmland.

## beta-2026.12.15-71 (15 December 2026)

- R36S: the new ground is switched off for now (red patches, low frame rate); back to the previous
  ground until fixed.

## beta-2026.12.15-70 (15 December 2026)

- The ground is all new: no more repeating texture. Every patch of land has its own colour, bumps,
  light and shadow, so mountains, gorges and mesas look much sharper.
- Farm country is a patchwork of fields with hedgerows and oaks along their edges.
- On Android the ground is drawn in finer detail still.

## beta-2026.12.15-69 (15 December 2026)

- The cyan AIRFIELD / CARRIER marker no longer covers the field: it goes away while the field is in
  plain sight within about 3 km, and comes back if you fly off, look away or lose it in fog or behind a hill.
- Landing safely under your parachute now shows a green word (SURVIVED, SWAM ASHORE, RESCUED) as the
  screen fades out, in place of the small notice.

## beta-2026.12.15-68 (15 December 2026)

- Fixed holes and coarse, sharp patches of sea in the ground close by: the nearest ground and any
  gaps are now built first.
- Respawning: the world fades out under the red word, your new field is fully built while the
  screen stays dark, then the world fades back in. No more holes or rough ground at the new field.

## beta-2026.12.15-67 (15 December 2026)

- Muzzle fire everywhere: you can see the flames at your own guns from the cockpit, rockets burn
  bare for their first 45 m, and guns on the ground and on ships flash as they fire.
- The task's ace is marked only when its red box would show (WITHIN VIEW), and its label shows a
  star and the pilot's name, with the model and distance on a second row.
- Landing safely under your chute (or swimming ashore) in enemy land now means CAPTURED, then a
  new plane at our field. The logbook counts your captures.
- ABOUT: UPDATE starts the download straight away, with no confirmation step.
- BUSH PILOT: the takeoff must be from the same spot in the same plane, away from any airfield
  and its ground crew.

## beta-2026.12.15-66 (15 December 2026)

- New world generator (your saved world is replaced by a new one on the first start): mountain
  ranges stand between the rivers with foothills and flood plains, snow lies on the high ranges,
  deserts sit in the lowlands, and regions are about 1.5 times wider.
- The radar shows only what flies and big ships: planes in the air, parachutes, destroyers and
  carriers, in red and green only.
- No corner radar in the cockpit view (the panel radar stays).
- In the cockpit the gun heat shows as the reticle's colour, orange to red and pulsing while the
  guns are locked. The heat bar and the GUNS OVERHEATED label are gone.
- Firing with no rockets left gives a click and a buzz.
- Ship damage shows as torn hull breaches and burn marks.
- Our own searchlights no longer hunt you down and lock onto you.
- DOGFIGHT: the result plaque and scoreboard come 4.5 seconds after the round is decided.
- Plane guns show a flickering muzzle flame as they fire, yours and the enemy's.

## beta-2026.12.14-65 (14 December 2026)

- Simpler HUD: one plain red or green box per plane, nothing drawn inside it, and no padlock.
  The X/Y button (touch: BEHIND) is now LOOK BEHIND: hold it to look over your shoulder towards
  the nearest enemy (or the low wing's side when nothing is about).
- Foe and friend markers now default to WITHIN VIEW and fade in and out. Your old settings are
  moved over once.
- The lead pipper allows for a turning target. In the chase and clear views the sight is white
  and turns yellow, orange and red as the guns heat up, and its ticks work as a level.
- A critical hit shows a short word by the target's box (ENGINE, PILOT, WING, TAIL, ON FIRE,
  TAKING WATER...). The hit ticks and the note under the sight are gone.
- Planes hide in and behind clouds, big explosions block your view, and a plane in the sun is
  lost in its glare.
- The fighter cockpits have the radar as a panel instrument (it glows softly at night). Rockets
  are silver with red tips. The Spitfire's windscreen frame is about half as thick.
- The view shakes from hits, guns and rolling over rough ground. Rain covers the whole canopy
  when you are slow, and flying through a splash wets the glass.
- Tasks must be accepted: press the bail button (touch: TAP BAIL) within 10 seconds, or the
  offer goes away.
- Coming down in open sea under your chute, you drown unless land or one of our ships is close.
- Any plane that loses all its engines glides down and lands, on its own runway or on its belly.
  Dead engines are silent.
- Hits can stop a convoy vehicle, a train's engine or a ship without destroying it.
- Ships: hits on the hull flood and sink her, the bridge jams the helm, funnels slow her, and the
  damage shows. Sinking ships go all the way down, sometimes break in two, and their hulls are
  complete below the waterline. AA guns on ships and flak wagons can be knocked out on their own.
- Every blast digs a crater and scorches the ground, crashed planes and wrecks too.
- Trains whistle coming into and leaving a halt, and when hit.
- Enemy airfields scramble their fighters and sound the siren when attacked or when they spot you.
  Surprise kills no longer call for help.
- The DOGFIGHT scoreboard shows rank insignia and your call sign in gold.
- Simpler VIDEO page (view distance, terrain detail, FOV, FPS), with new defaults of 90% terrain
  and 3.5 km view distance.
- Fixes: a gap under plane tails, cloud puffs spinning when you fly close past them, and no flak
  cue for your own guns.

## beta-2026.12.14-64 (14 December 2026)

- Reworked cockpit windows and frames on the Spitfire (armoured arch frame with rivets and a
  mirror), Mustang, Thunderbolt, Hurricane, Meteor and B-25, made for the view from the seat.
- RESET PROFILE now lives in PROFILE and resets everything: the saved world and its map, career,
  logbook and achievements, and gives you a new random call sign. CAREER no longer has a reset.
- Off-screen arrows now carry the full label of what they point at (type, distance, rank), with
  the words beside the arrow.
- The padlock (X) only locks on to enemies that have a red box. The marker options now read OFF,
  ALL and WITHIN VIEW (your settings are kept).
- Damaged and falling planes trail thick, billowing black smoke.

## beta-2026.12.09-63 (9 December 2026)

- Cleaner menus: no headings or BACK rows, a BETA badge under the title, and the ABOUT page is a
  QR code to the game's GitHub page. On phones the [A]/[B] key hints can be tapped. The main menu
  fades while you turn the plane, and PROFILE shows your call sign.
- Grass airfields: their dirt taxiways are now clearly visible on the ground. Landed on a field,
  the map opens zoomed on the field's plan.
- The airfield plan on the map only appears close to a field with the map aimed at it, and no
  longer drags the map's view towards the airfield.
- Parachutes swing: a plane buzzing past or a strong wind makes the canopy wobble and throws the
  man about, and gusts blow him off course.
- Sun and searchlight glare: when you are truly blinded the view washes out white, and in
  REALISTIC marker mode the boxes disappear then too. AI pilots and gunners are blinded the same way.
- Radio: in Free Hunt you only hear calls from nearby (alerts and maydays from further off);
  calls about your task and in DOGFIGHT still carry far.
- Zooming the sight now brings marker distances in fully, and the red edge arrow only shows for a
  plane that would get a box.

## beta-2026.12.09-62 (9 December 2026)

- New PROFILE entry on the main menu: your call sign, CAREER and LOGBOOK in one place. The call
  sign is now changed only there (no longer under OPTIONS > GAME).
- Radio messages too long for the screen wrap onto a second line instead of running off the edge.
- The map only shows a radio icon where it also shows who is speaking, and the HUD's radio icon
  follows FOE/FRIEND MARKERS (none when markers are OFF, or for an unseen speaker in REALISTIC).
- With the throttle at 0% the engine is off, so the plane can no longer turn on the spot.
- Your rocket launch sounds are no longer cut off in a busy fight.

## beta-2026.12.09-61 (9 December 2026)

- Much more variety: enemy waves, bombers and tankers, fighter types, B-17 formations, convoys,
  trains, ships and area tasks no longer play out the same way every time you load your world or
  respawn. Bombers and tankers now cross the area on their own course instead of always heading
  straight at you.
- Nothing appears out of thin air any more: planes, convoys, trains, ships and guns arrive from
  beyond your view distance. Fighters scrambled from an airfield you can see taxi out from their
  parking spots and take off.
- After going down you never restart at the same airfield twice in a row when another friendly
  field you've discovered is in reach.
- Respawning hours later: old crashes and fires have burnt out.
- Pick your own call sign (asked once at first start, also under OPTIONS > GAME). The control
  tower talks from the tower, clears you for take-off or tells you to hold short.
- The lead pipper only shows when its target's box does; zooming the sight brings boxes and
  labels closer too.
- An empty tank or dead engine pulls the throttle to idle and holds it there.
- On the ground, full rudder at idle turns the plane on the spot.
- MAP: fully zoomed in near an airfield it shows the field's layout.
- Cockpit gun heat bar only shows while the guns are warm.
- Airfields refuel, rearm and repair only once you have come to a full stop (same for the AI).

## beta-2026.12.08-60 (8 December 2026)

- Parked planes at airfields now get HUD boxes too: ours green, theirs red, named by type.
- Air raid sirens only sound while there is danger nearby, stopping about 20 seconds after it
  passes, then a short all clear. They are silent after you respawn, and their volume over
  distance follows the rest of the game's sounds.
- Knocking down an airfield's control tower silences its siren at once.

## beta-2026.12.08-59 (8 December 2026)

- Air raid sirens: towns, cities, works and paved airfields sound the alert when enemy bombers or
  para transports come near, and the all clear afterwards. Ours wail like the British two-tone
  siren, theirs like the German one; you hear them from afar, late by the distance. A field whose
  tower is destroyed stays silent.
- A searchlight shining straight at you dazzles you like the sun. Enemy and friendly pilots, flak
  and ships now see by the same rules as you: night, weather, sun and searchlight glare, and
  hills or clouds in between. At night heavy flak is aimed by radar.
- FOE MARKERS and FRIEND MARKERS are now ON, OFF or REALISTIC (ON by default). REALISTIC only
  boxes what you could actually make out with your own eyes.
- Menus: all text is bigger and the same size on every screen, including the ABOUT page. On the
  PLANES screen the plane's card fades while you turn the plane.
- DOGFIGHT: shooting at the enemy field's guns no longer calls in fighters, and there are no
  airfield alarms.

## beta-2026.12.08-58 (8 December 2026)

- New ABOUT page on the main menu: the game's GitHub address, your version next to the latest
  one, and CHECK FOR UPDATES / UPDATE buttons. The main menu now just hints when a new version
  is out and points you to ABOUT.
- The game checks for a new version once when it starts (it waits up to a minute for Wi-Fi).
  OPTIONS > GAME > UPDATES AT START turns that off; the button on ABOUT still works.

## beta-2026.12.08-57 (8 December 2026)

- Ships keep clear of small islets and shores, and no longer hug the coast at the ends of their
  routes.
- With FREE LOOK RESET set to ON STICK, the rudder (L2/R2) no longer snaps the view back.

## beta-2026.12.08-56 (8 December 2026)

- DOGFIGHT: our pilots' boxes show their call signs, with their rank as an insignia in front.
  Enemy planes read FIGHTER from afar and their model up close, with only the rank insignia
  (their call signs aren't known to us). Rank words are gone from Free Hunt's plane labels too.
- DOGFIGHT: both airfields are always full bases with a long paved runway.
- DOGFIGHT: flying the Meteor, the scoreboard no longer lists you as an FW 190 D-9.
- In the cockpit view the gun heat bar always sits on the bottom edge of the gunsight glass.
- Mesas and rock formations no longer vanish or show through the ground ahead of it.
- Grass field strips now stand out clearly from the ground around them.
- Fighters in a steep turn look further round it, so they no longer fly into a peak side-on.
- Rockets on a road bridge with a dipping deck now bring it down.
- A new trailer: take-off, a train calls for fighters, shot down, bail out.

## beta-2026.12.08-55 (8 December 2026)

- **Your saved Free Hunt world will be generated anew** on the first start: airfields were redesigned.
- Airfields: taxiways now run from the runway ends to the hangars and parking, there are five
  different layouts, and small grass field strips (no tower, no lights, but they still refuel,
  rearm and repair you).
- Far roads, railways, runways and taxiways stay solid lines instead of breaking into staggered dashes.
- Weather stays where it is on the map and changes in place over time instead of drifting
  across it. No more anvil clouds; distant rain shows as dark towering clouds out to 16 km.
  Clouds no longer turn with your view. Flying into or out of rain is gradual.
- Waterfalls in mountain gorges, with spray at the foot that wets your windscreen. Flying low
  and fast over water wets it too.
- The terrain no longer pops as its detail changes in front of you. The MAP is sharper between
  zoom steps. Snow and sand are less washed out, the ground's grain repeats less.
- Bombs and rockets char the ground round their craters, tanks off the road leave tracks, felled
  trees leave stumps.
- Every plane's guns fire from where they really sit (eight on the P-47, six on the Mustang...),
  and a hit can knock out a gun. The muzzle flash lights the wings, not the cockpit.
- The view looks into your turns (OPTIONS > FLYING > LOOK INTO TURNS) and a new FREE LOOK RESET
  setting (AUTO, NEVER, ON STICK). From the cockpit, HUD markers are hidden behind the cockpit and
  your own airframe.
- No flak fires at you in your parachute, and only about one enemy fighter in 10 comes for you.
  A plane or a falling wreck that hits a man in a chute kills him, and a plane tearing past
  shoves him with its wash.
- Ranks for everyone: pilots on both sides, flak crews and ship captains go up in rank as they
  shoot things down, shown with their rank name and insignia (air, army or navy style) on their
  boxes and on the big map. Higher ranks aim better and are worth more points. A pilot of theirs
  who fights his way up to ace is a full ace, and you may get a task to hunt him.
- Smarter pilots: experienced ones fly real manoeuvres (high yo-yo, split-S, Immelmann, scissors)
  and call them on the radio; pilots go to help a friend with a bandit on his tail, gang up on one
  target and fly in pairs when there's nothing to fight. About half the fights now happen down low.
- Flak and ships of both sides now fight each other's planes, and destroyers duel enemy ships.
- An airfield whose control tower is destroyed goes dark and has no runway control: planes can
  collide there, and night landings there go wrong more often.
- Enemy calls for fighters show on the radio like ours, with a red radio icon.
- DOGFIGHT: every pilot has a call sign on the radio and the scoreboard. Bailing out waits until
  your chute is down; a badly hurt last man must land to win (a crash or bail-out is a draw); the
  world pauses when the round ends.
- Respawn: after you're shot down, crash, land in your chute or run dry, you start at a random
  friendly airfield you've already seen on the map, 6 or 12 hours later, with the old fight gone.
- Smaller fixes: a dead pilot's plane only smokes as hurt; your rockets clang on a hit; wrecked
  vehicles roll to a stop and sinking ships keep their way; searchlights swing onto you over a
  second or so; crashes on mesa tops burn there.

## beta-2026.12.02-54 (2 December 2026)

- DOGFIGHT islands: mountains near the coast now slope down to the sea instead of ending in a
  sheer wall with smeared, stripy texture at the shore. Most noticeable on the winter islands.
- DOGFIGHT scoreboard: the numbers are in the normal game font again, so they are easy to
  read; only the kill tallies stay in chalk.

## beta-2026.12.02-53 (2 December 2026)

- Jets now start like jets: the starter's rising whine, igniter ticks and a soft whoomp as the
  fuel lights, instead of a piston engine's pops. A jet whose engine is off no longer keeps
  pushing: it glides like any other plane.
- The radio icon on the HUD shows only for a speaker you could actually see: a plane or unit
  close enough to have its green box, or a town, works or airfield within view range.

## beta-2026.12.02-52 (2 December 2026)

- The Meteor no longer sinks into the ground in the PLANES preview; every fighter now stands
  on its own wheels there.
- A Meteor you pick now stays your Selected Aircraft after you restart the game (it used to
  go back to the Spitfire).
- DOGFIGHT: both teams always have the same number of jets. Fly the Meteor and one of
  their aces comes up in a Me 262.

## beta-2026.12.02-51 (2 December 2026)

- Jets. The Gloster Meteor F.3 joins our side and you can fly it in Free Hunt and DOGFIGHT.
  It tops out at 959 km/h and keeps pulling at speed, but it is sluggish when slow, its
  engines take about 4 seconds to spool up, it turns wide and burns fuel fast. Now and then
  (about one fighter in 25) the enemy sends up a Me 262, the fastest plane in the sky. Both
  have their own turbine sound. New achievement: SWALLOW HUNTER.
- The B-17 Flying Fortress flies with us: escort tasks bring a box of four, and now and then
  a box of three passes over on its way to the front. It has top, tail and ball turrets.
- Planes with more than one engine (B-17, Ju 52, B-25, Ju 88, yours too) lose their engines
  one by one: a hit engine smokes and loses power, a dead one stops its propeller. The plane
  flies on, slower, and only glides once every engine is gone. Your own bomber pulls toward
  the dead side. New tasks: CRIPPLED FORTRESS and FORTRESSES HOME.
- Tanks now look like what they are: Shermans and T-34s for us, Panzer IVs and Tigers for
  them, and anti-aircraft half-tracks in the columns. Tigers are tough. Some convoys are tank
  columns, and a tank stuck behind a wreck drives round it through the trees, knocking them
  down. New task: STOP THE TANKS. New achievements: TIGER HUNT and ROAD CLOSED.
- Coastal defences: concrete bunkers by the water and heavy guns behind them along many
  shores. They fire at ships and at planes, and destroyers shell them back. New task: CLEAR
  THE BEACHES, knock out a battery while our destroyers wait offshore for the landing.

## beta-2026.12.01-50 (1 December 2026)

- Paratroopers now take a town or works only if more than half of them land close to it.
  Men shot in their chutes, blown away by the wind or landed in the water count against
  the drop.
- The planes look much more like the real ones. The Bf 109 G has its own look: a boxy framed
  canopy, a big round spinner, a chin oil cooler and gun bulges. The Ju 52 is slab-sided and
  corrugated, and the Ju 88 has its own model with the framed glass nose. The Hurricane,
  Fw 190 A and D-9, Mustang, Zero and B-25 were reshaped after period drawings: tails, noses,
  the B-25's gull wing, long engine nacelles and twin fins.
- Planes carry their real national markings: RAF roundels, the American star and bars, the
  German cross and the Japanese hinomaru.
- No more tile pattern on the planes, and the transport's windows and door no longer stick out.
- In the PLANES display, the big planes stand on the ground instead of hovering.

## beta-2026.12.01-49 (1 December 2026)

- Water looks real now: it reflects the sky, long swells roll across it, the sun (or moon)
  throws a glittering path on it, and near the shore you can see through the shallows to the
  sand and rocks below. Splashes are bigger, with spray, mist and foam.
- Flying fast and low over water leaves a misty trail behind a plane; fly through someone's
  mist and your windscreen gets wet, with drops that stick to the glass and run in the airflow.
- Desert and snow country no longer look repetitive from the air: sand changes colour from
  region to region, with gravel plains, white dry lake beds and scrub; snow country has woods
  of every size, open snowfields, wind-scoured heights and valleys thawing through.
- Mountains look better: different kinds of rock with layered beds, lit ribs and shadowed
  gullies (snow lying in them in cold country), and steep faces no longer look smeared.
- Shot-down planes no longer all fall the same way: some snap-roll, some go into a spin or a
  flat spin, some tumble end over end, partly by chance and partly by what was hit. Your own
  plane may spin in too when you are shot down.

## beta-2026.12.01-48 (1 December 2026)

- Trains now vary in length with their line: short local trains between towns, long goods
  trains on long lines. Longer trains may carry a flak wagon with a four-barrel AA gun that
  shoots back (sometimes one at each end).
- Green country no longer looks repetitive from the air: farmland comes in districts with
  their own field sizes and furrow directions, woods thicken and thin from region to region,
  and the meadows change shade across the land.
- Dogfights look more like an old WW2 film: a hit plane's smoke hangs in the sky as a long
  trail and a falling one draws its black arc to the ground, firing fighters stream gun
  smoke, more tracers, a plane tearing past close by (or its wash) jolts you, and your own
  guns shake the view. Enemy fighters come back round for another pass sooner.
- Running over a man in a parachute now splashes blood on the canopy glass itself (it stays
  on the windscreen as you look around and streaks in the airflow) and, for a while, on your
  wings and nose. Rain washes it off.
- Dogfight: the end screen has an old-school chalk scoreboard with every pilot's plane, kills
  (as tally marks), damage done and gun accuracy, plus each side's totals.

## beta-2026.12.01-47 (1 December 2026)

- Explosions are bigger and more spectacular: a larger fireball, burning debris flung out on
  arcs trailing flame and smoke, and on the ground a ring of dust racing out from the blast.
- Steam trains and ships smoke much more: a locomotive under way trails a big dark plume, and
  destroyers and carriers leave a long, thick funnel smoke trail you can spot from afar.
- Avalanches leave a white trail of snow down the slope behind them.
- Now and then a sunrise or sunset is vivid: a red-orange sky low towards the sun, a pink belt
  opposite, coloured clouds and a red afterglow.
- Dogfight: the radio is chattier, keeping you up to date with the fight. New OPTIONS > GAME >
  RADIO CALLS switch, and radio calls now sound like real radio static.

## beta-2026.12.01-46 (1 December 2026)

- Cracked canopy glass now stays where it was hit, at random places all round the canopy,
  instead of moving with you as you look around. The cracks also look more like real
  shattered glass and stop at the frames.
- New menus: the game now starts at a main menu over the plane showroom, with no world loaded.
  START offers FREE HUNT (CONTINUE your saved world, or NEW WORLD, which asks first if you have a
  save) or DOGFIGHT. The plane you pick on the main menu is the one you fly. EXIT TO MAIN MENU
  saves your Free Hunt world. The main menu's MAP shows your saved world.
- Flight model: how hard you can turn now depends on your speed, up to 8 g. The tightest turns are
  around 370 km/h and fast planes turn wider. Pulling too hard when slow stalls the wing (buffet
  and a STALL - EASE OFF warning), and a deep stall drops the nose and a wing. The enemy flies by
  the same rules. Landing speeds are unchanged.
- Enemy fighters that get on your tail now track you and shoot properly, but like men, not
  machines: their aim wanders, they react late to your turns and now and then misjudge the lead.
  Aces are better, but they make mistakes too.
- Radio calls: our planes, convoys, trains, ships, guns and towns within 15 km now call out what
  is happening to them (engaging, a bandit on someone's tail, hit, bailing out, bombs away and
  so on) in the message feed, without spamming it. The speaker is marked on the HUD and radar,
  and the big map shows the last call when you open it.
- Planes that go down now leave burnt-out wrecks. One blown apart in the air falls in pieces and
  goes off again where it hits; whole crashes lie where they hit. Wrecks stay until you look away.
- The air brake takes 20% off the throttle each time you press it in the air.
- You are no longer credited with kills you had nothing to do with: a plane counts as yours only
  if you struck the last blow or did at least half of its damage.
- Flak and searchlights no longer see you or shoot at you through hills, and searchlight beams no
  longer cut through mountains.
- Sea cliffs: the white chalk walls that kept shifting are replaced by weathered rock faces over a
  pale scree slope (black basalt on the volcanic isles). Worlds are regenerated once for this.
- Dogfight: the islands are 25% bigger and no longer round, with bays and headlands, and the
  airfields are further apart.
- Far storms now look solid from every side instead of turning to face you like a flat picture.
- When a bridge is dropped, the vehicles on it fall with it, and the ones behind that can't stop
  in time roll in after them. Road and railway bridges behave the same.
- Wings now hit trees and cacti, yours and the AI's, on the ground and when flying very low.
- Hangars, planes, lights, smoke and tracers are now hidden in a fog bank like everything else.
- Bailing out switches to the outside view until the chute opens; after you respawn you get back
  the view you had.
- AI pilots take as long to bail out as you do.
- Carrier deck: you can turn round on a held brake, and rolling off the end of the deck no longer
  blows you up.
- Mesa tops are smooth ground: landing on one no longer damages you.
- Ground crew now mend broken parts as the repair goes, so REPAIR 100% means a whole plane with a
  working engine.
- Career: losing a rank now takes merit away, so you can earn the rank back.
- The windsock hangs limp in calm air, and fair-weather wind now comes and goes, sometimes calm.
- Carriers have a proper big island, gun houses, a crane and deck crew, closer to the real thing.
- The quick map (held button) keeps its zoom when you let go, and the zones of influence show by
  its own zoom. The MAP can always zoom out to the zones.
- The propeller no longer flashes a black disc for a frame as it spins up or down.

## beta-2026.11.25-45 (25 November 2026)

- Dogfight: the island now grows with the teams: about 50 km2 for 1 or 2 a side, 100 km2 for 5
  and 200 km2 for 10, with the two airfields further apart.
- Dogfight: enemy planes no longer fly off the island. They turn back near the edge, and past it
  their engine cuts out just like yours.
- Dogfight: landing no longer offers the hangar; you fly one plane a round. The airfields still
  refuel, repair and rearm.
- Dogfight: the end of a round is a big VICTORY or DEFEAT in the middle of the screen, up for
  the whole countdown, and DEFEAT now shows over your wreck too.
- Carrier landings: fighters coming in high on final get down to the deck instead of waving off
  every pass.
- Enemy fighters diving at a very steep peak now turn round it instead of flying into it.
- Ships that could not find a sea route no longer hug the coast a hundred metres off.
- No more points lost when the enemy blows up one of our trains, fuel trucks or dumps: whatever
  goes up afterwards counts for whoever set it off.
- Storm fronts no longer flicker and clip when you look straight into them, and a thunderstorm
  is now a column under its anvil instead of a funnel.
- Distant town and runway lights at night fade into the fog with the ground instead of floating
  in the sky.

## beta-2026.11.24-44 (24 November 2026)

- Explosions now depend on the fuel aboard: a truck, train wagon, ship or dump with full tanks goes
  up bigger and hits harder around it than one running nearly empty. Fuel trucks, tank wagons and
  fuel dumps are always well filled.

## beta-2026.11.24-43 (24 November 2026)

- The same rules for everybody: an enemy round now hurts you as much as yours hurts them (it did
  about a third before), rocket blasts hit you as they hit enemy fighters, enemy guns overheat
  like yours, and AI planes burn fuel, go home to refuel and glide when they run dry. Expect the
  enemy to be a lot more dangerous.
- Dogfight: in bigger rounds up to four planes a side take off from the field and the rest start
  in the air over it, so the fight starts sooner. Planes taxi out faster, one behind the other.

## beta-2026.11.24-42 (24 November 2026)

- New DOGFIGHT mode. START now offers FREE HUNT (the game as before, CONTINUE or NEW WORLD) or
  DOGFIGHT: a round between two teams of fighters, 1, 2, 5 or 10 a side, on a small island
  (about 50 km2) of green country, desert, winter or a coral atoll, with the sea all round. You
  can also pick the starting time of day, weather and island, or leave them RANDOM.
- In a dogfight both teams take off one by one from their own airfield, each guarded by AA guns
  that fire at the other side's planes. Aces fly on both sides (more in bigger rounds), everyone
  knows where everyone else is, and the airfields still refuel, repair and rearm.
- Fly too far off the island and you are told to TURN BACK; keep going and the engine cuts out
  until you glide back in.
- Go down in a dogfight and the round is lost: there is no second plane. The last side flying
  wins, but if you are the last one left and badly hurt, you must land to a full stop or come
  down safely under your parachute. Then the game returns to the main menu, with your Free Hunt
  world as you left it.

## beta-2026.11.24-41 (24 November 2026)

- A new world is generated the first time you start this version: the world generator has
  changed a lot (airfields, ports, sea routes, atolls, a new landmark).
- Atolls in the open sea: coral rings with little palm islands, passes and lagoons.
- Searchlights at night now light up the haze as soft beams, glare when one points at you, and
  light up your plane when they catch you. Night flying over defended towns runs much
  smoother.
- Fuel tankers and fuel dumps catch fire easily, and new ammo dumps explode spectacularly.
- A promotion is announced on the centre plaque with the new rank's sleeve badge.
- Houses, hangars and control towers are proper detailed models, styled by region and town.
- Airfields are no longer built across roads or water.
- Planes steer on the ground like real taildraggers, building up the turn.
- Landing to a full stop idles the throttle. New achievement SEAT OF THE PANTS for a landing flown
  from the cockpit view.
- Flying into a ship says KAMIKAZED, and crashing into a dam, bridge or deck says CRASHED, not
  DITCHED. Running out of fuel away from an airfield gives you a new plane at the nearest strip.
- The ace you are tasked to hunt has one gold-marked edge arrow instead of two.
- The view shakes with the damage you take, and firing a rocket gives it a kick.
- Holding A on the R36S shows a quick big map you can pan and zoom with the sticks, d-pad and
  shoulder buttons without pausing.
- At night, town lights glow in house windows instead of being scattered over fields. Enemy
  airfields are blacked out except while their planes take off or land.
- The main menu tells you when a new version is out, and can update the game for you.
- Coastal towns have ports, destroyers sail between them, and ships keep to sea routes off the
  coast. Carriers are back on big seas, joined by fast torpedo boats.
- Weather is now local: rain, snow, storms and blizzards drift through as cells you can fly into
  or around. The weather option is gone.
- Parachutes drift with the wind, can be struck by lightning, and have Allied and Axis canopies.
- Bombers: no autopilot, the chase view flies them from any seat, a marker on the ground shows
  where the bombs will fall, and they carry 10 bombs.
- The ground no longer shows repeating tiles from afar.
- Convoys and trains keep their side; a convoy that rolls into a place of the other side takes
  it. Convoys go round a wreck after being stuck behind it for a while.
- Zoomed out, the big map shows zones of influence for each side and the front line instead of
  every town and unit.
- New hidden landmark: a castaway pilot's camp on a little island, with campfire smoke by day and
  a light at night. Hidden landmarks are ten times rarer.
- Also: CONTINUE starts at your airfield nearest to where you were; tasks count only if you took
  part and are lost when you go down; dead engines windmill; canopies sit properly and fly off
  when you bail out; windsocks follow the live wind; blasts reach further; the kill camera shows
  only for rocket kills and parachute run-overs; towns appear without a hitch.

## beta-2026.11.18-38 (18 November 2026)

- Much smoother on the R36S: the game no longer keeps rebuilding the same bits of the world
  every frame, so take-off, flying over new ground and the cockpit view run noticeably faster,
  with far fewer hitches.
- When a frame runs late, the game no longer tries to catch up so hard that it slows itself down
  further (this could drop the R36S to a few frames per second in heavy moments).

## beta-2026.11.18-37 (18 November 2026)

- When a trestle comes down under a train, the fire and smoke now rise from the wrecked cars in
  the canyon, and the trestle's legs snap off instead of staying upright.

## beta-2026.11.18-36 (18 November 2026)

- Landing achievements now count only once you come to a complete stop (Touch and Go is the
  exception).
- In the logbook, an achievement you have not earned yet that has an Ace version now takes turns
  showing what the Normal and the Ace ask.
- New railway achievements: Train Buster (wreck a whole enemy train), with its Ace Chain Reaction
  (a fuel or ammo wagon that takes 3 more cars with it); Bridge Too Far (drop a trestle under a
  moving enemy train), with its Ace End of the Line (the engine itself on the trestle).
- Railway trestles stand on many more legs, and you can shoot or rocket the legs out: two of them
  bring the span down. A train on a falling span goes down with it, the cars near the edge are
  dragged over, and the wrecks land on their sides or roofs.
- Locomotives blow coal smoke while moving; destroyers and carriers trail funnel haze.
- The RECORD page of the logbook no longer has a line sticking out of its panel.

## beta-2026.11.17-35 (17 November 2026)

- Achievements now come in two tiers, Normal and Ace: an Ace version asks for more (for example
  flying under a bridge inverted), shows as a gold ACE tag in the logbook and is announced as an
  ACE ACHIEVEMENT. New ones: landing on a carrier, and a deck launch from a dead stop.
- Flying under a bridge or through a rock arch only counts if you survive 3 seconds afterwards
  (bailing out counts as surviving).
- Switching views or seats no longer announces COCKPIT VIEW, CHASE VIEW and so on.

## beta-2026.11.17-34 (17 November 2026)

- All messages now have fixed places: kills and notices (fuel leak, touchdown, view changes) in
  one list at the bottom left, newest at the bottom; achievements, landmarks, ranks and tasks on
  one plaque in the middle (landmarks in blue); stall and overheating warnings in the middle;
  orders, damage and ground crew in cards at the top right.
- Bridge columns are solid: flying into one crashes you and brings that span down.
- Railway trestles work the same way: shoot, rocket, bomb or crash into them to drop a span, and
  trains stop short of the gap.
- Small islands no longer carry desert mesas and rock towers; they are sand and dunes instead.
  Because of this a new world is generated the first time you start this version.
- Looking into the sun shows a soft glow instead of hard rings.
- On phones the big map stays up only while your finger holds the radar; on the MAP screen pinch
  and spread to zoom and drag with two fingers to pan.

## beta-2026.11.17-32 (17 November 2026)

- Found landmarks are spotted from up to 600 m in clear daylight; rain, storms, snow, fog, cloud
  and night shorten that range. Landmarks you have found no longer show on the radar.
- Panning the big MAP no longer stutters: towns, roads and railways of new ground are worked out
  ahead in the background.
- Much better frame rate on the R36S: the closed big map no longer redraws itself while you fly,
  roads ahead are prepared in the background, and the ground, sky and cockpit are cheaper to draw
  while looking the same.
- New VIDEO > VEGETATION option: turn it off to fly without trees and cacti for extra speed.
- The SIMPLE GROUND option is gone: the faster ground is now the only one, and it keeps the white
  waves along the shores.
- The sky's gradient and the halo round the sun no longer show stepped colour bands.
- The cockpit no longer has tinted canopy glass in front of you; bullet cracks and the gunsight
  glass stay.
- Fixed small dark gaps along the top of the Spitfire's dashboard.
- Wrecks stop smoking after 25 seconds at most.
- Messages are in one place: notices such as FUEL TANK HOLED or TOUCHDOWN now appear in the same
  feed as kills, bottom left, newest at the bottom. Kills are orange with their points, notices
  yellow. Found landmarks get a pale blue plaque, achievements a gold one.

## beta-2026.11.17-31 (17 November 2026)

- The minimap is now always the radar scope: the old paper minimap is gone, and OPTIONS > GAME >
  MINIMAP simply turns it ON or OFF. It sits snugly in the top left corner.
- Height tags on the radar light up only as the sweep passes over a plane, then fade.
- Airfields are no longer drawn on the radar (planes on them still show).
- STOP PARA DROP: the incoming enemy transports are now marked like a raid's bombers, with gold
  brackets and map diamonds, until they have dropped their men.
- The pointer to your nearest airfield or carrier only appears when you need it: fuel under 25%,
  badly damaged, an engine hit or leak, or out of rockets or bombs. It stays until you are within
  300 m of the runway or the carrier.
- Rain looks more natural, as soft streaks with depth instead of a flat sheet.
- Snow falls above about 900 m on mountain slopes as well as in the winter lands, with sleet in
  between.

## beta-2026.11.17-30 (17 November 2026)

- The RADAR minimap no longer draws an arrow for your own plane. Other planes carry their height
  difference as small lit tags in hundreds of metres (+3 is 300 m above you, -12 is 1200 m below).
- MINIMAP and KILL CAMERA have moved to OPTIONS > GAME.
- Settings pages are laid out more cleanly: the title stays at the top, the options sit in the
  middle of the screen and the hints are at the bottom.
- The big map no longer draws a dashed line out of your plane's arrow.
- The FPS counter (when turned on) now sits in the top right corner.
- Ground units get boxes too: enemy vehicles, guns, trains and ships in red, ours in green, under
  the same FOE MARKERS and FRIEND MARKERS switches. A train is boxed by its locomotive only, towns
  are not boxed, and the old far-off "CONVOY" marker is gone.
- Thunder can now be heard on handheld speakers, and far-off sounds arrive late by where you are
  when their sound reaches you, not where you were when it happened.
- Other deep sounds are audible on small speakers too: the enemy's heavy guns, touchdowns,
  avalanches, the runway rumble and the idling engine.
- Flying through a parachute now lands with a heavy thud.
- New RESET PROFILE on the CAREER screen: it clears your career, logbook and achievements
  together, after a NO/YES question (NO is picked first). Your world is kept.

## beta-2026.11.17-29 (17 November 2026)

- The RADAR minimap no longer shows a stray "1" on its middle ring.

## beta-2026.11.17-28 (17 November 2026)

- **Your world will be made anew.** Railways and roads have been laid out afresh, so a world
  saved by an older version is replaced by a fresh one the first time you start this release
  (your logbook, career and achievements are kept).
- Railways run on their own lines across country now, no longer beside the roads: they link the
  industrial works, towns and cities, with tunnels through hills, trestle viaducts over valleys
  and level crossings where they meet a road. Each town has its halt just outside; villages are
  only passed through.
- Most airfields now have a smaller road out to the nearest bigger road or town.
- The big map and the MAP screen show major roads and railways on the ground you have explored.
- Friendly planes near you get a green box, named and grouped the same way as the enemy's red
  ones.
- New GAME page in OPTIONS with FOE MARKERS and FRIEND MARKERS, to turn the red and the green
  boxes on or off (both on by default).
- New MINIMAP choice in OPTIONS > VIDEO: OFF, CLASSIC (the paper map, as before) or RADAR, a green
  scope with range rings and a sweep that lights up planes, ground and sea targets, parachutes
  and hidden landmarks within 2 km. What flies glows brightly; ground and sea contacts are small
  and dim, so you can tell them apart.

## beta-2026.11.17-27 (17 November 2026)

- The MAP pans and zooms smoothly: the paper no longer runs out at the edges while you move it, and
  zooming out no longer freezes the game.
- The MAP stays on the ground you have explored: you can pan only as far as some of it is still in
  view, and zoom out only until all of it fits.

## beta-2026.11.17-26 (17 November 2026)

- Headings on the big map now sit on a see-through border round the edge of the map, in whole
  degrees (0, 30 ... 330) with small ticks every 10, and marks for where your nose points, your
  task and home. The minimap ring shows whole degrees too.
- Panning and zooming the MAP no longer makes the headings jump about, and zoomed far out the map
  shows everything you have explored, not just a strip of it.
- Starting in the air no longer puts you inside a tall desert rock.
- An enemy column that has taken a town now always drives on after its stop, even if you fly away.

## beta-2026.11.17-25 (17 November 2026)

- **Your world will be made anew.** The land has changed a lot, so a world saved by an older
  version is replaced by a fresh one the first time you start this release (your logbook,
  career and achievements are kept). From now on this only happens when the land changes a lot.
- The front shifts: now and then one side pushes on a town or works of the other, with
  paratroopers (sometimes deep behind the line) or an assault column of tanks down the road.
  Only a few pushes go on at once. Near you they are played out for real, so you can stop them or
  help them; places taken stay taken in your world. A column that has taken a place waits a
  minute or two, then drives on.
- New MAP and CAREER entries in the menus. MAP opens the big map to look round at leisure: move
  it with the stick, d-pad or a drag and zoom with the right stick, L1/R1 or +/-. CAREER shows
  your WW2 rank, earned by merit, with a banner for each promotion (or demotion: every second
  crewman you kill in his parachute costs you a rank).
- Headings on the maps: the minimap wears a see-through ring of headings that turns with you,
  with your heading at the top, and the big map shows the same numbers round you, a dashed line
  where your nose points and the heading and distance to your task. Orders now say "HDG 026"
  instead of "NE". You are a white arrow on both maps.
- HUD labels: enemy planes are named by type when close enough to tell (BF 109, FW 190, JU 88,
  and so on; aces by name; formations as "JU 88 X3"). Enemy pilots are promoted for each of your
  side they shoot down and wear their rank by the label. Ships get a box round the whole hull and
  are named DESTROYER or CARRIER and her name. Aces join the box of fighters close by.
- RKT 0 shows in red, the achievement banner and orders card are see-through, and the hangar
  prompt no longer shows over the big map.
- Defence tasks mark the raid's bombers and the fighters sent after it in gold. Downed planes and
  crews in their chutes turn grey on the minimap.
- Aces with you on their six (or badly hurt, or just hit) more often run for it low down the
  valleys and canyons, and come round again after a pause.
- On the ground you are no longer safe: enemies that have seen you land come down in strafing
  runs. New STRAFED entry. Ground crew take longer (about 15 to 20 seconds).
- Rockets now go off close to the plane's actual shape, not a big sphere round it, so near misses
  past the wingtips miss.
- AI planes draw their wheels up after takeoff. A dead engine reads THR DEAD and goes quiet in a dive.
- B-25: the rocket button (R on a keyboard) drops a bomb from any seat and any view.
- New achievements: NOBODY LANDS (shoot every man a transport drops before he lands), TABLE TOP
  (land on a desert mesa) and BLIND LANDING (now only down in thick fog).
- Desert country like Monument Valley: buttes, mesas and spires on rock skirts with sheer cliffs,
  real arches through sandstone fins, broad mesas you can land on. A rocket or a crash topples a
  spire and it stays where it fell. A green belt always lies between desert and snow country, and
  chalk cliffs are white.
- The moon is bigger and looks like the moon, with its seas, craters and rays.
- Thunder comes late by the distance of the lightning: a sharp crack close by, a long low rumble
  far away.
- Hidden places stand where they make sense: radar stations, castles and observatories on high
  ground, rocket sites hidden in woods and valleys, mines in the hills, weather stations up on the
  snowfields. Each stands on its own concrete, asphalt, gravel or cinder floor, with no trees over
  it. Factories stand on a concrete yard and train depots on a cinder yard.
- Trains: fuel tank wagons and ammunition vans blow up and set their neighbours off, and the cars
  behind a wreck jackknife off the line. Trains vary in length, now and then a long one. Any
  explosion now hurts whatever is near it, you included if you fly through it low.
- New REDUCED SMOKE video option (off by default) for smoother big raids.
- Fixes: the chase view look stick and touch drag move the right way; far-off AI dogfights no
  longer circle for ever; no trees on village fields; a wreck on a fallen arch burns on the
  ground; found landmarks no longer blink on the map; dam floods no longer run uphill; the hangar
  camera no longer ends up inside the hangar; plane previews no longer change your view in flight.

## beta-2026.11.14-24 (14 November 2026)

- Big bombing raids run much smoother. When many bombs go off at once, each explosion uses
  fewer, larger pieces of fire and smoke, falling trees throw less litter, neighbouring craters
  share one thicker smoke column, and smoke hidden behind other smoke is no longer drawn. Flying
  through the smoke of a large raid is up to about twice as fast. A single bomb looks the same
  as before.
- Area tasks are offered less often: about one new area in three has a task, there is a break of
  a few minutes after a task ends, and none are offered while a paratroop drop is going in, so
  there is more room to simply fly and hunt.
- Tasks now follow places that change hands: you are no longer asked to defend a town or works
  that enemy paratroopers have already taken, and bombers on a task stay away from places their
  own side's paratroopers are dropping on.

## beta-2026.11.13-23 (13 November 2026)

- Factory chimneys now raise proper smoke plumes that lean with the wind: black coal smoke at
  some works, white steam at others, and a few stand idle. The smoke stops when a chimney is
  knocked down or most of the works is destroyed.

## beta-2026.11.13-22 (13 November 2026)

- Paratroop transports for both sides: a three-engined plane with a ramp under the tail that
  lowers for the jump. Six men jump one at a time; shoot the transport down first and they go
  down with it. If more than half of them land in the drop zone, the town or works there
  changes hands, and that stays in your world. New tasks to stop an enemy drop or to cover one
  of ours, a map icon for transports, an entry in the plane previews, a TRANSPORTS row in the
  logbook and a new achievement.
- B-25: a tap on the camera button in a crew seat now goes outside and back to the same seat;
  holding it moves to the next seat. The bomb aimer looks straight down, with a little free look
  around that.
- START - NEW WORLD now flies the plane you picked on the menu, not the one you flew last.
- After bailing out, looking around and steering the parachute work again, even if the gun
  sight zoom was on when you jumped.
- Fuel tankers no longer have passenger windows: a fuel tank, filler caps, a refuelling hose
  and a hazard sign instead.
- Enemy paratroopers now show in red target boxes; bailed-out aircrew and downed planes stay
  gray.

## beta-2026.11.13-21 (13 November 2026)

- New plane: the B-25 bomber, in the hangar and the plane previews (Allied). Slow and heavy,
  with six bombs. Hold the camera button to move between the crew seats: the pilot, the tail
  gunner (a glazed tail cone with twin guns and a reflector sight, B to bring your eye up to it)
  and the bomb aimer (a wide look down, B to zoom into the bombsight). The seats you leave are
  crewed for you: the plane holds its height and heading, the gunner fires and the bomb aimer
  bombs. Only bombing tasks are offered while you fly her.
- Fuel tankers go up violently: a huge rolling fireball, a blast wave that throws nearby planes
  about (and can bring them down), burning fuel raining down, and on the ground a fuel fire that
  burns for minutes under a black column. Tankers have their own icon on the maps.
- Explosions are lumpy, boiling fireballs instead of round balls.
- A plane crashing into the ground goes off like a bomb, heavier and faster ones harder: trees,
  buildings, vehicles and guns nearby are knocked down, and kills from it count as yours if you
  shot the plane down. Mind where you crash your own.
- Parachute kills leave a red splatter that sags and runs down, instead of a round red ball.

## beta-2026.11.13-20 (13 November 2026)

- Real bombs: bombers carry six each and drop them one by one in a stick, released well short
  of the target. They go off where they land, on the ground, a building, a ship or a plane, and
  being near one hurts (BOMBED). You hear a whistle when one comes down close. A bomber shot
  down with its load aboard goes up with it. The bombers you escort now bomb the enemy's
  nearest town.
- Bomber and tanker gunners fire back: the top turret swings onto the nearest enemy fighter
  within 600 m, you included, with tracers.
- Planes are damaged where they are hit. A holed wing pulls to its side, a hit tail makes the
  controls sluggish, a hit engine loses power and then dies, and an enemy pilot who is killed
  leaves his plane wandering on until it hits something. A hit on your cockpit cracks the
  canopy. Short notes under the sight tell you what you hit (ENGINE HIT, PILOT KILLED ...).
  Rounds also land where you aim on fast targets now, instead of a little behind them.
- Enemy carriers run flight operations: fighters wait on the deck, take off from the bow when
  the carrier is attacked or you come close, fly patrols, and come back to land on the wires.
  New task: DEFEND THE CARRIER.
- Taking off from a carrier needs the brake launch: hold the brakes at full power, then let go.
  A plain run from a standstill ends off the bow. On a deck you now turn with the ship.
- Landings roll out like real ones (about 300 m) instead of stopping on a dime, and dropping in
  at the edge of the stall is a crash (STALLED IN).
- The kill camera is now a short replay that plays a moment after the kill, marked REPLAY, and
  it shows parachute kills too.
- Canopy blood clears faster (much faster in rain), and it no longer hides the HUD text in the
  clean view.
- You hear planes tear past: a fast close pass has its own rush of wind and engine dropping in
  pitch, and fighter engines carry further.
- Menus: the left stick moves through them like the d-pad, and L1/R1 work as left/right.
- Two new achievements, OLD WARHORSE and SCORCHED EARTH, and the logbook counts villages razed
  and your longest-lived airframe. TREETOP DUEL no longer counts enemies shot down on the ground.
- On the maps your own plane is white, so it is never mistaken for the gold task mark.
- The PLANES view now sits in a volcano's crater: a fixed hangar with its doors open, a runway
  with planes taking off, ground crew, a jeep by the tower, woods and a farm.

## beta-2026.11.13-19 (13 November 2026)

- In the chase and clear views the throttle and fuel bars and the rocket marks in the lower
  left are gone. Speed, height, heading, throttle and fuel (as percentages) and the rocket count
  now sit together on one line of smaller text along the bottom, and low fuel blinks red.
- The fuel tanker is its own plane now, a three-engined transport with fixed wheels, cabin
  windows and a tall square fin, instead of a copy of the bomber.
- In the PLANES view the planes stand on a weathered tarmac apron and cast real shadows, so
  they no longer look like they float in the air.
- In the PLANES view, B goes back to the main menu and A gets you in and out of the cockpit.
- Button names in menu hints are drawn as amber key caps so they stand out from the text.
- On the big map the current task is marked with a hollow gold diamond around its target, so the
  target itself stays visible.

## beta-2026.11.13-18 (13 November 2026)

- Each side now flies its own fighters. The Allies have the Spitfire, the P-51D Mustang, the
  P-47 Thunderbolt and a new Hurricane, in greens and browns; the Axis have the new Bf 109 G,
  Fw 190 A and Fw 190 D-9 and the Zero, in whites and greys. Every type has its own handling,
  and the hangar now lists each plane's strengths and weaknesses next to its bars.
- New main menu: START (CONTINUE or NEW WORLD), OPTIONS, LOGBOOK, PLANES and EXIT. PLANES lets
  you look at every plane in the game in a small war scene, Allied first, then Axis, then the
  bomber; on the ones you can fly, press A to sit in the cockpit and look round.
- The pause menu is now RESUME, CHANGE PLANE (when you are stopped at one of your airfields),
  OPTIONS, LOGBOOK and EXIT TO MAIN MENU, which saves and takes you back to the start screen in
  the same world.
- A LOADING screen while the game starts or a new world is made, so the first picture you see is
  complete.
- Enemy fighters answer calls for help: a convoy, train, town, flak battery, ship or bomber you
  attack may radio for help, and the nearest enemy airfield scrambles fighters after you.
- When you go down, one big red word tells you how: CRASHED, DITCHED, SHOT DOWN, RAMMED, STRUCK
  DOWN, BURIED or KILLED.
- Task markers are thin gold brackets around the target's box instead of a diamond, and they keep
  up with fast targets. Every bomber you are escorting is marked, grouped in one green box.
- Carriers are bigger (about 264 m), with the island out on the edge so the deck is clear, and
  they sail further out on deep water. They show on the maps like airfields, and your nearest
  carrier counts as a field for the pointer on the HUD.
- The kill camera is closer, with finer grain, and opens up to a second before a kill it sees
  coming.
- Enemy guns sound like real WW2 fighters: each enemy plane has one of four gun sounds, and
  rounds passing close crack and rip past you. Enemy rockets that pass near roar by, loud and
  dropping in pitch.
- Enemy pilots in parachutes can be hit. It is a war crime here: it costs 100 points and takes
  away one of your achievements. They vanish in a red mist, and flying through one spatters
  your canopy with blood.
- No more driving through other planes on the ground: bump one slowly and you stop, hit it harder
  and both are damaged, too fast and both go up. Planes taxiing round the field give way to you.
- Hold the brakes at full power and the plane judders and builds up; let go and she surges
  forward for a much shorter take-off run.
- The minimap now shows 2 km to the edge. Planes and parachutes on it carry an up or down arrow
  when they are above or below you, the bigger the arrow the bigger the difference. The speed
  sticks on both maps are gone.
- Rivers and lakes in canyons and dam valleys no longer stop dead halfway along.
- The hangar shows your plane in the clean (no cockpit) view too; it used to be empty.

## beta-2026.11.12-14 (12 November 2026)

- All four planes can be flown again: the Spitfire, the P-51D Mustang, the P-47 Thunderbolt and
  the A6M Zero, each with its own handling and cockpit. On the start screen, left and right (or
  the arrows on a phone) show the next plane, with a line about it and five bars (speed, turn,
  toughness, range, guns). The game remembers the plane you last took.
- The four planes no longer share one body: the Mustang has a long nose with a pointed spinner,
  a deep radiator scoop under its belly and a square tail; the Thunderbolt a deep, fat body and a
  broad tail; the Zero a short nose, a long greenhouse canopy and a rounded tail. Each type has
  its own paint too, Allied planes in different greens and Axis planes in different greys.
- Changing planes in the middle of a game: land at one of your airfields and stop, and a line
  offers the hangar (press R3, or tap it on a phone). The pause menu there also gets a CHANGE
  PLANE item. The hangar view opens at that airfield, the same as the start screen, and the
  plane you pick is fuelled, armed and ready to taxi out.
- Cockpit touch-ups: the engine placards in the Spitfire and Thunderbolt are no longer cut off,
  a stray brass sliver below the Spitfire's gunsight is gone, the Mustang's artificial horizon
  is no longer cut by the glareshield, the Zero's canopy rails meet the windscreen, and the
  Mustang's and Thunderbolt's bubble canopies have a rear frame instead of glass ending in
  mid-air.
- Warships can be sunk. A hurt carrier or destroyer smokes, then burns, lists and settles as it
  goes down, and leaves a dark oil slick spreading over the water where it sank. Ramming one is
  a bad idea for you but worse for a destroyer. Ships are now their real size, so the carrier
  is a long way from bow to stern.
- You can see damage on the planes: bullet holes and scorch marks spread as a plane gets hurt, a
  shot-away aileron hangs off the wing and a hit engine blackens the nose.
- Runways differ in length: short forward strips, ordinary airfields and long main bases.
- Airfields are alive: both sides park a line of fighters beside the runway. Patrols taxi out,
  wait while the runway is busy, line up and take off, and planes coming home land and taxi back
  to their places, also at the field where you are standing.
- Flak is back over enemy towns, and light guns at towns, works and airfields punish low passes.
- A kill camera: for a few seconds after a kill, a small gun-camera film in the corner shows what
  you just destroyed. It can be switched off under OPTIONS > VIDEO > KILL CAMERA.
- Crash sites are easier to find from the air: wrecks leave a furrow, a crater and felled trees
  behind them, and lost tank columns leave real tracks across the sand. The abandoned tanks are
  half buried, with their crews' deserted camp nearby.
- Enemy ground targets now get the same red boxes as enemy planes, matching the maps.
- The landing gates no longer show speed numbers.
- Town names are shown on the big map only, no longer on the minimap.
- The steam engine on the railway is its proper length, no longer barely longer than a wagon.

## beta-2026.11.11-12 (11 November 2026)

- Every town and village has its own made-up name, in the style of its country (farmland,
  desert or the snowy north). Names are printed on the big map, local tasks use
  them, and a building you knock down shows where it stood in the kill feed.
- Towns now differ in size much more. Cities have a dense centre of streets with blocks of flats
  three to five storeys high and a factory quarter with a smoking chimney on the edge; some towns
  have a back street or a small works; villages range from a dozen houses down to a hamlet.
- Villages and smaller towns in green country are surrounded by a patchwork of farm fields:
  wheat, barley, maize, potatoes and beet, cabbages, rape in flower, fresh ploughing and hay,
  most with rows you can see when flying low.
- Bailing out of a plane that is going down, badly hit or out of fuel starts the moment you
  press the button, with no hold to confirm it. Bailing out of a healthy plane still needs the
  one-second hold.
- Holding both rudder buttons (L2 and R2) together works the air brake, and on the ground the
  wheel brakes, the same as D-pad left or right.
- Rockets fly more like the real ones: the motor burns for about a second and a half with a
  bright flame and a thick white trail, then the rocket coasts on, trailing thinner grey smoke,
  and starts to drop gently past about 1 km. It no longer blows up in mid-air at a set distance:
  it goes off when it hits a plane (or passes close to one), the ground or anything on it. A
  miss that gets far away just disappears.
- Every fighter now carries its rockets under its wings, five a side, so you can see how many are
  left (enemies too). They fire one at a time, alternating left and right wing.
- Hidden landmarks to discover: rare, out-of-the-way places scattered through every world, 17
  kinds of them, each with its own made-up name. A crashed fighter or a lost bomber bellied into
  a field, a freighter, an old sailing ship, a submarine or a flying boat run aground on a beach,
  an abandoned lighthouse, a hidden radar station, a secret rocket launch site, a ruined castle
  on a hill, a desert fort, a lost tank column half buried in the sand, a fallen airship, a
  mountain-top observatory, a weather station in the snow, an abandoned mine and an ancient stone
  circle. Each one sits where it fits (ships on the coast, forts in the desert, observatories on
  high peaks). They show as a question mark on the big map and the minimap; to find one, get within
  500 m of it and look straight at it (free look counts), and a banner names it, then the mark turns into a gold star (named on the big map). Found landmarks
  are remembered with your world, and the logbook counts them (LANDMARKS FOUND). They are solid:
  don't fly into them.
- The map icons are redrawn: smooth, rounded pictures with finer detail (tank tracks and
  turret, truck cab, carrier deck markings, house windows, factory skylights, parachute lines)
  and a thin dark outline that stays the same width at any size, so they look sharp on the
  R36S and on a phone instead of blocky. Same icons and colours as before, just cleaner. The
  round minimap has a smooth edge too.
- Lock tone: when the nose is lined up on the target's lead mark, a steady high tone now plays for
  as long as it stays there and stops the moment it slips off, like a missile tone in the movies.
  It replaces the short chirp, follows the sound volume setting and goes quiet in the menu.
- Achievements: 54 named feats to go after, from flying under a bridge, through a desert rock
  arch or down a canyon in the dark, to a loop, a victory roll, a dead-stick landing, sinking a
  ship by flying into it, parachuting onto a carrier or setting off an avalanche. A gold banner
  comes up when you earn one, and they are kept in your logbook between sessions.
- The logbook has two pages now: RECORD (your career, as before) and ACHIEVEMENTS, which lists
  every achievement, the earned ones in gold and the others with how to get them, for ideas of
  what to try. Left/right (or A) switches pages, up/down scrolls; on a phone, tap the page names
  and the top or bottom of the list.
- Parachutes show on the big map and the minimap: a small parachute picture, red for enemy
  crews and green for ours. When you bail out yourself, your yellow plane becomes a yellow
  parachute until you land.
- Target tracking is steadier: the HUD keeps one current target (bright bracket, lead mark and
  padlock all on the same plane) instead of jumping between enemies, the padlock stays on the
  plane it picked, and the edge arrow to off-screen enemies wobbles less. The ENEMY BEHIND
  warning is gone.
- From the cockpit you can turn your head at most 145 degrees each way, like a real pilot (the
  mirror covers dead astern). The padlock view waits at that limit instead of looking through
  the headrest.
- Achievement and landmark banners now share one plaque, the same lettering, size, place and
  timing. If several come at once they show one after another, each with a chime, and they wait
  while the big map or the menu is open.
- Cockpit: the armour plate behind the seat now fills the full width, so there is no longer a
  slot of sky beside it when you look back.

## beta-2026.11.11-11 (11 November 2026)

- Weather works like the time of day in Options - World: WEATHER sets the weather now (clear,
  fair, cloudy, rain, storm, fog), and a separate AUTO WEATHER switch decides whether it stays
  that way (OFF) or changes on its own later (ON). CYCLE TIME is renamed AUTO TIME to match.
- AI planes no longer fly into mountainsides. Bombers and tankers used to fly dead straight and
  climb only gently, so a steep slope ahead got them; fighters looked too short a way ahead and
  only ever pulled up. Now they all look far enough ahead, turn away from anything too steep to
  climb over (dam walls too), and fighters roll upright before pulling out of a dive.
- Trees and cacti are no longer ghosts to your guns: a couple of rounds (one for a cactus) and
  they burst into leaves or green chunks that rain down. A rocket clears the trees round it, and
  flying through them breaks them up too. Saguaros still don't stop the plane, but they burst.
- Desert rock formations come down under fire or when something crashes into them. Tall spires
  topple over and smash along the ground; buttes crumble into their own dust and leave a stump;
  an arch's middle breaks out and drops, leaving two broken horns. Shoot a leg away and the
  middle comes down with it.
- Cannon fire into the ground throws up dust that hangs for a few seconds, so a strafing run
  leaves a trail of dust behind it. Sand throws up the most and keeps it longest.
- The dust a plane lifts flying low and fast over sand or snow is bigger and reaches higher the
  faster you go.
- Water splashes are bigger and much taller (a cannon round about twice as tall as before).

## beta-2026.11.11-10 (11 November 2026)

- The rear-view mirror works: it shows the horizon behind you and any plane sitting on your tail.
- One cockpit for every plane, the fast one. The detailed cockpit cost too much frame rate on
  the R36S, so it and the SIMPLE COCKPIT option are gone.
- Wing roundels are back, and the panel lines, rivets and grime are back on the painted skin.
- Your own hits make the tin "ping"; being hit (by guns or flak) now has its own heavy thump
  and crunch, so you can tell the two apart.
- Enemy fighters that get on your six now close in to gun range instead of firing from too far.
- The big map legend no longer lists WATER.

## beta-2026.11.11-8 (11 November 2026)

- Sandy beaches and rocky shores along the seas and big lakes, with white surf rolling in.
- Volcanic islands far out at sea: cinder cones, crater lakes, black basalt cliffs and dark lava
  beaches.
- Desert dune seas: long wind-shaped dunes with sharp crests and shaded lee sides.

## beta-2026.11.10-7 (10 November 2026)

- The world is kept between sessions: same map and the ground you have already explored.
  NEW WORLD starts a fresh one.
- Rounds hit the actual shape of a plane (fuselage, wings, tail, engines), not a big bubble
  around it.
- Parachute: the left stick steers it the way you point.
- B button: tap to zoom the gunsight (in every view), hold to zoom in on the instrument panel.
- The lead indicator is thin like the rest of the HUD and gives a soft high chirp when your
  nose is on it.
- Rounds and rockets fly at speeds that match the planes; one round in three is a tracer.
- On the runway the brakes hold the plane while the engine winds up. Rolling fast over rough
  ground off the runway damages the plane, for the enemy too.
- Buttons pressed while a menu is open no longer fire when it closes.
- Better frame rate with distant planes, vehicles and towns on screen.

## beta-2026.11.10-6 (10 November 2026)

- The bail-out prompt names the right button for your device and shows how long to hold it.
- Logbook in two columns with bigger text.

## beta-2026.11.10-5 (10 November 2026)

- New reflector gunsight in the cockpit; an amber sight in the outside views.
- The gun heat bar shows only while the guns are warm.
- The Spitfire's radiators are a matching pair; tail-wheel planes sit tail down on the ground.
- The big map opens straight away the first time (it was slow on phones).

## beta-2026.11.10-3 (10 November 2026), first public beta

The first public build. What was in it:

**The world**
- An endless world, new every time: green highlands, rivers and lakes, snowy mountains,
  deserts with canyons, mesas, rock arches and oases, open sea with islands and white cliffs.
- Changing weather: clouds, rain, thunderstorms with lightning, morning mist. A full day from
  dawn to moonlit night, with the sun rising in the east.
- Towns and cities, roads, railways with steam trains, convoys, bridges, dams, factories and
  train depots, airfields (some on islands) and aircraft carriers at sea.
- No front line: each side holds pockets of land, and patrols take off from their airfields.

**Flying**
- You fly a Spitfire. Both sides also fly the Mustang, Thunderbolt and Zero, plus bombers and
  tankers, at speeds in proportion to the real planes.
- Arcade controls with automatic banking, cockpit, clear and chase views, free look and padlock.
- Fuel, engine stalls high up, landing and takeoff, a landing aid with approach gates, and
  carrier landings on the arrestor wires.
- Land at any of your airfields to refuel, repair and rearm.
- Bail out, fall, open the chute and steer it down; land safely to get a new plane.
- On Android the phone's tilt can fly the plane (SWAP STICKS), with touch controls and a
  CENTER button.

**Fighting**
- Cannon that overheat, and 10 rockets that drift in the wind and are reloaded only at an
  airfield.
- Enemy fighters that get on your six, a lone veteran Ace, bombers, flak and AA trucks.
  Badly hit enemies try to limp home to land, or bail out.
- Everything can be destroyed: towns burn, bridges drop, dams break and flood the valley,
  rockets into snow slopes set off avalanches.
- Optional local missions in each area (stop a convoy, drop a bridge, break a dam, knock out
  flak, stop a bomber raid, down the Ace, and more). Ignore them if you like: it is a sandbox.
- Damage shows as smoke, a cracked windscreen and malfunctions you can still fly with.

**And**
- A big paper map with fog of war, a round minimap, and a career logbook.
- Menus: START (CONTINUE, NEW WORLD), OPTIONS (VIDEO, SOUND, CONTROLS, WORLD), LOGBOOK, EXIT.
- Positional sound with Doppler fly-bys, engine, wind and warning tones.
