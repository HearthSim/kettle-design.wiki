[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# Relations

### CreateGame  ->  GameCreated
### JoinGame    ->  GameJoined


# Types

## CreateGame

```CreateGame``` is used to instruct the server to setup a new game state.

An example of specific use case is communication inbetween Matchmaking- and Gameserver. 
The former instructs the latter to setup a simulator instance with a new gamestate.

* Players: Defines deck-, hero- and identifier information about 1 or 2 players participating in the game.
* Scenario: Instructs the server to use a specified set of rules for game setup. The valid values are explained 
by the enum ```GameScenario```.

```
{
    "Type": "CreateGame",
    "CreateGame": 
    {
        "Players": 
        [
            {
                "ID" := uint32,
                "Name" := string,
                "HeroID" := string,
                "Cards": 
                [
                    string, string, ..
                ]
            }
        ],
        "Scenario" := GameScenario:uint32,
    }
}
```


## GameCreated

```GameCreated``` is used as response to ```CreateGame``` indicating a new game was successfully started.

* GameID: The identifier for the newly created game.
* ConnectionInfo: The IP address and port combination of the game server. Players must use this information to handshake
on their own with the gameserver.
* GamePassword: For client authentication on the game server. Players must have the correct password to succesfully join 
a game on the game server.

```
{
    "Type": "GameCreated",
    "GameCreated":
    {
        "GameID" := uint32,
        "ConnectionInfo":
        [
            {
                "IP" := string,
                "Port" := uint32,
            },
        ],
        "GamePassword" := string,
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
The values are written in HEX, with decimal representation next to it.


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