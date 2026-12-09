# Smoove Off Radio for GTA VI

25 songs, about 60.3 minutes. The most popular songs on [Smoove Off Radio](https://smooveoffradio.com), a home for the "smoove off" and "it's over" meme songs people are making on X and TikTok. Every song here was made by someone else, and every creator is credited below and in each file's tags.

Find more songs, star your favorites and make playlists at **https://smooveoffradio.com**.

This pack is only music files. It is not made by or affiliated with Rockstar Games or Take-Two. It works with community custom-radio tools, listed below, that you set up yourself.

## What's in the pack

- `Smoove Off Radio/` has the MP3 files, `playlist.m3u`, and `cover.jpg` / `cover.png` (the station picture).
- `tracklist.md` and `credits.txt` list every song with its creator and link.
- `radio.ini.snippet` is one line for the PC mod that names the station.

Each MP3 is 48 kHz stereo, leveled to about -14 LUFS so the songs play at the same volume. Title, @creator, station name and the source link are in each file's tags. File names also carry the creator (`NN - creator - title`), so you can always see who made a song.

## Install

Pick the one that matches how you play. Folder names are the same everywhere: copy the whole `Smoove Off Radio` folder, not just the files.

### PS5 with VI-Patch (payload version)

Needs a jailbroken PS5, so you take on that risk yourself. Tool: https://github.com/ZiZc3/VI-Patch

1. Send `vi-patch.elf` with your payload loader once, before you start the game, so it creates `/data/vi-patch/vipatch.txt`.
2. In `vipatch.txt` set `Custom radio=1` and `Unlock hidden settings=1` (the second one shows song names and the cover picture on the radio wheel).
3. Copy the `Smoove Off Radio` folder to `/data/vi-patch/radio/` (or to a folder named `radio` on a USB drive).
4. As the VI-Patch readme says, send `vi-patch.elf` before you start the game. Then start the game, get in a car, open the radio wheel and pick Custom (the VI icon). Press L3 on the wheel to switch between folders; R2 / L2 skip songs.

VI-Patch is built for game versions 01.002.001 and 01.002.002. Check its releases page if you're on a newer game update.

### PS5 with GTA6-FM

Tool: https://github.com/mastersword64/GTA6-FM (needs its custom MVFG build, see its readme).

1. Copy the `Smoove Off Radio` folder to `/data/gta6-fm/` over FTP (or to a `radio` folder on a USB drive).
2. Send the payloads as its readme says, start GTA VI, get in a car and pick Custom.
3. If you also run VI-Patch, set `Custom radio=0` in its `vipatch.txt` so you don't get two Custom stations (from the GTA6-FM v2.1 release notes).

### PC with GTA6 Custom Radio (VISE)

Needs GTA VI build 1.0.2.1 on a community PC runner that VISE supports, plus VISE. Tool: https://github.com/kunaiss/GTA-6-Custom-Radio-Station

1. Install VISE and GTA6 Custom Radio as its readme says (its zip already contains the `plugins\gta6-custom-radio` folders).
2. Copy the `Smoove Off Radio` folder to `<runner folder>\plugins\gta6-custom-radio\music\` (sub-folders are fine).
3. Optional: open `<runner folder>\plugins\gta6-custom-radio\radio.ini` and set `station_name=Smoove Off Radio`.
4. Restart the game, get in a car and pick the station on the radio wheel.

## Credits

Every song belongs to its creator. Please follow them and watch the originals.

| Rank | Title | Creator | Source | Views | Likes | Length | Loudness |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | Smoov Ride | [@thedukeoftea](https://x.com/thedukeoftea) | [Post](https://x.com/thedukeoftea/status/2129287712717119983) | 5,036,363 | 2,120 | 3:35 | -14.1 LUFS |
| 02 | smoov off | [@Oziwack](https://x.com/Oziwack) | [Post](https://x.com/Oziwack/status/2124278104810017083) | 1,100,236 | 10,823 | 1:40 | -14.2 LUFS |
| 03 | smooveoff_nightdrive.wav | [@majestyurl](https://x.com/majestyurl) | [Post](https://x.com/majestyurl/status/2124417144335331722) | 999,275 | 12,827 | 0:49 | -14.2 LUFS |
| 04 | Blow your shit smoove the fuck off twin (agartha is calling) | [@jiggacapital](https://x.com/jiggacapital) | [Post](https://x.com/jiggacapital/status/2125163748839305398) | 968,994 | 11,941 | 1:45 | -14.2 LUFS |
| 05 | Theo Von - Nigga, It's Over (Official Music Video) | [@izee_95](https://x.com/izee_95) | [Post](https://x.com/izee_95/status/2124608337769849295) | 905,169 | 2,400 | 1:06 | -14.2 LUFS |
| 06 | Untitled | [@Ni66aLiquid](https://x.com/Ni66aLiquid) | [Post](https://x.com/Ni66aLiquid/status/2126911611558633926) | 706,346 | 5,261 | 2:55 | -14.2 LUFS |
| 07 | it's over. it's in 7/8. | [@cube__lol](https://x.com/cube__lol) | [Post](https://x.com/cube__lol/status/2130369014618550320) | 669,104 | 4,549 | 3:22 | -14.1 LUFS |
| 08 | Jon Jones - Booty Coal (blow your shit smoove off) | [@AirBuddDwyer](https://x.com/AirBuddDwyer) | [Post](https://x.com/AirBuddDwyer/status/2128623796265607439) | 565,847 | 6,867 | 1:17 | -14.2 LUFS |
| 09 | Untitled | [@SMOOVEOFFSOL](https://x.com/SMOOVEOFFSOL) | [Post](https://x.com/SMOOVEOFFSOL/status/2121403808467042389) | 491,726 | 3,073 | 0:22 | -14.1 LUFS |
| 10 | It's Over - Theo Von ft. AOC, Alex Jones & Jensen Huang | [@perpmaxxin](https://x.com/perpmaxxin) | [Post](https://x.com/perpmaxxin/status/2129474366698136004) | 456,005 | 4,250 | 2:23 | -14.3 LUFS |
| 11 | Untitled | [@Og_Blyat](https://x.com/Og_Blyat) | [Post](https://x.com/Og_Blyat/status/2123842345644749001) | 434,696 | 11,627 | 1:48 | -14.2 LUFS |
| 12 | why can't you see that it's over for me? | [@Oziwack](https://x.com/Oziwack) | [Post](https://x.com/Oziwack/status/2129022393880379480) | 427,891 | 4,317 | 1:31 | -14.2 LUFS |
| 13 | the cruel irony of theo von's greatest contribution to comedy being the one joke he can't tell THE SONG use slopcannon | [@collema](https://x.com/collema) | [Post](https://x.com/collema/status/2128778029484630047) | 380,023 | 3,850 | 3:43 | -14.1 LUFS |
| 14 | new mix smoove off the stove from DJ Rat King he's been cooking nonstop and he's performing club coal mine to deliver this epic track | [@dragmetomatrix](https://x.com/dragmetomatrix) | [Post](https://x.com/dragmetomatrix/status/2127094543980073324) | 343,153 | 2,068 | 3:16 | -14.2 LUFS |
| 15 | Coal-Ye - N-I-G-G-A It's Over Anthem | [@HippyXbt](https://x.com/HippyXbt) | [Post](https://x.com/HippyXbt/status/2130033603753259211) | 331,540 | 1,763 | 2:58 | -14.0 LUFS |
| 16 | This Christmas I gave you my heart you blew that shit smoove 💔 | [@calixmiseriae](https://x.com/calixmiseriae) | [Post](https://x.com/calixmiseriae/status/2126133156822610314) | 328,411 | 7,014 | 2:52 | -14.2 LUFS |
| 17 | Smoove Still Attached Unacceptable (It's Over) | [@boneGPT](https://x.com/boneGPT) | [Post](https://x.com/boneGPT/status/2122732286277722221) | 303,891 | 3,531 | 2:45 | -14.1 LUFS |
| 18 | Untitled | [@knewter](https://x.com/knewter) | [Post](https://x.com/knewter/status/2128794789868925167) | 280,123 | 2,263 | 2:55 | -14.2 LUFS |
| 19 | Its never been this over (bluegrass anthem) | [@cube__lol](https://x.com/cube__lol) | [Post](https://x.com/cube__lol/status/2123843304576241682) | 274,382 | 3,598 | 2:17 | -14.2 LUFS |
| 20 | No Coal Found (2001) | [@cube__lol](https://x.com/cube__lol) | [Post](https://x.com/cube__lol/status/2129297060969029633) | 262,647 | 3,916 | 4:24 | -14.2 LUFS |
| 21 | Untitled | [@HippyXbt](https://x.com/HippyXbt) | [Post](https://x.com/HippyXbt/status/2128686706396463331) | 207,348 | 3,501 | 3:53 | -14.2 LUFS |
| 22 | alright who the hell made this version | [@wizzyknows](https://x.com/wizzyknows) | [Post](https://x.com/wizzyknows/status/2125028588709888410) | 206,795 | 3,022 | 0:49 | -14.2 LUFS |
| 23 | Its Over! (A Christmas special) | [@cube__lol](https://x.com/cube__lol) | [Post](https://x.com/cube__lol/status/2122158193761718430) | 152,646 | 3,317 | 2:00 | -14.2 LUFS |
| 24 | Untitled | [@calixmiseriae](https://x.com/calixmiseriae) | [Post](https://x.com/calixmiseriae/status/2122684337598484702) | 151,814 | 2,425 | 4:03 | -14.2 LUFS |
| 25 | its over | [@cube__lol](https://x.com/cube__lol) | [Post](https://x.com/cube__lol/status/2121704465145430368) | 133,292 | 315 | 1:51 | -14.2 LUFS |

Station list built 2026-12-09 from smooveoffradio.com (ranked by views, then likes).

If you made a song here and want it removed or credited differently, use the form at https://smooveoffradio.com/submit.
