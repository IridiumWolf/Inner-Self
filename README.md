# Iridium's Inner Self

IridiumWolf's personal build of [Inner Self](https://github.com/LewdLeah/Inner-Self) by **LewdLeah**, an AI Dungeon script that lets story characters learn, plan and adapt over time.

All credit for the script goes to LewdLeah. For the full documentation, or the stock experience, see the [original](https://github.com/LewdLeah/Inner-Self).

## What's different

Based on Inner Self v1.0.2, which bundles Auto-Cards v1.1.3.

- **Warm-up:** the script does nothing until the adventure's action count reaches 3. This works around the context being cut off on the first actions.
- **Em-dashes are left alone:** the original can turn a lone em-dash into a semicolon.
- Generated cards have the type **Autocard**, and the scripts' own cards have the type **Script Config**. The original uses "class" for both.
- "persian" is no longer on Auto-Cards' list of words that can't become a card title (a fix for Pokémon scenarios).

| Default setting (bundled Auto-Cards) | Original | This build |
|---|---|---|
| Auto-Cards enabled at the start | off | on |
| Turns between automatic cards | 40 | 9999 (cards are made on request) |
| Maximum generated entry length | 600 | 450 |
| Memory size before it is summarized | 3200 | 2750 |

You can still change these in game from the configuration story cards.

## Install

1. Open the [AI Dungeon website](https://aidungeon.com/) on a computer and edit your scenario.
2. In the **Details** tab, scroll down to **Scripting**, turn on **Scripts Enabled** and select **Edit Scripts**.
3. Replace everything in each tab with the matching file:

| Tab | File |
|---|---|
| Library | [src/library.js](src/library.js) |
| Input | [src/input.js](src/input.js) |
| Context | [src/context.js](src/context.js) |
| Output | [src/output.js](src/output.js) |

4. Save.

## License

[MIT](LICENSE). Original script © LewdLeah, modifications © IridiumWolf.
