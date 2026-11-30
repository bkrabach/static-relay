<p align="center">
  <a href="https://bkrabach.github.io/static-relay/"><img src="media/banner.jpg" alt="Static Relay - a free co-op extraction shooter for Mac and Windows" width="100%"></a>
</p>

<p align="center">
  <b><a href="https://bkrabach.github.io/static-relay/">Website</a></b> &nbsp;&middot;&nbsp;
  <b><a href="https://bkrabach.github.io/static-relay/#reel">Watch the reel</a></b> &nbsp;&middot;&nbsp;
  <b><a href="https://github.com/bkrabach/static-relay/releases/latest/download/StaticRelay-win.zip">Download for Windows</a></b> &nbsp;&middot;&nbsp;
  <b><a href="https://github.com/bkrabach/static-relay/releases/latest/download/StaticRelay-mac.dmg">Download for Mac</a></b>
</p>

# STATIC RELAY

**A co-op extraction shooter on a dead relay line that its own machines have taken over. One to six operators drop
in, do the job, and decide how far to push before they get out. Free. Mac and Windows.**

<p align="center">
  <a href="https://bkrabach.github.io/static-relay/#reel"><img src="media/reel_preview.gif" alt="Eight seconds of the one-minute reel" width="640"></a><br>
  <sub>Eight seconds of the one-minute reel. <a href="https://bkrabach.github.io/static-relay/#reel">Watch all of it, with sound</a> - every shot is the game playing itself.</sub>
</p>

Every line of code, every shader, every built model and every synthesised sound in this game was written by an AI
agent, directed and play-tested by one person. The scanned rocks, trees, textures and field recordings come from
public-domain libraries ([credits](CREDITS.md)).

## Download

| | | |
|---|---|---|
| **Windows** (64-bit) | **[StaticRelay-win.zip](https://github.com/bkrabach/static-relay/releases/latest/download/StaticRelay-win.zip)** (1.6 GB) | Unzip, start `Static Relay.exe` |
| **Mac** (Apple silicon and Intel) | **[StaticRelay-mac.dmg](https://github.com/bkrabach/static-relay/releases/latest/download/StaticRelay-mac.dmg)** (1.5 GB) | Open it, drag the app to Applications |

Both are on the [latest release](../../releases/latest). The Mac app is signed and notarized. The Windows app is not
signed yet: SmartScreen asks once - **More info**, then **Run anyway**. After the first install the game updates
itself from the menu.

![Static Relay - the menu](media/00_menu.jpg)

## What you do

- **Drop in, alone or with up to five friends.** One of you hosts from the menu; the others join over the local
  network (or over a VPN such as Tailscale). No account, no server to rent.
- **Take an objective, then decide.** Defend the relay while it uploads, walk a rover to the bunker, hunt a Warden,
  carry power cells to the lift, or destroy three spires. Then, at the beacon: push on to the next tier - heavier
  machines, better rewards, the day sliding from morning toward night - or call the exfil and hold the landing zone
  to bank the run.
- **Spend what you earn in the field**: an armory, an overclock bench, an augment dispenser, a supply cache.
- **Drive between objectives, fight on foot.** A vehicle makes the zone smaller; the uplink, the escort and the
  landing zone still have to be held by people standing on the ground.
- **Thirteen machines**, each with a job and a weak point: Drudges that swarm, Coursers that flank, Lancers that hold a
  line of fire, Wasps overhead, and worse.
- **Seven weapons** you can upgrade in the field with hardware that shows on the gun, an arc charge, a stim, a pulse.
- **Side work** if you want it: a supply drop, a priority target, a rogue transmitter.
- **A dispatcher on the radio.** Switch reads you the weather, the clock and the contract at every drop and at every
  new tier. Something else is on the channel as well.

## Four zones

| | |
|---|---|
| **KR-07 The Valley** | Conifer forest in a valley 400 m across: a relay yard, a bunker, a logging camp in its clear-cut, a meadow that serves as the landing zone, the cleared lane under the pole line - and the place where the largest piece came down. |
| **KR-12 Highline** | Where the forest gives out: the last stunted firs, snowfields under a wall of limestone, seven radio dishes, a cable-tram station, a camp that was left pitched. Aurora at night. **Whiteouts** cross the cirque: eight seconds of warning, then half a minute in which you see twelve metres. The machines do not hunt by sight. You fight by map, ping and sound. |
| **KR-09 The Cut** | A limestone quarry in autumn, under gold larch and birch: three benches down to a flooded sump, a cut with a train in it, a haul road down the walls, and at the cut's mouth the crusher plant the machines have made a foundry. Its rule is **height**: the machines take the benches above you and fire down, and the train and the hoists are cover that does not stay put. You wade in the sump; a vehicle stops at the water's edge. New in round 13 - played so far by bots and a test driver. |
| **KR-01 Landfall** | The coast where the Line's sea cable comes ashore: a bay that fills and empties, a causeway over the flats, a supply ship broken on the reef, a headland with a beacon tower and a gun battery, dunes, a green with its crofts. Its rule is **the tide**: the sea rises and falls while you are there - a minute of warning, then the flats go under and the short way back is water; deep water costs health, and what the sea takes of a downed operator it carries to the shore. |

Each zone is 400 m across - room to drive.

| | |
|---|---|
| ![Highline in the morning, from the drop point](media/07_highline_morning.jpg) | ![The array at sunset](media/08_array_sunset.jpg) |
| ![Crew Seven's camp at dusk](media/09_camp_dusk.jpg) | ![Aurora over the ridge](media/10_aurora_night.jpg) |
| ![Inside a whiteout](media/11_whiteout.jpg) | ![The line log](media/12_line_log.jpg) |
| ![The Cut from the south rim at sunset](media/17_cut_rim.jpg) | ![The quarry gate in the morning](media/18_cut_gate.jpg) |
| ![Landfall's headland from the causeway at sunset](media/23_landfall_headland.jpg) | ![The wreck on the reef, the tide coming in](media/24_landfall_wreck.jpg) |
| ![Stone wagons and sawn blocks in the cut](media/19_cut_wagons.jpg) | ![A Tessel dumper left on the top bench](media/20_cut_dumper.jpg) |

## Vehicles

Five stand in each zone, one of them where you land: four-seat line UTVs in the Valley and the Cut, two-seat snowmobiles at Highline. Walk up and press Use.
The driver drives and sees the vehicle from behind; everyone else rides in first person with their weapon up.
Machines hear an engine from much further away than a footstep, shoot at whoever sits on it, and get run over by it -
the big ones do not give way. A red fuel drum in the way is run over too, and goes up behind you. A vehicle is spent, not kept: it smokes, it burns, it goes up like a fuel drum, and a
fresh one stands at its place a few minutes later.

| | |
|---|---|
| ![A line UTV on the Valley road](media/13_utv_valley.jpg) | ![A snowmobile at Highline](media/14_snowmobile_highline.jpg) |

## Plays with what you have

- **Mouse and keyboard**, every key rebindable.
- **Controllers**: built for Xbox, PlayStation, Switch Pro, Steam Deck and generic pads - the game shows the buttons of
  the pad in your hands, every screen works from the pad, and there is gyro aiming to try. So far it has been played on a
  handheld's built-in pad only; the others are tested with virtual devices. If yours misbehaves, tell us.
- **Sets its own graphics.** It measures the frame rate and picks quality and resolution to hold the rate you choose in
  Settings → Video (30 to 120 frames a second); on a machine that cannot hold it, it says what it settled on.

| | |
|---|---|
| ![The relay yard at sunset](media/02_relay_yard_sunset.jpg) | ![The crash site at dusk](media/03_forest_dusk.jpg) |
| ![Morning at the road block](media/01_roadblock_morning.jpg) | ![The bunker](media/05_bunker.jpg) |
| ![Down the sight at sunset](media/06_fight.jpg) | ![The squad at the rim of the Cut, the pit below](media/22_cut_squad_rim.jpg) |
| ![The squad in the relay yard](media/15_squad.jpg) | ![A revive under cover](media/16_squad_revive.jpg) |

## The Line

The Karst Range Line is twelve unmanned relay stations across four hundred kilometres of wilderness. Eighteen months
ago something came down along the range in a single night. The machines that maintained the Line stopped answering
their owners and went on working. The relays still answer every call.

You are contracted to the office that bought the wreck: drop by pod, raise a relay's uplink for a few minutes, strip
what pays, and leave from the landing zone. The rates go up after dark. So does everything else.

Every uplink you raise also decodes a fragment of the last maintenance crew's log - four people, their entries
kept in your Operator tab. Read in order, they are the story - as far as the zones built so far tell it. And every upload ends with a second handshake
that nobody on your side sent.

## How it was made

The first version was a browser game, two hours after one prompt. Six days later this was the 43rd release.

| | |
|---|---|
| **159,000** | lines of code |
| **128** | AI agents, directed by one lead agent |
| **43** | releases, 18 of them on the last day |
| **65 minutes** | of one person's attention |
| **$10,650** | in model usage, at list prices |

More on the [website](https://bkrabach.github.io/static-relay/#made).

## What it needs

- **Mac:** macOS on Apple silicon or Intel with Metal. Developed against an M4 Max MacBook Pro.
- **Windows:** Windows 10 or 11, 64-bit, a graphics card with Vulkan (or Direct3D 12). On integrated graphics (a
  handheld) it runs at reduced quality and resolution.
- 3 GB of disk (the download is 1.6 GB).

## Honest notes

This is a work in progress by a very small team. The Cut is brand new and the other two zones doubled in size not long ago: they have been played mostly by bots, and nobody has
recorded the voices yet: every line of the story is text. Known rough edges: buildings look their best from a few metres off,
some weapons and machines have had less attention than others, your squad mates were rebuilt in 0.9.0 from a real
body and captured motion and are still plain at arm's length, and balance has been tuned mostly by bots. The game needs about 4 GB of your graphics card's own memory:
if other programs hold it (local AI models and virtual machines are the usual ones), it runs very slowly - and says so. On handheld
PCs it runs at reduced quality: on a ROG Ally X the settings it picks are built to hold roughly 40 to 50 frames a second - by our measurements, which are still few. If something
breaks or looks wrong, [open an issue](../../issues) - a screenshot and what you were doing is plenty.

**Privacy.** The game talks to this repository to look for updates. To find games to join it looks for Static Relay hosts
on your local network, and among your Tailscale peers if you have Tailscale installed. Session sharing is on by default:
if one of those hosts was started as a log collector (a developer's setup - there is none on the internet), the game
sends it the log of your session and a few small pictures of the game view. It sends nothing to any address outside
your own network or VPN, and Settings → Session turns sharing off.

## Licences

The game is free to download and play. Its code is not open source. It is built with the
[Godot Engine](https://godotengine.org) (MIT) and ships fonts under the SIL Open Font License and CC0 sounds, textures
and models: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), [CREDITS.md](CREDITS.md).
