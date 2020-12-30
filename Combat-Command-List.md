#### `!roll <#: optional>`
- Rolls a requested sized dice.\
  The `#` value can be ignored in which case the bot will roll a `D20`.
- The `#` must be a positive number.
- Valid example inputs:
  - `!roll`
  - `!roll 10`

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/combatImages/rollDice.png)
#### `!attack <name>`
- Performs 2 dice rolls.
  - The first roll uses a D20 and combines it with your player strength value.\
    This value is used to determine if you can overcome your opponents armor rating.
  - The second roll (only used if you overcome the armor rating of the enemy) uses the dice roll from your weapon. This is the damage that you deal to the enemy.
- The following image is simply an example where a player can attack an opponent (in this case attacking themselves)

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/combatImages/attack.png)
#### `!bleed <#>`
- Regenerate `#` mana at the cost of `2 * #` health.
  - Example: Regenerating 5 mana will cost 10 health. So you will need at least 11 health in order to survive the bleed command.
- If you choose to "bleed" for more mana than you need, the bot will correct your amount.

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/combatImages/bleed.png)
#### `!use <item name>`
- If you have the item in your inventory, your character will consume it and gain its properties.
- Characters will not be able to go beyond your maximum amount of health / mana.
- Example command:
  - `!use potion`.\
    If the potion had the property of `+5 Health`, then your character will gain that.
#### `!cast -<spell name> -<target name: optional>`
- Cast a learnt spell on the target (if applicable)
  - Auto reduces the mana from your character
- There are 3 types of spells, `Attack`, `Healing`, and `Misc`.\
  `Misc` spells do not need the `target name` field when casting a spell.
- The following is an image of a player casting a spell on themselves.

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/combatImages/castSpell.png)
#### `!coin`
- Flip a coin!