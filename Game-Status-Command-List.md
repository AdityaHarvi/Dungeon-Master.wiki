#### `!create -<campaign name> -<campaign description>`
- Creates a UI allowing players to sign up to join the game.
- Once the players have joined, the host can click the :+1: reaction to start the game.
- A new category will be created as well as the player & host text channels.
  - Example: If the campaign name was `test`, then the following will be created:
    - `test_campaign` category
    - `test_host_chanel` text channel
    - `test_player_channel` player channel
    - Permissions will be set to be private allowing only the players and host to view the information.
#### `!pause-game <campaign name>`
- Pauses the game preventing any players from typing into the channels.
- Allows all members in the server to view the campaign (view only)
#### `!end-game <campaign name>`
- Creates a UI allowing the host to either fully delete the game (all channels + database information will be wiped), or they can archive the game (channels + database information will be preserved).
#### `!play-game <campaign name>`
- Sets the campaign to be the currently active game. This command can only be used if there is no other active game.