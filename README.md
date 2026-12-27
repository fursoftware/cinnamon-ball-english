# Cinnamon Ball: English translation

A fan-made English translation of **Cinnamoroll: Cinnamon Ball – Kurukuru Sweets Paradise**
("Twirly Sweets Paradise"), a Japan-only Nintendo DS pinball game from 2007 starring Sanrio's Cinnamoroll.

| Title screen | Main menu | Story | Stage start |
|:---:|:---:|:---:|:---:|
| ![Title screen](images/01-title.png) | ![Main menu](images/02-main-menu.png) | ![A story page with Chiffon in her new pointy hat](images/03-story.png) | ![Stage 10, Beach, starting](images/04-stage-start.png) |
| **Ski Slopes** | **Magic Shop** | **Park** | **Toy Shop** |
| ![Three bells in a row on the Ski Slopes pinball table](images/05-ski-slopes.png) | ![The Magic Shop pinball table](images/06-magic-shop.png) | ![The Park pinball table](images/07-park.png) | ![Three trains in a row on the Toy Shop pinball table](images/08-toy-shop.png) |
| **Beach** | **Friends Games** | **Fun Coloring** | **Sweets Album** |
| ![Three fish in a row on the Beach pinball table](images/09-beach.png) | ![The Soccer minigame](images/10-soccer.png) | ![A colored-in picture of Milk riding a broom](images/11-coloring.png) | ![Fruit Parfait in the Sweets Album](images/12-sweets-album.png) |

## What is translated

- **Story:** every story page, from the opening to the ending.
- **Pinball:** stage names, goals, how to play, pause menus, results and unlock messages.
- **Side content:** the minigames, coloring pages, High Score Book and all 100 sweets in the album.
- **Everything else:** the title logo, menus, buttons, save messages, credits and the name shown on the DS menu.

All of the game's text is drawn as pictures, so the lettering was redrawn to match the original style.

## How to play

You need your own copy of the Japanese game. **No ROM is included here, so please don't ask for one.**

| Original ROM | |
|---|---|
| Size | 16,777,216 bytes |
| CRC32 | `94E5E239` |
| SHA-1 | `3272789da5f6864df7837929e8c6a69183c8c257` |

1. Download the `.bps` file from the [latest release](../../releases/latest).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new ROM in a DS emulator or on a real DS with a flashcart.

The game has been played from start to finish on a real DS with a DSpico flashcart.

If you have Python 3, you can download this whole repository and use the included script instead:

    python3 apply_bps.py "Cinnamon Ball (Japan).nds" patch/cinnamon-ball-english-v1.2.bps "Cinnamon Ball (English).nds"

The patched ROM should be 16,777,216 bytes with CRC32 `438FAB3A`.

## Known issues

- Savestates only work with the version they were made in. Normal in-game saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## Changes

- **v1.2:** Redrawn "Stage Clear!" title: sharper letters with a clean, even outline.
- **v1.1:** Cleaner lettering: "Stage Clear!", "Start!", "Game Over" and other titles are evenly spaced, and words no longer run together in the story, sweets names and credits.
- **v1.0:** First public release.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** translation, programming and testing
- **Fredoka** (SIL Open Font License), used for lettering in the graphics
- **DeSmuME**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Sanrio or Rocket Company.
Cinnamoroll and the original game belong to their respective owners.
