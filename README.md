# Akenai Yoru ga Kuru Mae ni: English patch

An unofficial English patch for the Refine Edition of 明けない夜が来る前に (*Before Endless Night*), a short, free, all-ages visual novel by Gensou Eigakan (幻創映画館).

Souya comes to at the crossing he passes every day on his way to school, just as a crowd gathers around an accident. Nobody answers him. Nobody even sees him, except for Yuumi, a nervous girl with a large case and a business card.

**This is an AI-assisted translation.** AI wrote the first drafts. A person who had already read the whole game in Japanese then went through the English, rewrote what needed it, and approved every line.

## What you need
- A Windows PC. The patch was tested on Windows 11. The game's own manual lists Windows 8.1, 10 and 11.
- The **Refine Edition** (`akeyoruR.zip`), free from the [official page](https://gensou1945.sakura.ne.jp/akeyoru.htm). Click the green button at the bottom of the page to download. If it doesn't appear to work, right-click and click "save link as". Confirm the download. The patch is not made for the original 2010 version.
- `patch.xp3` from the [latest release](../../releases/latest).

You don't need to set Windows to Japanese or install any fonts.

## How to install
1. Unzip the game.
2. **Rename the game's folder to something in plain English letters, such as `akeyoru`.** On a PC that isn't set to Japanese, the game won't start until you do. Keep it somewhere whose path has no Japanese in it either.
3. Put `patch.xp3` in that folder, next to `akeyoruR.exe`. Don't unpack or rename it.
4. Run `akeyoruR.exe`.

To go back to Japanese, delete `patch.xp3`.

## What is translated
- The whole story
- The menus, messages, chapter names and credits
- The extras: the bonus skit, the afterword, and the voice actor interview, which now has subtitles

The patch also lets you hold Ctrl to skip, and makes full screen borderless.

## Controls
| Key | What it does |
|---|---|
| Left click, Enter or wheel down | Next line |
| Right click or Esc | Menu: save, load, volume, text speed, full screen |
| Ctrl | Skip while held |
| A | Auto mode |
| R or wheel up | Backlog |
| Space | Hide the text |

## Is it safe?
The patch is one data file for the game's engine, KiriKiri. There is no installer and no program to run. To check that your copy is the one published here, compare its SHA-256 for version 1.0:

```
460d5439335ce92469d2b0d2afa7b623cf9af7c9eb65195f8012aff1ad70b965
```

In PowerShell: `Get-FileHash patch.xp3`

## Something wrong?
Open an issue in the **Issues** tab. For a mistake in the text, a screenshot helps most. Please keep story spoilers out of the title.

## Credits
- **Game:** Wakatsuki Setsuna (若月せつな), Gensou Eigakan
- **Voice of Yuumi:** Tsuyuri Yotsuba (つゆりよつば)
- **English translation:** Tsukiyomi, [VNDB](https://vndb.org/p32917)
- **Font in the patch:** [Selawik](https://github.com/microsoft/Selawik) by Microsoft, under the SIL Open Font License 1.1. The license is included in this repository.

This is a free fan project. It isn't affiliated with or endorsed by Gensou Eigakan, and all rights to the game belong to its creator. The game itself isn't included here: please download it from the official page.
