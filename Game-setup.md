[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# Relations

### CreateGame  ->  GameCreated
### JoinGame    ->  GameJoined


# Types

## CreateGame

```CreateGame``` is used to instruct the server to setup a new game state.

An example of specific use case is communication inbetween Matchmaking- and Gameserver. 
The former instructs the latter to setup a simulator instance with a new gamestate.

* Scenario: Instructs the server to use a specified set of rules for game setup. Possible values are explained 
by the [enum GameScenario](https://github.com/HearthSim/kettle-design/wiki/Game-setup#gamescenario).

* Players: Defines a list of player data, containing 1 or 2 entries. The player data consists of deck-, hero- and playerID information.
The card list contains the tags (string representation) of collectible cards.
The card list is NOT A SET, with an upper limit of 120 items. The list items are already shuffled, but the simulator SHOULD shuffle them again.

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
                ]
            }
        ],
    }
}
```


## GameCreated

```GameCreated``` is used as response to ```CreateGame``` indicating a new game was successfully started.

Players must use this information to handshake on their own with the gameserver.

* GameID: The identifier of the newly created game, presented as kettle IRI.
The scheme used is always "kettle", container is "games" followed by a UUID value. The ENTIRE VALUE is the identifier for the created game.
* ConnectionInfo: The IP address and port combination of the game server.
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

**TODO**

## GameJoined

```GameJoined``` is used as response to ```JoinGame```.

**TODO**



# Enums

## GameScenario

```GameScenario``` relates to a predefined ruleset that can be used to setup games. 
The values are written in HEX format.


### 0

Invalid value, this must not be used by any implementation!

### 0x100         

Wild format match, between two players. 
*Information about 2 players must be given inside the accompanying packet.*

### 0x101         

Standard format match, between two players.
*Information about 2 players must be given inside the accompanying packet.*

### 0x102 - 0x1FF 

Reserved space for custom scenario's between 2 players.

### 0x200         

Wild format match, between 1 player and 1 **idle** AI.
*Information about 1 player must be given inside the accompanying packet.*

### 0x201         

Standard format match, between 1 player and 1 **idle** AI.
*Information about 1 player must be given inside the accompanying packet.*

### 0x202 - 0x2FF 

Reserved space for custom scenario's between 1 player 1 **custom** AI.

### 0x300        

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Druid**.

### 0x301         

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Hunter**.

### 0x302        

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Mage**.

### 0x303       

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Paladin**.

### 0x304        

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Priest**.

### 0x305       

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Rogue**.

### 0x306        

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Shaman**.

### 0x307        

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Warlock**.

### 0x308         

Match between 1 player, any mode, versus **Easy Innkeeper** AI. The AI deck will be **starter Warrior**.

### **TODO**

**Fix values for Hard Innkeeper and adventures!**


# Other sources

[Homestone's Fireplace communication snippet](https://github.com/HearthSim/HomeStone/blob/feat-playing/HackstoneServer/game/FireplaceProcessWrapper.cs)

[Stove's Kettle communication snippet](https://github.com/HearthSim/Stove/blob/master/pegasus/game/kettle.go)