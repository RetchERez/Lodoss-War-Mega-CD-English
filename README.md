# Record of Lodoss War: English translation (Mega-CD)

![Preview](screenshots/lodoss_war_english_2.gif)

A full English translation of *Record of Lodoss War: Eiyuu Sensou* (Sega Mega-CD, Japan, G-6024, 1994), with subtitles for the voiced movies.

By Retch*

**[Download v1.1](https://github.com/RetchERez/Lodoss-War-Mega-CD-English/releases/tag/v1.1)**

## New in v1.1
- Items no longer disappear from the item list when an item with a long name comes before them, for example Leather Armor +1
- Saves from v1.0 keep working

## What is in English
- All story, town, shop, battle and menu text, in mixed case with a new proportional font
- Title screen and main menu
- Subtitles for 14 voiced movies
- Town and world maps
- Status, equipment, spell and save screens
- Opening and ending credits

![Title](screenshots/1_title.png) ![Talk](screenshots/3_talk.png)
![Movie](screenshots/7_subtitled_movie.png) ![Movie](screenshots/8_subtitled_movie.png)

## Bug fixed
- The Japanese game can crash, very rarely, when the map comes back after an attack scene; this version fixes it

![Town map](screenshots/2_town_map.png) ![Shop](screenshots/6_shop.png)
![Battle](screenshots/4_battle_menu.png) ![Attack](screenshots/5_battle_attack.png)

## More pictures

![Second preview](screenshots/lodoss_war_english.gif)

| <img src="screenshots/9_novis_map.png" width="256" alt="Novis"> | <img src="screenshots/10_market.png" width="256" alt="Market"> | <img src="screenshots/11_riara.png" width="256" alt="Talk"> |
|---|---|---|
| <img src="screenshots/12_battle_commands.png" width="256" alt="Battle commands"> | <img src="screenshots/13_graveyard.png" width="256" alt="Graveyard"> | <img src="screenshots/14_attack_target.png" width="256" alt="Attack target"> |
| <img src="screenshots/15_attack.png" width="256" alt="Attack"> | <img src="screenshots/16_movie_parn.png" width="256" alt="Movie"> | <img src="screenshots/17_movie_deedlit.png" width="256" alt="Movie"> |

## How to patch
1. Get a clean Japanese disc image as BIN/CUE with 14 tracks
2. Pick the patch for your console or BIOS: Japan, US or Europe; Japan is the safest for emulators
3. Apply the `.bps` to Track 01 with Floating IPS, or the `.xdelta` with Delta Patcher
4. Give the result the original Track 01 name, next to the other 13 tracks and the `.cue`

| Track 01 | SHA-1 |
|---|---|
| Before patching | `b5dd848c6dec9b4b0e8353b89044a99ad730f94f` |
| Japan | `5e4ac505766f5cb64df962ce0b1bed013d13b71f` |
| US | `ebf6e7f3a2a59a4ea61a2de4a2417166bfd322e4` |
| Europe | `37c93e543ff56e748658934cb61c5b1352e5bacd` |

## Tested
- Story from a new game to the credits, all 119 areas, the text windows, the movies, battles, arena fights, shops, saving and loading
- Done by script in Genesis Plus GX with the Japanese BIOS, using cheats and saved states

## Not tested
- A full playthrough by hand
- Real hardware and flash carts; one player has tried v1.0 on a MiSTer FPGA
- The US and Europe versions with a real US or European BIOS

The subtitles were made from the Japanese voices with speech recognition, so small mistakes are possible, and a few short shouts have no subtitle.

Unofficial fan translation, not affiliated with the rights holders. No game data included; you need your own disc.

*AI-Directed by Retch

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
