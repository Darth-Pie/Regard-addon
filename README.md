# Regard

**A private standing for each player you meet.**

An addon for **World of Warcraft: Forever**.

> **Version 0.2.0.** Regard has been played in the open world and in dungeons. The dots in the group finder have not been
> checked in the game yet. If you see an error, please open an issue on this page.

![A small red-to-green bar with a plus one, above a player's name and health bar.](images/over-heads.png)

*The bar over a player's head in the open world, here at +1. The name is hidden in this picture.*

Regard keeps a number for every player you have grouped with and shows it as a red-to-green bar. Nothing is sent to other players. The only thing saved is one table on your own computer.

## Install

1. Download `Regard-0.2.0.zip` from [Releases](https://github.com/Darth-Pie/Regard-addon/releases).
2. Unpack it into `World of Warcraft/_forever_/Interface/AddOns/`. You should end up with
   `AddOns/Regard/Regard.toc`.
3. Start the game. If it is already running, quit and start it again: `/reload` does not pick up a new addon.

To update, delete the `Regard` folder and unpack the new zip in its place. Your ratings are kept: they are saved in
the game's `WTF` folder, not in the addon's folder.

## What it does

- Each player starts at 0. Every change is an entry with its time, zone and an optional note, and a player's standing is the plain sum of their entries, with no cap. Deleting an entry takes back exactly what it gave. The bar is full at +50 and at -50. Past that only the number keeps growing. There are no tiers or titles.

- Regard adds a little by itself when someone groups with you, resurrects you, buffs you, waves at you or thanks you. Each kind counts at most once per player per day, with a 10-second wait. You set the amounts and switch any of them off in Options. Anything negative is entered by you.

![The Options page: the automatic amounts and the Show settings, with a live preview of the bar.](images/options.png)

*Options: the amount for each automatic kind, what to show, and Size and Width sliders for the bar over heads.*

- Right-click a portrait, a party frame or a name in chat and pick `+Rep`, `-Rep` or `Custom Rep...`. A line in your own chat confirms each one, such as `Regard +1 to Ann Vale (now +3)`.

![The Custom Rep window: the player's bar, a note box and buttons for +1, +3, +5, -5, -3 and -1.](images/custom-rep.png)

*Custom Rep...: pick an amount, add a note, press Add. The name is hidden in this picture.*

- Every player has a history: the Player window lists every entry with its time, zone and note, and has plus and minus buttons, notes and a `Forget player` button.

![The Player window: a player's bar and the history of their entries, with the automatic ones marked.](images/player-window.png)

*The Player window: the history of one player, with the name hidden. Right-click an entry to edit its note or delete it.*

- After a dungeon, Regard prints a link in your own chat. It opens a small window where you give each of the other four players a few points or take some away. In Stratholme and The Shaper's Terrace the link comes when the last boss dies. In other dungeons it comes when you leave after a boss kill.
- Standings also show as a small bar over a player's head in the open world (it needs friendly nameplates, and Options has Size and Width sliders for it), as a dot beside the leader on each group finder row (with everyone's dots and numbers in the hover tooltip), and in a searchable, sortable list of everyone you have met, from `/regard` or the minimap button.

![The Players page: each player with a bar and a number.](images/players.png)

*The Players page: everyone you have met, searchable and sortable. The names are hidden in this picture.*

![The minimap button's right-click menu: Open Regard, Automatic rep, Bars over heads, Dots in the group finder, Options, Hide this button.](images/minimap-menu.png)

*Right-click the minimap button for the menu.*

## Privacy

Regard reads game events (emotes, resurrection offers, buffs) but never sends anything to other players: no addon messages, no chat messages, no import and no export. Its only output is a line in your own chat. Your ratings stay on your computer. If the game lets the addon read your BattleTag, Regard signs its entries to it, so a file copied from another account, or an entry edited by hand, is set aside and never counted. This makes edits easy to see; the real protection is that nothing is ever shared.

## Slash commands

- `/regard` opens the window.
- `/regard minimap` shows or hides the minimap button.
- `/regard encounters` turns the boss-kill messages on or off. While they are on, each boss kill prints its encounter ID, to help fill the dungeon list.

## Known limits

- The texts Regard listens for when someone waves or thanks you are the English ones. Other languages do nothing for those two yet.
- Notes are cut at 255 letters, and a note with accented letters can be cut shorter.
- Deleting a player's last entry takes them off the list.
- Regard follows one dungeon run at a time for the whole account: starting a dungeon on another character replaces a run you left unfinished. A waiting rating stays in the minimap button's menu (`Rate your last group`) until you rate the group or close the window with X.

## Licence

MIT. See [LICENSE](LICENSE).

*Made with the help of AI (Claude).*
