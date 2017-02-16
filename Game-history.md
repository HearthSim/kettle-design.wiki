[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# Relations

### GetGameState    ->  [HistoryBlockBegin .. HistoryBlockEnd]    | Player    -> GameServer


### HistoryFullEntity   :-  Tag
### HistoryShowEntity   :-  Tag
### HistoryChangeEntity :-  Tag
### HistoryCreateGame   :-  Entity, Player
### Player              :-  Entity
### Entity              :-  Tag


# Types

## GetGameState

GetGameState is the first object request from the client to the gameserver after joining a game.

```
{
    "type": "kettle:types/get_game_state",
    "get_game_state": 
    {
        // Empty object
    }
}
```

## HistoryBlockBegin

HistoryBlockBegin indicates the start of a sequence of history objects.
After a certain amount of history objects is read, the sequence MUST be closed by a ```HistoryBlockEnd``` object. 

* NumElements: The amount of history objects following this object. 

```
{
    "type": "kettle:types/history_block_begin",
    "history_block_begin": 
    {
        /*REQ*/ "num_elements" := integer,
    }
}
```

## HistoryBlockEnd

HistoryBlockEnd indicates the end of a sequence of history objects.
This sequence MUST be preceded by a ```HistoryBlockBegin``` object.

```
{
    "type": "kettle:types/history_block_end",
    "history_block_end": 
    {
        // Empty object
    }
}
```

## HistoryFullEntity - HistoryShowEntity - HistoryChangeEntity

HistoryFullEntity represents an entity, a card that is currently on the board.
The state of the entity consists of the default state for that entity, combined with all tags set on this object.

*These object types are 'structural equivalent' to each other.*

* EntityID: Identifier of the card, relative to the starting point of the game. 
Practically this is the value of a monotone clock at the moment the card was visible to one or both players; and

* Name: The string representation of the TAG of the entity, if known. 
A hidden entity has an empty value for Name; and

* Tags: List of properties dynamically changed during the game.
See ```Tag``` for more information.

```
{
    "type": "kettle:types/history_full_entity",
    "history_full_entity": 
    {
        /*REQ*/ "entityID" := string, // kettle:entities/entity_id
        /*REQ*/ "name" := string,
        /*REQ*/ "tags" := 
                [
                    Tag:object, Tag:object, ..
                ]
    }
}
```

## HistoryHideEntity

HistoryHideEntity hides the specified entity into the set zone.

* EntityID: Identifier of the card, relative to the starting point of the game; and
* Zone: Indicates which zone the entity will be moved into. 
**TODO: Create enum of all possible zones**

```
{
    "type": "kettle:types/history_hide_entity",
    "history_hide_entity": 
    {
        /*REQ*/ "entityID" := string, // kettle:entities/entity_id
        /*REQ*/ "zone" := integer,
    }
}
```

## HistoryTagChange

HistoryTagChange changes 1 tag value for 1 specific entity.

* EntityID: Identifier of the card, relative to the starting point of the game; and
* Tag: Indicates which specific tag is changed; and
**TODO: Create enum of all possible tags**
* Value: The numeric value assigned to the selected ```Tag```.

```
{
    "type": "kettle:types/history_tag_change",
    "history_tag_change": 
    {
        /*REQ*/ "entityID" := string, // kettle:entities/entity_id
        /*REQ*/ "tag" := integer,
        /*REQ*/ "value" := integer,
    }
}
```

## HistoryCreateGame

HistoryCreateGame represents the point in time when the game was created, including details about players.
**Be aware that 'the game itself' is also an entity!**

* GameEntity: Information about the game, represented as an entity.
See ```Entity``` for more information.

* Players: List of all players, also entities, that were installed in the game after game creation.
See ```Player``` for more information.

```
{
    "type": "kettle:types/history_create_game",
    "history_create_game": 
    {
        /*REQ*/ "game_entityID" := Entity:object,
        /*REQ*/ "players" := Player:object,
    }
}
```

## HistoryPowerStart

** TODO **

```
{
    "type": "kettle:types/history_power_start",
    "history_power_start": 
    {
        //
    }
}
```

## HistoryPowerEnd

** TODO **

```
{
    "type": "kettle:types/history_power_end",
    "history_power_end": 
    {
        //
    }
}
```

## HistoryMetaData

** TODO **

```
{
    "type": "kettle:types/history_meta_data",
    "history_meta_data": 
    {
        //
    }
}
```

## Tag

Tag represents a property of a certain entity. It's a key-value object.
All tags for a certain entity together represent the state of that entity.

* Name: The numeric value of the tag to identify it, see [All known tags from the HearthStone client](https://github.com/HearthSim/python-hearthstone/blob/master/hearthstone/enums.py); and
* Value: The numeric value for the chosen ```Name```.

```
{
    "type": "kettle:types/tag",
    "tag": 
    {
        /*REQ*/ "name" := integer,
        /*REQ*/ "value" := integer,
    }
}
```

## Entity

Entity is a representation of any subject that has a state in the game. 
The game itself is an entity, the hero's and each card are entities.
```Entity``` is similar to ```HistoryFullEntity```.

* EntityID: Identifier of the card, relative to the starting point of the game; and
* Tags: List of properties defining the state of the entity.
See ```Tag``` for more information.

```
{
    "type": "kettle:types/entity",
    "entity": 
    {
        /*REQ*/ "entityID" := string, // kettle:entities/entity_id
        /*REQ*/ "tags" := 
                [
                    Tag:object, Tag:object, ..
                ]
    }
}
```

## Player

Player holds information about the players participating in the game.

* PlayerID: Identifier of the player, relative to the starting point of the game.
In practice, this is the index position of the player when creating the game; and
* GameAccountID: The identification data of the player as he's known by the database; and
* CardBack: The numeric value of the card back used by this player; and **TODO: Create enum for all possible cardbacks**
* Entity: The entity representation of this player.

```
{
    "type": "kettle:types/player",
    "player": 
    {
        /*REQ*/ "playerID" := integer, // 0 or 1 for 2 players
        /*REQ*/ "game_accountID" := string, // kettle:players/player_id
        /*REQ*/ "card_back" := integer,
        /*REQ*/ "entity" := Entity:object,
    }
}
```

# Other sources

[All known tags from the HearthStone client](https://github.com/HearthSim/python-hearthstone/blob/master/hearthstone/enums.py)

[Homestone's Fireplace communication snippet](https://github.com/HearthSim/HomeStone/blob/feat-playing/HackstoneServer/game/FireplaceProcessWrapper.cs)

[Stove's Kettle communication snippet](https://github.com/HearthSim/Stove/blob/master/pegasus/game/kettle.go)
