#### `!init`
- Rolls a `D20` for every surviving player + enemy and sorts the rolls from highest to lowest.
#### `!give-money <player name> <$>`
- Generate money and give a player the requested amount.
#### `!take-money <player name> <$>`
- Take away money from the player.
#### `!make-item -<item name> -<description> -<imgur link: optional>`
- Generates a UI allowing for the creation of an item.
- The imgur image is shown when performing the `!item <item name>`, but it if no link is provided, then no image will be shown.
#### `!del-item <item name>`
- Deletes an item from the database.
  - If any player currently has that item in their inventory, then it will be removed.
#### `!make-spell -<spell name> -<description> -<imgur link: optional>`
- Generates a UI allowing for the creation of a spell.
- The imgur image is shown when performing the `!item <item name>`, but it if no link is provided, then no image will be shown.
#### `!del-spell <spell name>`
- Delete a spell from the database.
  - If any player currently has that item in their inventory, then it will be removed.
#### `!shop -<shop name> -<item name> -<$> -<item name> -<$>...`
- Create a shop! This command allows up to 9 items to be sold in a single shop.
- Items must be created with the `!make-item` command before being able to be sold on the shop.
#### `!del-shop <shop name>`
- Delete a shop from the database preventing it from being unlocked.
#### `!unlock <shop name>`
- Allow players to buy items from the store.
- The shop can be closed by the host by clicking on the trash-bin reaction from the newly created embed.
#### `!make-bot -<bot name> -<health amount> -<strength amount> -<armor amount> -<weapon dice size> -<bonus healing power> -<bonus spell damage>`
- Create a bot! Usually used when wanting to create an enemy that your players can battle.
#### `!del-bot <bot name>`
- Delete a bot from the database.
#### `!give-spell -<player name> -<spell name>`
- Give a spell to the requested player.
#### `!take-spell -<player name> -<spell name>`
- Remove a spell from the requested player.
#### `!give-item -<player name> -<item name> -<#: optional>`
- Give an item to the requested player.
- The `#` input is optional and defaults to 1 if nothing is given.
#### `!take-item -<player name> -<item name> -<#: optional>`
- Remove the requested number of items from the player.
- The `#` input is optional and defaults to 1 if nothing is given.
#### `!purge <#>`
- Deletes a requested number of commands from the channel.
#### `!inc -<player name> -<health/mana/strength> -<#>`
- Increase the health or mana or strength of the player by a requested amount.
#### `!dec -<player name> -<health/mana/strength> -<#>`
- Decrease the health or mana or strength of the player by a requested amount.
#### `!set-max -<player name> -<health/mana> -<#>`
- Set the max health or mana for the player.
#### `!view-info <player name>`
- View's the inventory of a player.
#### `!a-attack -<player name to control> -<player name to attack>`
- Control a player and attack on their behalf.
#### `!a-equip -<player name to control> -<item to equip>`
- Control a player and equip an item from their inventory.
#### `!a-cast -<player name to control> -<spell name> -<target name: optional>`
- Control a player and cast a spell on their behalf.