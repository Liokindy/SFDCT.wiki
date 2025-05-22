## COMMANDS

### HOST

`/SERVERMOUSEMODERATORS`, `/SERVERMOUSEMOD`

Toggles if moderators can use the debug-mouse

`/ADDMODCOMMANDS [...]`

Adds commands separated by ` ` to `MODDERATOR_COMMANDS`, it's equivalent to adding them to SFD's `config.ini` file

`/REMOVEMODCOMMANDS [...]`

Removes commands separated by ` ` from `MODDERATOR_COMMANDS`, it's equivalent to removing them from SFD's `config.ini` file

`/CLEARMODCOMMANDS`

Removes all commands from `MODDERATOR_COMMANDS`, it's equivalent to leaving `MODERATOR_COMMANDS` empty in SFD's `config.ini` file. This means moderators can use all default moderator commands.

`/LISTMODCOMMANDS`

Prints a list of what commands are set in `MODDERATOR_COMMANDS` in chat, if it's empty it means moderators can use all default moderator commands.

`/MOUSE`, `/SERVERMOUSE`

Toggles if the debug-mouse function is enabled

### MODERATORS AND HOST

`/GRAVITY [Y]`, `/GRAV [Y]`

`/GRAVITY [X] [Y]`, `/GRAV [X] [Y]`

Controls the gravity of the world, affecting dynamic objects and bots, note that in online/private mode gravity wont affect players due to client-prediction. (You can use `/SERVERMOVEMENT` on users so their fighter is processed by the server and affected by a custom gravity, but will add delay to their movements depending on their ping)

`/DAMAGE [USER] [AMOUNT]`, `/HURT [USER] [AMOUNT]`

Deals a set amount of damage to a fighter, the damage type is other" damage.

`/SERVERMOVEMENT [USER] [STATE]`, `/SVMOV [USER] [STATE]`

Controls the server-movement state of a user independently of the automatic server-movement setting of the server, the state can be `TRUE` (enabled), `FALSE` (disabled) or `NULL` (default, controlled by the server-movement setting)

`/SPECTATE`

By default restricted to moderators only, see `SPECTATORS_ONLY_MODERATORS` setting. Turns the user into a spectator, freeing their gameslot and making them unable to play.

`/JOIN`

By default restricted to moderators only, see `SPECTATORS_ONLY_MODERATORS` setting. Turns the user from a spectator to a regular user if there's an available gameslot.

### PUBLIC

`/VOTEKICK [USER]`

By default vote-kicks are enabled, see `VOTEKICK_ENABLED` setting. Creates a vote to kick a user, when the vote timer ends depending on the vote-count the user will be kicked or not and vote-kicking will be put on a cooldown.

(Note that even if the user is not in the server when the vote-kick timer ends, they will still be added to the server's kick-list.)