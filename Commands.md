Here you can see all commands explained. You can see the arguments which are possible or needed for every command. Italic arguments (parameters) are optional. Any other argument (parameter) needs to be set!

Index

/bw help
/bw addgame
/bw removegame
/bw setspawner
/bw addteam
/bw save
/bw setregion
/bw join
/bw setspawn
/bw setlobby
/bw settarget
/bw leave
/bw reload
/bw list
/bw regionname
/bw removeteam
/bw clearspawner
/bw gametime
/bw stats
/bw start
/bw setminplayers
/bw setbuilder
/bw setgameblock
/bw setautobalance
/bw kick
/bw help {page}

This command displays information about every command of the plugin. OPs (administrators) or players with permission bw.setup getting administration commands displaying, too. Any other players will see any command with permission bw.base.

Permission bw.base

Arguments

page numeric optional: Add the page as an argument to switch the page

/bw addgame {name} {minplayers}

With this command you can create a new bedwars game.

Permission bw.setup

Arguments

name text: This argument specifies the name of the game which will be used in any other game-related commands.
minplayers numeric: Specifies the min player amount, which has to be in the lobby to start the game. This value will be used only if config lobbycountdown-rule is set to 1

/bw removegame {game}

This comamnd will unload a specific game and delete everything which is stored about that game.

Permission bw.setup

Arguments

game text: The game which will be removed/deleted.

/bw setspawner {game} {type}

Allows adminstrators or players with permission bw.setup to add spawners for ressources.

Permission bw.setup

Arguments

game text: The game in which the ressource spawners will be added.
type text: The ressource spawner type. The types can be set in the config.yml. Every key in the configuration ressources are representing a ressource spawner type.

/bw addteam {game} {name} {color} {players}

Adds a team to the game.

Permission bw.setup

Arguments

game text: The game of the team.
name text: The team name which will be displayed in Scoreboard and the team selection.
color teamcolor: The team color. Which team colors are available you can see on the Teamcolor wiki page. The color is case-insensitive.
players numeric: The amount of players the team have space for.

/bw save {game}

Saves a games. This command is needed for every game change! If you change a game setting (add a team, region-name ...) you have to execute this command.

Permission bw.setup

Arguments

game text: The game which should be saved.

/bw setregion {game} {id}

Executing this command sets a region corner. 2 corners (loc1 and loc2) are needed to save/set a region. To set a region you have to fly to the right-upper corner of the game region and set loc1. After that you have to fly to the left bottom corner and set the game region loc2 with this command.

Permission bw.setup

Arguments

game text: The game which will be played on that region.
id enum(loc1;loc2): Either "loc1" or "loc2".

/bw join {game}

When execute this command, you (the current player) will join the given game. If game is running and spectation is disabled, you can't join. Otherwise you will join as a spectator (when game is running) or join the lobby (game is waiting).

Permission bw.base

Arguments

game text: The joining game

/bw setspawn {game} {team}

Sets the spawn (location and direction) of a given team in a given game.

Permission bw.setup

Arguments

game text: The game where the spawn will be added.
team text: The teamname (not the color) for which the spawn will be set.

/bw setlobby {game}

Sets the lobby location of a given game. The lobby has to be on a other world than the game! The current location where you (the executing player) is standing.

Permission bw.setup

Arguments

game text: The game which gets the lobby set.

/bw settarget {game} {team}

This command allows to set the target-block for team. This is needed for every team. To set a target you have to stand on or target a block which is the type of the configured block-type.

Permission bw.setup

Arguments

game text: The game of the team which gets the target set.
team text: The team which gets the target set.

/bw leave

Leaves the current game

Permission bw.base

Arguments

No arguments

/bw reload {type}

This command reloads the configuration and locale files. When you delete the config/locale file(s) they will be regenerated with the defaults of the current plugin version. When using a parameter you can choose what should be reloaded. See the arguments to find out what parameters you are able to use. Careful: When using games parameter or no parameter, all games will be unloaded and all players will be kicked out of the games.

Since the shop was excluded into an extra file, you can use shop as parameter to reload the shop instead of config

Permission bw.setup

Arguments

type enum optional: games;shop;config;locale;all

/bw list

Executing this command displays every game which are available. Players with bw.setup permission will get displayed the stopped games, too. Without that permission the player will get displayed only games which are waiting or running.

Permission bw.base

Arguments

No arguments

/bw regionname {game}

This command sets the regionname which will be displayed on the signs for the specific game.

Permission bw.setup

Arguments

game text: The game which gets the regionname set.

/bw removeteam {game} {team}

This command will remove a team. This is not executable when game is currently running or waiting (must be stopped). It'll remove the team with every configuration (spawn-point, bed ...)

Permission bw.setup

Arguments

game text: The game of the team which will be removed.
team text: The team which will be removed.

/bw clearspawner {game}

This command removes every spawner in the given game. This allows to set all spawners again without recreating the whole game again.

Permission bw.setup

Arguments

game text: The game where every ressource spawner will be deleted/removed.

/bw gametime {game} {time}

This allows to set the time in which the game will be played.

Permission bw.setup

Arguments

game text: The game for which the time will be changed.
time numeric/text: Has to be "day", "night or a numeric value between 0 and 23000. For more information which is perfect time for your game you can find on the minecraft wiki page.

/bw stats {player}

Allows you to show your current bedwars stats. If the player got the bw.otherstats permission or is OP, he can display others stats with the player argument (parameter).

Permission bw.base

Arguments

player text optional: (only for permission bw.otherstats or ops) The player for which the stats will be displayed.

/bw start {game}

It runs the game. This doesn't mean, that the game starts, but the game state will be change from stopped to waiting (lobby mode).

Permission bw.setup

Arguments

game text: The game which will start.

/bw setminplayers {game} {minplayers}

This command will change the minplayers of the game. When lobbycountdown-rule is set to 1 the minplayers will be used to start the countdown when the given amount of players has reached.

Permission bw.setup

Arguments

game text: The game which minplayers will be changed.
minplayers numeric: The amount of min players which have to be in lobby.

/bw setbuilder {game} {name}

This command will set the builder name of the map. This is relevant only in 1.8 or higher, because it will display only in the title when game starts.

Permission bw.setup

Arguments

game text: The game which builder will be changed.
name numeric: The name of the builder with possible color codes (&)

/bw setgameblock {game} {blocktype}

This command will change the target/respawn block of the given game. There won't be beds to destroy anymore, but {blocktype} blocks. The target of the teams are now to destroy these blocks, not beds anymore.

Permission bw.setup

Arguments

game text: The game which builder will be changed.
blocktype numeric/text: The name or id of the block type.

/bw setautobalance {game} {value}

This command will set the autobalance for the given game. When autobalance is enabled players can't select a team. The system will autobalance the players to the teams.

Permission bw.setup

Arguments

game text: The game which should get autobalance on/off value boolean: You can write "on,true,1" to turn on and "off,false,0" to turn off.

/bw kick {player}

Kicks a given player from the current game. Only possible when in the same game as the player.

Permission bw.kick

Arguments

player text: The player which should get kicked.