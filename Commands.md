## COMMANDS

All custom commands in SFDCT.

Commands can have multiple valid ways of being written, multiple valid names (separated by `|`), or multiple syntax options.

The `[...]` argument indicates multiple arguments can be used

### HOST

`/[SERVERMOUSEMODERATORS|SERVERMOUSEMOD]` Toggles if moderators can use the debug-mouse

`/[MODCMD|MODCOMMANDS] [ACTION] [...]` It can be used to edit the `MODERATOR_COMMANDS` SFD setting in-game, it's function depends on the first `ACTION` argument

- `/MODCMD [A/ADD] [...]` Will add commands separated by '` `' to `MODERATOR_COMMANDS`
- `/MODCMD [R/REMOVE] [...]` Will remove commands separated by '` `' from `MODERATOR_COMMANDS`
- `/MODCMD [L/LIST]` Will list all commands in `MODERATOR_COMMANDS`
- `/MODCMD [C/CLEAR]` Will clear all commands in `MODERATOR_COMMANDS`
- `/MODCMD [T/TRY] [...]` Will try if moderators can use the commands separated by '` `'

`/[MOUSE|SERVERMOUSE]` Toggles if the debug-mouse function is enabled

### MODERATORS AND HOST

`/[GRAVITY|GRAV] [Y]`, `/[GRAVITY|GRAV] [X] [Y]`

Controls the gravity of the world, affecting dynamic objects and bots, note that in online/private mode gravity wont affect players due to client-prediction. (You can use `/SERVERMOVEMENT` on users so their fighter is processed by the server and affected by a custom gravity, but will add delay to their movements depending on their ping)

`/[DAMAGE|HURT] [USER] [AMOUNT]`

Deals a set amount of damage to a fighter.

`/[SERVERMOVEMENT|SVMOV] [USER] [STATE]`

Controls the server-movement state of a user independently of the automatic server-movement setting of the server, the state can be `TRUE` (enabled), `FALSE` (disabled) or `NULL` (default, controlled by the server-movement setting)

`/SPECTATE`

By default restricted to moderators only, see `SPECTATORS_ONLY_MODERATORS` setting. Turns the user into a spectator, freeing their gameslot and making them unable to play.

`/JOIN`

By default restricted to moderators only, see `SPECTATORS_ONLY_MODERATORS` setting. Turns the user from a spectator to a regular user if there's an available gameslot.

### PUBLIC

`/VOTEKICK [USER]`

By default vote-kicks are enabled, see `VOTEKICK_ENABLED` setting. Creates a vote to kick a user, when the vote timer ends depending on the vote-count the user will be kicked or not and vote-kicking will be put on a cooldown.

(Note that even if the user is not in the server when the vote-kick timer ends, they will still be added to the server's kick-list.)

### CLIENT-SIDED

`/CLEARCHAT`

Clears the chat, it is client sided so the chat will only be empties on your screen, even if you are the server host.