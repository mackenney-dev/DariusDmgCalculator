# Darius Damage Calculator

A Windows app that calculates Darius's damage in League of Legends. Type in your stats and the enemy's armor, and the numbers update as you type.

## What it shows

| Ability | Result |
|---|---|
| Hemorrhage (passive) | Damage per tick, and per second at 5 stacks |
| Decimate (Q) | Blade and handle damage |
| Crippling Strike (W) | Bonus damage |
| Noxian Guillotine (R) | True damage at 0 to 5 stacks |

Q, W and R are shown with and without Noxian Might.

## Use it

1. Download `DariusDamageCalculator.exe` and open it. There's nothing to install.
2. Enter your level, bonus AD, lethality and armor penetration.
3. Enter your ability levels, and the enemy's level and armor.

## Accuracy

Armor is reduced by percentage penetration first, then lethality. The formulas were checked in the game at level 11 for version 1.1. The app matches patch 26.4.

**Known difference:** patch 26.24 lowered Hemorrhage's scaling from 30% to 25% bonus AD per stack, so the bleed shown here is too high. Q, W and R are not affected.

See `Readme.txt` for every formula and a tested example.

Made with Python and CustomTkinter. Not affiliated with Riot Games.
