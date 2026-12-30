========================================
DARIUS DAMAGE CALCULATOR - HOW TO USE
========================================

Made by mack
GitHub: https://github.com/mackenney-dev

Version 1.1 - Fixed with in-game tested values!

========================================
INSTALLATION
========================================

NO INSTALLATION NEEDED!

Just double-click "DariusDamageCalculator.exe" to open the calculator.

========================================
HOW TO USE THE CALCULATOR
========================================

LEFT PANEL (Input Your Stats):
-------------------------------

1. PLAYER STATS
   - Player Level: Click and type your Darius level (1-18)
   - Bonus AD: Enter total bonus AD from your items
   - Lethality: Enter lethality from your items
   - Armor Pen %: Enter additional armor penetration % (if you have Black Cleaver, etc.)

2. ABILITY LEVELS
   - Q Level: Type 1-5 (auto-corrects if you type higher)
   - W Level: Type 1-5
   - E Level: Type 1-5
   - R Level: Type 1-3

   TIP: If you type a number higher than max, it automatically sets to max level
   TIP: If you type something that's not a number, it defaults to level 1

3. ENEMY STATS
   - Enemy Level: Type enemy champion level (1-18)
   - Enemy Armor: Enter the enemy's total armor

   NOTE: For ultimate (R), armor doesn't matter since it deals TRUE DAMAGE!

RIGHT PANEL (See Your Damage):
-------------------------------

The calculator shows damage for each ability:

- HEMORRHAGE (Passive): Damage per tick and total DPS at 5 stacks

- DECIMATE (Q):
  * Blade damage (when you hit with outer edge)
  * Handle damage (when you hit with inner part - 35% of blade)
  * Shows "No Might" vs "With Might" (Noxian Might = 5 stacks)

- CRIPPLING STRIKE (W):
  * Bonus damage based on 140-160% total AD
  * Shows "No Might" vs "With Might"

- NOXIAN GUILLOTINE (R):
  * TRUE DAMAGE table showing damage at 0-5 Hemorrhage stacks
  * "No Might" column: Damage without Noxian Might active
  * "With Might" column: Damage when hitting a NEW target while Might is already active
  * At 5 stacks, Noxian Might activates automatically
  * This damage IGNORES all armor!

========================================
UPDATED FORMULAS (v1.1)
========================================

All formulas have been tested in-game and verified accurate!

Q DECIMATE:
- Level 1: 50 + 100% total AD
- Level 2: 80 + 110% total AD
- Level 3: 110 + 120% total AD
- Level 4: 140 + 130% total AD
- Level 5: 170 + 140% total AD

W CRIPPLING STRIKE:
- Level 1: 140% total AD
- Level 2: 145% total AD
- Level 3: 150% total AD
- Level 4: 155% total AD
- Level 5: 160% total AD

E APPREHEND (Passive):
- Level 1: 20% armor penetration
- Level 2: 25% armor penetration
- Level 3: 30% armor penetration
- Level 4: 35% armor penetration
- Level 5: 40% armor penetration

R NOXIAN GUILLOTINE (at 5 stacks with Might):
- Level 1: 250 + 150% bonus AD
- Level 2: 500 + 150% bonus AD
- Level 3: 750 + 150% bonus AD

========================================
TIPS
========================================

- Orange numbers = Physical damage (reduced by armor)
- Gold numbers = Physical damage with Noxian Might active or true damage with Might
- White numbers = True damage (NOT reduced by armor)

- Noxian Might activates when you have 5 Hemorrhage stacks on an enemy
- E ability passive gives you armor penetration (20-40% depending on rank)
- Damage updates automatically as you change numbers
- Click "Made by mack" at the top right to open GitHub!

- The calculator uses EXACT in-game tested values
- All formulas verified at level 11 with various stat combinations

========================================
EXAMPLE BUILD (TESTED)
========================================

Level 11 Darius with:
- Bonus AD: 60
- Lethality: 18
- Q Level: 5
- W Level: 1
- E Level: 3 (30% armor pen)
- R Level: 2

Against enemy with 100 armor:
- Q Outer (No Might): 266 damage ✓
- Q Outer (With Might): 345 damage ✓
- W (No Might): 154 damage ✓
- W (With Might): 233 damage ✓
- R at 5 stacks: 718 TRUE damage ✓

All values match in-game perfectly!

========================================
TROUBLESHOOTING
========================================

Q: The calculator won't open
A: Make sure you have Windows 10 or 11. Try right-click > "Run as administrator"

Q: I typed a wrong number
A: Just click the field and type the correct number. It auto-validates!

Q: The damage seems too high/low
A: Double-check your enemy's armor value. Remember R ignores armor!

Q: Damage doesn't match in-game
A: Make sure you're comparing at the exact same level, ability ranks, and stats

========================================
ABOUT
========================================

This calculator uses EXACT formulas from in-game testing and the official
League of Legends wiki. All values have been verified to match in-game damage.

Armor penetration order:
1. % Armor Penetration (E passive + items)
2. Flat Penetration (Lethality)
3. Damage reduction from remaining armor

Made with Python and CustomTkinter.
Tested and verified at multiple levels and stat combinations.

========================================
FEEDBACK & ISSUES
========================================

Found a bug? Damage doesn't match in-game?
Visit: https://github.com/mackenney-dev

Please include:
- Your level and ability ranks
- Enemy armor
- What the calculator shows vs what you see in-game

Enjoy calculating your Darius dunks!
