# Tabletop Clocks

Segmented progress clocks for tabletop games, drawn from plain text in your note. Track the alarm, the plan, the faction that wants you dead. Click a segment to tick it, race two clocks against each other, and the note keeps the count. Counters and stopwatches sit beside them, for arrows, torches and the ritual that finishes in ten minutes.

![Tabletop Clocks in a heist note, with the note's text beside it](docs/demo.png)

**Try it in your browser** before installing: https://bulkhead.bananafest-destiny.com/press/tabletop-clocks/ runs the real plugin code over a sample note and shows the note's text changing as you click.

## Write a clock

Write a `clocks` block, one clock per line:

````
```clocks
# The score
Alarm 1/4 red
Crack the vault 2/6
Get out 0/4 vs The watch closes in 1/6
# Factions
[[Red Hand gang]] wants revenge 3/8 orange
```
````

Switch to reading view (or live preview) and each line becomes a clock.

| Write | Meaning |
| --- | --- |
| `Alarm 1/4` | a clock named Alarm, 1 of 4 segments filled |
| `Alarm` | a new clock with the default size from settings |
| `red`, `orange`, `yellow`, `green`, `cyan`, `blue`, `purple`, `pink` at the end | the clock's colour |
| `Get out 0/4 vs The watch 1/6` | a racing pair, side by side; when one fills, the other fades |
| `# Factions` | a heading that starts a new group |
| `[[Note]]` in the name | click the name to open that note |

Clocks run from 2 to 12 segments.

The command **Insert clocks** drops a starter block at the cursor.

## At the table

| Do | How |
| --- | --- |
| Fill up to a segment | click it |
| Clear the last segment | click it again, or press − |
| Tick one segment | press + |
| Use the keyboard | click a clock (or tab to it) and use the arrow keys |
| Add a clock | type in the box under the clocks: `Rumours`, `Ritual 0/8 purple`, or a racing pair |

A full clock glows and shows **Full**, and a short notice says so (you can turn that off).

Every change is written back into the line, so the note always reads fine as text, syncs like any note, and still makes sense if you ever uninstall the plugin.

## Counters and stopwatches

A line with a colon and a number is a counter. A colon and a time is a stopwatch. They go in the same block as the clocks:

````
```clocks
# Supplies
Arrows: 18 of 20
Torches: 3 orange
# The ritual
Ritual: 4:12 of 10:00 purple
Session: 0:00
```
````

| Write | Meaning |
| --- | --- |
| `Arrows: 18` | a counter at 18; − and + step it, and it can go below 0 |
| `Arrows: 18 of 20` | a counter that stays between 0 and 20, with a bar |
| `Ritual: 4:12` | a stopwatch at 4 minutes 12 seconds (`1:04:12` past an hour) |
| `Ritual: 4:12 of 10:00` | a stopwatch that stops at 10 minutes, with a bar |

A colour word at the end and a `[[Note]]` in the name work as they do for clocks. The arrow keys step a counter you have clicked or tabbed to.

A stopwatch has play/pause and reset. While it runs the line in the note doesn't change; pausing writes the time into it, and reset writes `0:00`. A running stopwatch keeps running when you switch notes or close Obsidian: the plugin remembers when it started (in its own data, by note and name) and counts from then. One with a time to reach shows **time's up** with a short notice when it gets there (the same setting turns that off).

## For other plugins

Each change fires a workspace event:

```ts
this.registerEvent(
	this.app.workspace.on('tabletop-clocks:change', (e) => console.log(e.name, e.filled, e.size, e.full)),
);
```

The event carries `sourcePath`, `name`, `link`, `filled`, `previous`, `size` and `full`.

Counters fire `tabletop-clocks:count` with `sourcePath`, `name`, `link`, `value`, `previous` and `max`. Stopwatches fire `tabletop-clocks:stopwatch` when they start, pause or reset, with `sourcePath`, `name`, `link`, `seconds`, `running` and `limit` (in seconds).

[Session Log](https://github.com/walkertbrown/session-log) listens for clock changes, so with both installed every tick lands in your session note's log: `- 21:02 The watch closes in: 3/6`.

## Credit

Progress clocks come from John Harper's *Blades in the Dark*. This plugin is not made by or affiliated with its publisher; it just draws the clocks.

## Privacy

Tabletop Clocks does not use the network, has no accounts, collects nothing and sends nothing. It only edits the `clocks` block it is drawing, and keeps the start times of running stopwatches in its own settings file.

## Install

From Obsidian: open Settings → Community plugins. A new vault starts in Restricted mode, with no Browse button: press **Exit Restricted mode** (not **Turn on and reload**, which turns Restricted mode back on). Then press **Browse**, search "Tabletop Clocks", press **Install**, then **Enable**.

By hand: download `main.js`, `manifest.json` and `styles.css` from [the latest release](https://github.com/WickedCreativeSystems/tabletop-clocks/releases/latest) into `<your vault>/.obsidian/plugins/tabletop-clocks/`. Make the `plugins` and `tabletop-clocks` folders if they aren't there. `.obsidian` is a hidden folder, so turn on hidden files in your file manager to see it. Then open Settings → Community plugins, press **Exit Restricted mode** if it shows, press the reload button (the circular-arrow icon) next to Installed plugins, and switch Tabletop Clocks on.

## Also from this maker

- [Mapsmith](https://github.com/walkertbrown/mapsmith): towns, dungeons and ships drawn from a seed right in your note, with numbered places you can click for a name, a hook and a note. Free, with a $6 Pro save that brings any map into Foundry, Atlas VTT or Roll20 with its walls, doors and lights (walls and lights in Roll20 need a paid Roll20 plan).
- [Dice Tray](https://github.com/walkertbrown/dice-tray): rolls dice, random tables and note sections inline, and reads Dice Roller's `dice:` syntax.
- [Quick Initiative](https://github.com/walkertbrown/quick-initiative): a light initiative tracker that lives as plain text in your note.
- [Session Log](https://github.com/walkertbrown/session-log): a quick log for game night. Fights, rolls and clock ticks log themselves.
- [Encounter Builder](https://github.com/walkertbrown/encounter-builder): plan fights against the 5E XP budget, then start them in Quick Initiative.

## Source

https://github.com/walkertbrown/tabletop-clocks

## On your players' phones

[DM Screen](https://github.com/walkertbrown/dm-screen), from the same maker, shows these clocks on your players' phones, ticking as you tick them. They open a link or a QR code in any phone browser, with nothing to install. DM Screen is paid ($12 once, [on itch.io](https://bulkhead.bananafest-destiny.com/go/dm-screen/tabletop-clocks-readme)) with a free one-hour trial. Tabletop Clocks stays free.

With DM Screen installed, the **Players** button under the clocks starts sharing, with the open note's clocks on their phones.

### Ads

Tabletop Clocks shows one static ad, inside its own clocks block: the **Players** button. Without DM Screen installed, pressing it opens a short note about DM Screen with a link to its page. Nothing is loaded from the internet to show it, and the link opens only if you click it. Turn the button off under **Settings → Tabletop Clocks → Players button**.

## Playing alone

[Solo Oracle](https://github.com/walkertbrown/solo-oracle), from the same maker, is for games with no GM: ask it yes or no, frame scenes, keep threads and people, and roll on your own tables, with every answer written into the note. It's free.

## Build

```
npm install
npm test
npm run build
```

MIT licensed.

## All four paid tools for $20

[The Tabletop Toolkit](https://bulkhead.bananafest-destiny.com/go/bundle/tabletop-clocks) on itch has DM Screen, Mapsmith Pro, Solo Oracle Pro and Bulkhead (a starship deck-plan maker). Bought one by one they cost $36. Together they are $20 until 1 January.

The plugin's settings tab shows the same link, as one fixed line at the bottom. It is part of the plugin, loads nothing from the internet, and only opens the page if you click it (the click goes through our site, which counts it).
