#### `!equip <item name>`
- Equip an item from your inventory.
  - Can only equip `equippable` items.
#### `!drop -<item name> -<#: optional>`
- Drop an requested number of item from your inventory.
- If the item you want to drop is currently equipped, then it will be unequipped and dropped.
- If no `#` is given, then it will default to `1`.

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/inventoryImages/drop.png)
#### `!give -<player name> -<item name> -<#: optional>`
- Give an item from your inventory to another player.
- If no `#` is given, then it will default to `1`.

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/inventoryImages/give.png)
#### `!upload <imgur URL>`
- Customize your profile picture by providing an Imgur link.
  - Please note that the links need to end in `.png` or `.gif`.

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/inventoryImages/upload.png)
#### `!add-note -<entry name> -<description>`
- Adds a note to your private journal.
- No two entries can have the same name.
- The journal accepts a maximum of 25 entries, but you *can* delete an entry.
- Example Input: `!add-note -This Is An Entry Name -This is the content of the entry.`
#### `!del-note <entry name>`
- Removes a note from your private journal.
- Example Input: `!del-note -This Is An Entry Name -This is the content of the entry.`
#### `!journal`
- View your journal and all your entries.
  - This is sent as a private DM to you.
- The following image shows the result after running the `!add-note` command.

![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/inventoryImages/journal.png)
#### `!pay <player name> <$>`
- Pay a player a requested amount of money.
- The following image shows the result when trying to pay a player more money than your character has.
![](https://github.com/AdityaHarvi/Dungeon-Master/blob/main/wikiImages/inventoryImages/pay.png)