# Regard

**A light, private way to remember the players you meet.**

An addon for **World of Warcraft: Forever**.

> **Version 0.3.0.** New look, matching ElvUI and EllesmereUI. It has passed its automated tests but has not been checked
> in the game yet, and the pictures below still show the old look. If something looks wrong or you see an error, please
> open an issue on this page.

![A small red-to-green bar with a plus one, above a player's name and health bar.](images/over-heads.png)

*The bar over a player's head in the open world, here at +1. The name is hidden in this picture.*

Regard keeps one number for each player, shown as a red-to-green bar. It goes up a little by itself when someone does you a good turn, and you can change it with a right-click. Install it and play: there is nothing to set up, and only you can see it.

## Why another one

There are already good addons for keeping notes on players, and several of them do more than Regard. Depending on the one you pick, you get tags, presets, custom ranks, alerts when someone you know is nearby, logs of every group, or syncing with friends. If you want those, use one of them.

Regard is for people who only want to know "have I played with this person, and how did it go?" It was made to be light and easy to use, and it stays that way by leaving things out:

- **One number per player.** There are no tags, stars, categories or ranks to choose from.
- **Nothing to set up.** It works as installed, and the settings fit on one page.
- **Quick to use.** Right-click a player and pick `+Rep` or `-Rep`. After a dungeon, one small window rates the whole group.
- **Quiet.** It has no alerts and no sounds, and no window opens by itself. After a dungeon you get one line in your own chat, with a link to rate the group.
- **A short list.** A player is added only when they do something Regard counts or when you rate them. People who just walk past are not tracked.
- **Small.** The download is under 100 KB and uses no libraries.
- **Private.** Ratings cannot be sent, synced, imported or exported.

## Matches your UI

With **ElvUI** or **EllesmereUI**, Regard's windows take that UI's look, accent colour and font, and follow along when you change them. With neither, Regard has a dark green look of its own. To keep that look beside ElvUI or EllesmereUI, turn off `Match ElvUI or EllesmereUI` in Options and type `/reload`.

## Install

1. Download `Regard-0.3.0.zip` from [Releases](https://github.com/Darth-Pie/Regard-addon/releases).
2. Unpack it into `World of Warcraft/_forever_/Interface/AddOns/`. You should end up with
   `AddOns/Regard/Regard.toc`.
3. Start the game. If it is already running, quit and start it again: `/reload` does not pick up a new addon.

To update, delete the `Regard` folder and unpack the new zip in its place. Your ratings are kept: they are saved in
the game's `WTF` folder, not in the addon's folder.

## How it works

**By itself.** Someone who joins your party, buffs you, waves at you or thanks you gets +1, and someone who resurrects you gets +3. Each kind counts once per player per day, unless you change that in Options, where you also set the amounts and switch any of them off. Regard never takes points away by itself: anything negative comes from you.

![The Options page: the automatic amounts and the Show settings, with a live preview of the bar.](images/options.png)

*All the settings, on one page.*

**By hand.** Right-click a portrait, a party frame or a name in chat and pick `+Rep`, `-Rep` or `Custom Rep...`, which gives or takes up to 5 and has room for a note. A line in your own chat confirms each one, such as `Regard +1 to Ann Vale (now +3)`.

![The Custom Rep window: the player's bar, a note box and buttons for +1, +3, +5, -5, -3 and -1.](images/custom-rep.png)

*Custom Rep...: pick an amount, add a note if you like, press Add. The name is hidden in this picture.*

**After a dungeon.** Regard prints a link in your own chat. It opens a small window with the other four players, each starting at +3. Change what you like and press Add.

You see the result in three places:

- **Over their head**, as a small bar in the open world. This needs friendly nameplates.
- **In the group finder**, as a dot beside the leader of each group. Hover for the rest of the members.
- **In your list**, which you can search and sort. Open it with `/regard` or the minimap button, and click a player for their history: every change with its time, zone and note.

![The Players page: each player with a bar and a number.](images/players.png)

*Everyone in your list. The names are hidden in this picture.*

![The Player window: a player's bar and the history of their entries, with the automatic ones marked.](images/player-window.png)

*One player's history, with the name hidden. Right-click an entry to edit its note or delete it.*

![The minimap button's right-click menu: Open Regard, Automatic rep, Bars over heads, Dots in the group finder, Options, Hide this button.](images/minimap-menu.png)

*Right-click the minimap button to switch the main parts on or off.*

Everyone starts at 0, and the number is the plain sum of the changes, with no cap. Delete a change and it takes back exactly what it gave. The bar is full at +50 and at -50.

## Privacy

Regard reads game events (emotes, resurrection offers, buffs) but never sends anything to other players: no addon messages, no chat messages, no import and no export. Your ratings are one table on your own computer. If the game lets the addon read your BattleTag, Regard signs its entries to it, so a file copied from another account, or an entry edited by hand, is set aside and never counted. This makes edits easy to see; the real protection is that nothing is ever shared.

## Slash commands

- `/regard` opens the window.
- `/regard minimap` shows or hides the minimap button.
- `/regard encounters` turns the boss-kill messages on or off. While they are on, each boss kill prints its encounter ID, to help fill the dungeon list.

## Known limits

- The texts Regard listens for when someone waves or thanks you are the English ones. Other languages do nothing for those two yet.
- The link to rate your group comes as soon as the last boss dies in Stratholme and The Shaper's Terrace. In other dungeons it comes when you leave after a boss kill.
- Regard follows one dungeon run at a time for the whole account: starting a dungeon on another character replaces a run you left unfinished. A waiting rating stays in the minimap button's menu (`Rate your last group`) until you rate the group or close the window with X.
- Notes are cut at 255 letters, and a note with accented letters can be cut shorter.
- Deleting a player's last entry takes them off the list.

## Licence

MIT. See [LICENSE](LICENSE).

*Made with the help of AI (Claude).*
