<div align="center">

# ⚔️ Shell Knight Quest

**A retro RPG where every attack is a Linux command.**

### [▶ Play it in your browser](https://mikehq777.github.io/shell-knight-quest/)

Free · No download · No account · Works on desktop and phone

<img src="screenshots/gameplay.gif" alt="Gameplay: the knight walks into tall grass, meets a Syntax Slime and defeats it by typing pwd" width="800">

</div>

---

## What is this?

Monsters born from bad commands have overrun the realm's shell, and you are the knight sent to clean it up.

Explore the overworld, fight wild monsters in the tall grass, open treasure chests for better swords and armor, and storm three castles. There's a catch: **you can't just press a button to attack.** Every strike, potion and escape is a riddle, and you answer it by typing a real Linux command.

```
Syntax Slime asks:  Show the last 5 lines of battle.log.

knight@filefields:~$ tail -n 5 battle.log
✨ The spell works!  The Iron Sword hits for 7 damage!
```

Get it right and your blow lands. Get it wrong and the monster strikes back.

## Who is it for?

- **Beginners** who want to learn the terminal without reading a manual. The riddles start with `ls`, `cd` and `pwd`.
- **Students** preparing for IT, networking or sysadmin work who want practice that sticks.
- **Anyone who already knows Linux** and fancies a quick monster-bashing nostalgia trip.

You don't need Linux installed. Everything runs in your browser.

---

## How to play

1. Click **[Play](https://mikehq777.github.io/shell-knight-quest/)**, then **Play** on the title screen.
2. Walk around. **Tall grass** hides monsters, **chests** hold gear, and **signs** give tips.
3. In battle, pick **FIGHT**, **BAG**, **BOOK** or **RUN**.
4. A riddle appears in the **Spell Terminal**. Type the command and press **Enter**.
5. Beat the castle boss to unlock the next land.

### Controls

| | Keyboard | Phone |
| --- | --- | --- |
| Move / choose | Arrow keys or WASD | D-pad |
| Select / talk / open | Enter or Space | A |
| Back | Esc | B |
| Menu | M | MENU |

### Stuck on a riddle?

| Type this | And you get |
| --- | --- |
| `hint` | A clue (your strike does half damage) |
| `man grep` | A pocket manual for any command |
| `help` | Every terminal command |

Miss twice and the answer is shown, so you learn it for next time. Every spell you cast is saved in your **Spellbook**.

> **Combo tip:** answer three riddles in a row on the first try and your strikes hit **1.5× harder**.

---

## Features

- 🗺️ **Three lands, three castles:** the Filefields, Pipewood and Ashen Root
- 📜 **114 riddles** covering files, text and pipes, permissions, processes, networking and more
- 👾 **19 original monsters**, from the Syntax Slime to Segfault, the Kernel Wyrm
- 🛡️ **12 playable knights**, each with a perk. Three are hidden until you conquer castles.
- 🎨 **Skins:** change your helm, plume, blade and shield. Red helmet and a gold sword? Go for it.
- 🎵 **Two music tracks** (*Bright* and *Dark*) with separate music and effects volume
- 📱 **Plays anywhere:** it fills a big monitor on desktop and turns into a handheld console on phones
- 💾 **Auto-save** in your browser, so you can close the tab and continue later

---

## Screenshots

<table>
<tr>
<td width="50%"><img src="screenshots/title.png" alt="Title screen: a castle hidden in a moonlit forest"><br><sub><b>Title screen.</b> A castle hidden in a moonlit forest.</sub></td>
<td width="50%"><img src="screenshots/overworld.png" alt="The Filefields overworld next to the Spell Terminal"><br><sub><b>The overworld.</b> Explore, find chests, avoid (or seek) the grass.</sub></td>
</tr>
<tr>
<td><img src="screenshots/battle.png" alt="A battle with a riddle in the Spell Terminal"><br><sub><b>Battle.</b> Wrong spells hurt. Right ones hit back.</sub></td>
<td><img src="screenshots/armory.png" alt="The Armory with 12 knights and skin options"><br><sub><b>Armory.</b> Pick your knight and dress them up.</sub></td>
</tr>
</table>

<p align="center">
<img src="screenshots/mobile-title.png" alt="Title screen on a phone" width="220">
&nbsp;&nbsp;
<img src="screenshots/mobile-game.png" alt="Handheld console layout on a phone" width="220">
<br><sub><b>On your phone.</b> D-pad, A/B buttons and the same quest.</sub>
</p>

---

## Meet the knights

| Knight | Perk |
| --- | --- |
| **Sir Bash** | Balanced. A good first pick. |
| **Dame Zsh** | Combos kick in after only 2 answers |
| **Sir Grep** | Hints never weaken strikes |
| **Dame Vim** | +2 attack, but less HP |
| **Sir Fish** | Potions heal 70% |
| **Dame Awk** | +2 defense and +2 HP, but −1 attack |
| **Sir Sed** | Monsters drop potions twice as often |
| **Dame Tmux** | +30% XP |
| **Sir Cron** | Heals after every win |
| 🔒 **???** | Conquer the first castle |
| 🔒 **???** | Conquer the second castle |
| 🔒 **???** | Defeat the final boss |

Choose your knight in **Knights** on the title screen, or in **Armory** from the in-game menu.

---

## FAQ

**Is my progress saved?**
Yes, automatically, in your browser. Use the same browser and device to continue. Clearing your browser data erases the save.

**The music isn't playing.**
Browsers only allow sound after you interact with the page, so press any key or tap once. You can pick a track or turn the music off in **Settings**.

**Do I need to type exact commands?**
No. Equivalent answers count: `ls -la`, `ls -al` and `ls -l -a` all work, and quotes or `sudo` don't matter.

**Is it really free?**
Yes. No ads, no account, no analytics.

---

## Run it yourself

Download or clone the repo, then serve the folder:

```bash
git clone https://github.com/mikehq777/shell-knight-quest.git
cd shell-knight-quest
python3 -m http.server 8000
```

Open <http://localhost:8000>. A local server is needed for the music. Double-clicking `index.html` works too, just without music.

The whole game is one `index.html` file plus the `music/` folder. There's no build step and no dependencies.

---

<div align="center">

All monsters, knights and pixel art are original. Made with vanilla JavaScript and `<canvas>`.

**[▶ Play now](https://mikehq777.github.io/shell-knight-quest/)** · If you enjoyed it, a ⭐ helps others find it!

</div>
