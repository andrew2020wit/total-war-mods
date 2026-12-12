# AF Armageddon — User Guide

AF Armageddon is a campaign mod for *Total War: Warhammer 3* that makes the middle and late game
harder. On each of their turns AI factions get bonuses, and these bonuses grow as the campaign
goes on:

- gold, which grows with the turn number and with the number of your regions;
- experience for their characters;
- experience for the units in their armies;
- an effect bundle with research, recruitment and growth, the strongest one from turn 40 by default.

Every AI faction gets them, the ones of your own culture too: alliances, vassals and wars change
nothing. Only you and the rebels never get them. In the settings you can make the bonuses
smaller or bigger for each culture, or turn them off for it.

As the campaign goes on, all the factions also like you less and less, see
[Attitude to you](#attitude-to-you).

## Installation

1. Subscribe to [AF Armageddon](https://steamcommunity.com/sharedfiles/filedetails/?id=3665832094).
2. Subscribe to [Mod Configuration Tool](https://steamcommunity.com/sharedfiles/filedetails/?id=2927955021)
   (MCT). It provides the settings window. Without it the mod still works with the default
   settings, but you can't change them.
3. Enable both in the launcher. The order of the mods doesn't matter.

You can add the mod to a running campaign. Don't remove it afterwards, see
[Good to know](#good-to-know).

## Settings

![The settings window, with the list of a bonus multiplier open](../imgs/armageddon/arm-settings-9-5.png)

Open the Mod Configuration Tool window in the game and choose **AF Armageddon**, then **Settings**.
The version of the mod is shown in its title. The left column holds the gold, the experience and
the effect bundle, the right one the attitude to you, the log and the bonus multipliers of the
cultures. The screenshot is of an older version, without the effect bundle and the attitude.

| Section | Option | Default | What it does |
|---|---|---:|---|
| Gold | Percent of income per player region | 4 | Each of your regions adds this share of the AI income, 0-100 |
| Gold | Percent of income per turn | 2 | Each turn of the campaign adds this share of the AI income, 0-100 |
| Character experience | Experience per turn number | 200 | Multiplied by the turn number, 0-5000 |
| Character experience | Start turn | 5 | The first turn with this bonus, 1-200 |
| Unit experience | Start turn | 5 | The first turn with this bonus, 1-200 |
| Unit experience | Every n-th turn | 1 | How often a unit gets a whole extra rank: 1 is every turn, 3 is only the turns divisible by 3, up to 50. Divided by the bonus multiplier of the culture |
| Effect bundle | Turn of the strongest bundle | 40 | The strongest bundle starts on this turn, the weaker ones evenly before it, 1-200. 1 gives the strongest one from the first turn |
| Attitude to the player | Penalty per 10 turns | 20 | How much less all the factions like you every 10 turns, 0-50. 0 turns it off |
| Attitude to the player | Start turn | 10 | The penalty starts growing on this turn, 1-200 |
| Attitude to the player | Maximum penalty | 200 | The penalty stops growing here, 5-200 |
| Debug | Write a log file | Off | Writes a log, useful for finding problems |
| Bonus multiplier for cultures | One list for each culture | 1 | 0 to 5: makes the gold and the experience of this culture smaller or bigger, 0 turns its bonuses off |

Each campaign has its own settings, except **Write a log file**, which is the same everywhere.
A change made in a campaign applies to that campaign only, from the next turn of an AI faction.
In the main menu it applies to the next campaign you start, not to the ones already running. If
you add the mod to a running campaign, it has the default settings until you change them there.

### After the update to 9.10.0

The turns of the effect bundles are a setting now, **Turn of the strongest bundle**, and the
weaker bundles start evenly before it. With the default 40 they start on turns 8, 16, 24, 32
and 40, not 10, 20, 30, 35 and 40 as before. Your running campaigns get the new turns too, from
the next turn of each AI faction: they didn't have this setting, so they have its default.

### After the update to 9.9.1

Version 9.9.1 has new defaults: the character and the unit experience start on turn 5, units
get a rank every turn, and the attitude to you gets worse by 20 every 10 turns from turn 10, up
to 200. Your running campaigns keep the values they had. MCT saves all the settings, the default
ones too, so the main menu may also show the old values. An option whose value isn't the default
has the revert button (the round arrow) next to it: click it to take the new default, in the
main menu for new campaigns, in a running campaign for that campaign.

### After the update to 9.8.0

Up to version 9.7.0 the gold and the experience settings were the same for all your campaigns.
MCT doesn't carry them over: after the update they're back to their defaults, in the main menu
and in your running campaigns too. If you had changed them, set them again: in the main menu for
new campaigns, and in each running campaign in its own MCT window. The bonus multipliers and
**Write a log file** keep their values.

### Your own culture

Your own faction never gets the bonuses. The AI factions of your culture get them like all the
others, by the multiplier of your culture on the list. Set it to 0 if you don't want them to
get anything.

Up to version 9.6.0 the AI factions of your culture got no bonuses, whatever its multiplier.
After the update they get them in a running campaign too, with the multiplier of your culture
in that campaign, 1 unless you changed it.

### Bonus multiplier for cultures

The last section lists the cultures of the game and its DLCs. It's long, so scroll the right
column of the window to see all of them.

Each culture has a multiplier: 0, 0.1, 0.25, 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 3, 4 or 5. The
open list doesn't show all the values at once: scroll it down to see the biggest ones. With the
default 1 the culture gets the bonuses as they are, and with 0 it gets none of them, the effect
bundle included. Any other value changes:

- the gold: multiplied by it;
- the character experience: multiplied by it;
- the unit experience: **Every n-th turn** is divided by it and rounded, but it's never less
  than 1. With the default 1: the multiplier 0.1 gives a rank every 10th turn, 0.25 every 4th
  turn, 0.5 every 2nd turn, 0.75 and more every turn, so a multiplier above 1 can't make it
  faster. With 2: 0.1 every 20th turn, 0.25 every 8th turn, 0.5 every 4th turn, 0.75 every 3rd
  turn, 1 and 1.25 every 2nd turn, 1.5 and more every turn.

The effect bundle stays the same, and so do the start turns. The multipliers don't change the
[attitude to you](#attitude-to-you) either, not even 0. To weaken a culture as much as
possible but still let it grow, give it 0.1. To leave it as it is in the game, for example your
allies, give it 0: its factions lose their effect bundle on their next turn.

Like the other settings, each campaign has its own multipliers, see [Settings](#settings). If
you add the mod to a running campaign, every culture has 1 until you change it there. Cultures
from other mods aren't on the list, so they always have 1.

## What the AI gets

### Gold

From the first turn, on each of its turns a faction gets a share of its income:

```
income × (turn × percent per turn + your regions × percent per region) × bonus multiplier
```

So the gold grows on its own as the campaign goes on, and faster when you expand. With the
default settings, on turn 44 with 61 regions the share is 44 × 2% + 61 × 4% = 332%: a faction
with an income of 6,691 gets 22,214 gold on that turn. With the multiplier 0.5 its culture would
get half of that, 11,107.

A faction whose income is negative, for example because of its upkeep, gets no gold that turn.
The mod never takes gold away.

### Character experience

From the start turn, on each of its turns every character of the faction gets the turn number
multiplied by **Experience per turn number** and by the bonus multiplier of its culture. With the
default settings that's 1,000 on turn 5, 2,000 on turn 10 and 8,800 on turn 44.

### Unit experience

From the start turn, every unit in an army with a general gets one rank, up to rank 9. With the
default settings that's every turn from turn 5.

**Every n-th turn** counts from the start of the campaign, not from the start turn. With 3 and
the start turn 10, units get a rank on turns 12, 15, 18 and so on. The bonus multiplier of the
culture divides it, see [Bonus multiplier for cultures](#bonus-multiplier-for-cultures).

### Effect bundle

There are five bundles, each one stronger than the one before. Each faction has one bundle at a
time, the one of the current turn. **Turn of the strongest bundle** is the turn of the fifth
one, and the others start evenly between the start of the campaign and that turn, rounded up to
a whole turn. With the default 40:

| Bundle | From turn | Research rate | Local recruitment capacity | Growth |
|---:|---:|---:|---:|---:|
| 1 | 8 | +50 | +2 | +20 |
| 2 | 16 | +70 | +4 | +40 |
| 3 | 24 | +100 | +6 | +60 |
| 4 | 32 | +150 | +8 | +80 |
| 5 | 40 | +200 | +10 | +100 |

With 100 the bundles start on turns 20, 40, 60, 80 and 100, with 7 on turns 2, 3, 5, 6 and 7,
and with 1 the strongest bundle is there from the first turn.

Research applies to the faction, recruitment and growth to each of its provinces. The bundle
lasts two turns and is renewed every turn. A change of the setting applies from the next turn of
each faction, both ways: with a later turn a faction may get a weaker bundle, or none at all
yet. The bonus multiplier of the culture doesn't change the bundle, except 0: a faction of a
culture with the multiplier 0 loses it at the start of its next turn.

## Attitude to you

From the start turn on, all the factions like you less and less. Your faction gets the effect
bundle **Armageddon: growing distrust** with the game's own effect "Diplomatic relations with all
factions", the one the Sword of Khaine has at -10 to -40. The rest of the diplomacy stays as it
is: the AI decides by itself what to do with its worse attitude, for example declares war on you
sooner or refuses a treaty.

```
penalty = (turn - start turn + 1) × penalty per 10 turns / 10, rounded down, up to the maximum
```

With the default settings that's -2 on turn 10, -20 on turn 19, -62 on turn 40, and -200, the
maximum, from turn 109 on. The game gives the biggest empires -60 of its own, and the two add up.

- It applies to every faction, your allies, your vassals and the factions of your own culture
  included. The bonus multipliers of the cultures don't change it, not even 0.
- The factions of cultures from other mods don't get it, unless their mod links its culture to
  this effect of the game.
- The bundle is renewed at the start of each of your turns, so a change of the settings applies
  from your next turn, both ways: a smaller penalty or maximum makes the attitude better again,
  and **Penalty per 10 turns** 0 takes the bundle away. The wars already declared stay.
- If you add the mod to a running campaign after the start turn, you get the penalty of the
  current turn at once.

## Compatibility with other mods

AF Armageddon was made to be used with **Radious**, and it's compatible with any other mod.

- It consists of a script and its own effect bundles, and it doesn't change any existing game
  data.
- The order of the mods doesn't matter.
- The gold depends on the AI income, so mods that change the economy change this bonus too.

## Balance

Balance depends on many things: mods, factions, random events, your skills and your style. All
you can expect is that the difficulty gradually grows.

If it's too hard, lower the two gold percents, move the start turns and the turn of the strongest
bundle later or lower the multipliers of the strongest cultures, down to 0. If it's too easy,
raise the percents, move the start turns and the turn of the strongest bundle earlier or raise
the multipliers, up to 5.

If the whole world turns against you too soon, lower the penalty per 10 turns or its maximum, or
move its start turn later. If you want more wars, raise them.

## Good to know

- The mod is made for single player campaigns. It isn't designed for multiplayer and doesn't
  support it.
- Don't remove the mod from a running campaign: saves made with a mod may fail to load or crash
  without it.
- Turning a bonus off doesn't take back what the AI has already got.
- The log, if it's turned on, is `!!af_armageddon.txt` in the game folder, next to the game
  itself. Each turn starts there with a section of all the settings. It grows fast, close to
  1 MB per turn in a late game, so turn it on only to find a problem.
