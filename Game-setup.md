[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# Relations

### CreateGame  ->  GameCreated     | MatchMaking   -> GameServer
### JoinGame    ->  GameJoined      | Player        -> GameServer

### CreateGame  :- enum GameScenario 

# Types

## CreateGame

```CreateGame``` is used to instruct the server to setup a new game state.

An example of specific use case is communication inbetween Matchmaking- and Gameserver. 
The former instructs the latter to setup a simulator instance with a new gamestate.

* Scenario: Instructs the server to use a generic set of rules for game setup. Possible values are explained 
by the [enum GameScenario](https://github.com/HearthSim/kettle-design/wiki/Game-setup#gamescenario).

* Players: Defines a list of player data, containing 1 or 2 entries. The player data consists of:
    * PlayerID; and
    * Name: Username of the player; and
    * HeroID: String representation of the hero's card tag; and

    * Cards: The card list contains the tags (string representation) of collectible cards.
        1. The card list is NOT A SET
        2. There is an upper limit of 120 items
        3. The list items are already shuffled, but the simulator SHOULD shuffle them again.

    * RulesOverride: Defines a specific start state for the player overriding the scenario preset:
        * StartMana: The amount of mana the player has at the start of the game.
        The player will start the first turn with this amount of mana +1; and
        * StartHandSize: The amount of cards in hand the player will have at the start of the game.
        this amount excludes the (possible) coin; and
        * StartBordState: The bord state at the player's side at game start.
            * Entities: List of cards automatically played at the start of the game.

```
{
    "type": "kettle:packets/create_game",
    "create_game": 
    {
        /*REQ*/ "scenario" := GameScenario:integer,
        /*REQ*/ "players": 
        [
            {
                /*REQ*/ "ID" := integer,
                /*OPT*/ "name" := string,
                /*REQ*/ "heroID" := string,
                /*REQ*/ "cards": 
                [
                    string, string, ..
                ],
                /*OPT*/ "rules_override":
                {
                    /*OPT*/ "start_mana" := integer,
                    /*OPT*/ "start_hand_size" := integer,
                    /*OPT*/ "start_bord_state":
                    {
                        /*OPT*/ "entities":
                        [
                            string, string, ..
                        ]
                    }
                }
            }
        ],
    }
}
```


## GameCreated

```GameCreated``` is used as response to ```CreateGame``` indicating a new game was successfully started.

Players must use this information to handshake on their own with the gameserver.

* GameID: The identifier of the newly created game, presented as kettle IRI.
The scheme used is always "kettle", container is "games" followed by an UUID value. 
The ENTIRE VALUE is the identifier for the created game; and

* ConnectionInfo: A list of connection details for all players.
The length of this list is equal to the length of the given player details at ```kettle:packets/create_game``` request; and

* GamePassword: For client authentication on the game server. Players must have the correct password to successfully join 
a game on the game server.

```
{
    "type": "kettle:packets/game_created",
    "game_created":
    {
        /*REQ*/ "gameID" := string, // kettle:games/game_uuid
        /*REQ*/ "game_password" := string,
        /*REQ*/ "connection_info":
        [
            {
                /*REQ*/ "ip" := string,
                /*REQ*/ "port" := integer,
            },
        ],
    }
}
```

## JoinGame

```JoinGame``` is used by players who want to connect to a game on a game server.

The player must provide correct information to correctly authenticate himself at the gameserver. The gameserver will check all required values, before linking each player to his respective stream. The player is now connected to a game he's playing himself.

If the playerID does not match with one of the competing player's ID and the password is correct, the player will join as spectator for the given game ID.

```
{
    "type": "kettle:/packets/join_game",
    "join_game":
    {
        /*REQ*/ "playerID":= integer,
        /*REQ*/ "gameID" := string, // kettle:games/game_uuid
        /*REQ*/ "game_password" := string,
    }
}
```

## GameJoined

```GameJoined``` is used as response to ```JoinGame```.

This object type is followed by the ActionStart type object, indicating the start of the game.

* Spectating: The value is true if the player joined the game as a spectator. 
Alternatively this value is false if the player joined his own game.
* Board: Indicates which board design is used for the game. *Defaults to 10*
**TODO: Create enum of all possible boards**
* MaxSecretsPerPlayer: Maximum amount of secrets a player is allowed to bring into play. *Defaults to 5*
* MaxFriendlyMinionsPerPlayer: Maximum amount of friendly minions a player can bring into play. *Defaults to 7*

```
{
    "type": "kettle:/packets/game_joined",
    "game_joined":
    {
        /*REQ*/ "spectating" := bool,
        /*REQ*/ "board" := integer,
        /*REQ*/ "max_secrets_per_player" := integer,
        /*REQ*/ "max_friendly_minions_per_player" := integer,
    }
}
```

# Enums

## GameScenario

```GameScenario``` relates to a predefined ruleset that can be used to setup games. 
The values are written in HEX format and the underlying type is int32.

* The most significant byte indicates the type of match (bitmask: 0xFF000000).
This piece can be tested through direct bitmasking; and
    * PvP
    * PvAI
* The next 2 bytes indicate the scenario, stored at the simulator (bitmask: 0x00FFFF00).
This peace must be integer-wise compared; and    
* The last byte indicates the format of the match (bitmask: 0x000000FF). 
This piece can be tested through direct bitmasking.
    * Wild
    * Standard
    * Tavern brawl


### 0x0

Invalid value, this must not be used by any implementation!

#### 0x01

Indicates Wild format.

#### 0x02

Indicates Standard format.

#### 0x04

Indicates Tavern brawl (WILD).

#### 0x08 - 0x10 - 0x20 - 0x40 - 0x80

Reserved for NEW formats.

### 0x01XXXXXX         

Match between two players.
*Information about 2 players must be given inside the accompanying packet.*

#### 0x01000001         

Wild format, match between 2 players.

#### 0x01000002         

Standard format, match between 2 players.

#### 0x01000004

Tavern brawl, match between 2 players.


### 0x02XXXXXX         

Match between 1 player and 1 simulator provided AI.
*Information about 1 player must be given inside the accompanying packet.*

#### 0x02000001         

Wild format match, between 1 player and 1 **idle** AI.
*The idle AI only ends it's turn.*

#### 0x02000002        

Standard format match, between 1 player and 1 **idle** AI.
*The idle AI only ends it's turn.*

#### 0x020001XX

Match between 1 player versus **Easy Innkeeper** AI.

#### 0x020002XX       

Match between 1 player, any mode, versus **Hard Innkeeper** AI.


### 0xXX0003XX - 0xXXFFFFXX

Scenario's can be uploaded to the simulator server and addressed by the returned ID.

# Other sources

[Homestone's Fireplace communication snippet](https://github.com/HearthSim/HomeStone/blob/feat-playing/HackstoneServer/game/FireplaceProcessWrapper.cs)

[Stove's Kettle communication snippet](https://github.com/HearthSim/Stove/blob/master/pegasus/game/kettle.go)