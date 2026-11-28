<h1 align="center">Modifier Finder</h1>

<p align="center">
  <b>A Windows crafting assistant for Path of Exile and Path of Exile 2.</b><br>
  It applies currency to the item in your stash, reads the result, and stops when your target
  modifiers are on the item.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest installer</b></a>
  &nbsp;·&nbsp; <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp; <a href="#fair-play-please-read">Fair play</a>
  &nbsp;·&nbsp; <a href="#license">License</a>
</p>

![Craft page](images/1-craft.png)

<table>
  <tr>
    <td width="50%"><img src="images/10-base-picker.png" alt="Base picker"><br><sub><b>Base picker</b>: every base with its art, stats and implicits</sub></td>
    <td width="50%"><img src="images/2-mod-picker.png" alt="Mod Picker"><br><sub><b>Mod Picker</b>: tiers, item levels, weights and a cost estimate</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/7-quick-buy.png" alt="Quick Buy"><br><sub><b>Quick Buy</b>: ready-made trade searches in one click</sub></td>
    <td width="50%"><img src="images/13-whats-new.png" alt="What's new"><br><sub><b>Updates</b>: one click to update, then a "What's new" screen</sub></td>
  </tr>
</table>

## What it does

- **Ready-made crafts.** Templates for maps (T16 / T16.5 Alchemy + Scour with goals such as More
  Currency), cluster jewels, Alt/Aug + Regal + Exalt, Chaos spam and more. Each template
  explains how it crafts, and PoE 2 gets its own.
- **Must-have and bonus targets.** Mark the modifier you need, and add the ones you'd like as
  *bonus* (a line starting with `?`, or **Add as bonus** in the Mod Picker). The craft runs on
  the must-haves, keeps any bonus that lands, and can try one extra Exalt or Augmentation for a
  bonus, but only when it can still land, so the must-haves are never at risk.
- **Mod Picker and base picker.** Browse every modifier an item can roll, with tiers, item levels
  and weights. Pick bases by slot and attribute, with their art, stats and implicits.
- **Quick Buy.** One click opens a ready-made search on the official trade site: maps to craft,
  bases, or items that already have your targets.
- **Orb auto-detect.** It finds your orbs in the currency tab, and you confirm them before they
  are saved.
- **Safety first.** Before every click it checks that the cursor arrived, that the game is
  focused and that the orb tooltip matches. It stops when a slot runs out or you move the mouse,
  and **Alt+1** or **Esc** stops it at once.

## Install

1. Download `ModifierFinder-<version>-setup.exe` from [the latest release](../../releases/latest).
2. Run it.
   - It installs for your Windows user only, so it needs no administrator rights.
   - It adds a Start menu entry and an uninstaller.
   - If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. The
     installer is not code-signed.

**Updates are one click.** When a new version is out, an **Update** button appears at the top
of the app. It downloads the new version, checks it and restarts on it, then shows what's new.
Your settings and positions stay.

![Update dialog](images/12-update-dialog.png)

A portable zip is attached to each release too. Unzip it anywhere and run
`ModifierFinder.exe`.

## How it works

Modifier Finder works through the game's normal window, the way you would by hand. It never
reaches inside the game.

1. **It reads the item the game's own way.** The cursor rests on the item and the app presses
   **Ctrl+Alt+C**, the game's "copy item" shortcut. The game puts the item's full text on the
   clipboard (rarity, modifiers, tiers) and the app reads that text. There is no OCR and no
   screen reading of the item.
2. **It checks your targets.** The text is compared with the modifiers you listed, using the
   modifier data from poedb that ships with the app.
3. **It applies the next orb with the mouse.** It right-clicks the orb in your currency tab and
   left-clicks the item, as a player would. Before every click it confirms that the cursor
   arrived, that the game window is focused and that nothing covers the spot. In PoE 1 it also
   reads the orb's tooltip first, so it never picks up the wrong orb or clicks an empty slot.
4. **It stops by itself** when the item has your targets, when a stash slot runs out, when the
   step limit is reached, when you move the mouse, or when you press **Alt+1** / **Esc**.

**Image matching is used only by Auto-detect.** It takes one screenshot of your open currency
tab to find where each orb sits, and you approve the result before anything is saved.

**What it never does:**
- read or write the game's memory,
- inject anything into the game process,
- change game files,
- look at or alter network traffic,
- work while the game isn't the focused window.

## Fair play: please read

Path of Exile's developers allow macros only within a strict rule. Staff have stated it as
**one server action per key press**, with no automated or timed input
([official forum guide](https://www.pathofexile.com/forum/view-thread/2077975)).

Modifier Finder applies many orbs after a single key press, so **it goes beyond that rule**.
Using it on a live account can lead to action against that account. Decide for yourself, and
use it at your own risk. This project is not affiliated with or endorsed by Grinding Gear Games.

## License

Modifier Finder is **freeware** ([LICENSE](LICENSE)), © ObaiDa.A (oubahell). It is free for
everyone, including crafting items in the game and trading or selling them. You may not sell, rent
or re-upload the app, put it in a paid product, change it, or present it as your own. Share the
[download page](../../releases) instead.

<br>

<p align="center">
  <sub>Crafted with care by</sub><br>
  <b>ObaiDa.A</b> &nbsp;·&nbsp; <code>oubahell</code><br>
  <sub>Modifier Finder &nbsp;·&nbsp; Path of Exile crafting assistant</sub>
</p>
