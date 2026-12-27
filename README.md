# Satellaview magazines (Super Famicom) – English translations

Fan patches that put the magazines broadcast for Nintendo's **Satellaview** (BS-X) into American English.

> [!IMPORTANT]
> **You need your own BS-X BIOS.** These patches are only for the magazines. They do not contain, change or translate the
> BIOS. The BIOS and the original magazines are not included.

| Issue | Status |
|---|---|
| **BS Nintendo HP 5-31** (1998) | [v1.0](../../releases), the whole issue in English |
| **More magazines** | Coming |

## BS Nintendo HP 5-31

In 1998 this magazine brought pages of Nintendo's web site to players with no Internet. This issue has news about Pokémon
Stadium, F-ZERO X, 1080° Snowboarding, Super Famicom Wars and The Legend of Zelda: Ocarina of Time, months before some of
them came out.

| Original | English |
|---|---|
| ![Japanese cover](screenshots/00_cover_japanese.png) | ![English cover](screenshots/01_cover.png) |
| ![Zelda page in Japanese](screenshots/04_zelda_japanese.png) | ![Zelda page in English](screenshots/04_zelda.png) |

- All 30 pages are in English, with letters of different widths so that the text reads naturally.
- The logos and headings that were in Japanese were drawn again in English.
- The menu descriptions, controls box, quit message and the title in the BIOS list are in English too.

| | |
|---|---|
| ![Menu](screenshots/02_menu.png) | ![Pokémon Stadium](screenshots/03_pokemon_stadium.png) |
| ![F-ZERO X](screenshots/05_fzero_x.png) | ![Super Famicom Wars](screenshots/09_super_famicom_wars.png) |
| ![Map guide](screenshots/11_map_guide.png) | ![1080° soundtrack](screenshots/12_1080_soundtrack.png) |
| ![Nintendo 64](screenshots/13_nintendo_64.png) | ![Card history](screenshots/10_card_history.png) |
| ![Controls](screenshots/07_controls.png) | ![Quit](screenshots/08_quit.png) |

## Download and patching

Download the zip from [Releases](../../releases) or take the files from the `patches` folder.

1. You need `BS Nintendo HP - 5-31 Gou (Japan) (Magazine).bs`, the original Japanese magazine.
2. Apply `BS Nintendo HP 5-31 (English) v1.0.bps` to it with Floating IPS (flips), beat or Rom Patcher JS. Don't apply it
   to the BIOS. Keep the `.bs` extension.
3. Put your own BS-X BIOS where your emulator looks for it. In RetroArch that is the `system` folder, as `BS-X.bin`.
4. Open the patched file in an emulator that supports the Satellaview, such as Mesen. The BIOS starts first: choose
   **Load Stored Data**, then **Nintendo HP 5/31**.

| File | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| Before (Japanese) | 1,048,576 | A95AF89E | 32f1be6835618cc5f787cff8a517e6e6 | 18245217bee4cbbe5889420ff4735b935de660b1 |
| After (English) | 1,048,576 | 99539EE4 | 9cad2b0a6a367329d359ae03b906ab04 | 60bbe20fe0b02cdda42b4cd7f2b56353e70f8e7d |

![Title in the BIOS list](screenshots/06_bios_list.png)

The BIOS in this picture was already in English. That comes from a separate BIOS translation, not from this patch.

**Controls:** the D-pad moves the hand and scrolls, A opens a link, B goes back, hold X to see the controls, Y quits.

## Known limits

- Words inside the game screenshots, and in the Heisei Shin Onigashima picture, are still Japanese.
- **Not tested on a real console.** Tested in Mesen and in the Mesen-S core of RetroArch, with a BIOS already translated
  into English.
- No Japanese speaker has checked the translation. If you find a mistake, please open an [issue](../../issues) with a
  screenshot.

## Credits

- **Ivan Ferrel**: idea, direction and playtesting.
- Made with the help of AI (Claude, by Anthropic): translation, hacking and tools.

## Legal

Unofficial, free, non-commercial fan patches, not affiliated with Nintendo or St.GIGA. All names and trademarks belong to
their owners. Please don't sell these patches and don't share patched files.
