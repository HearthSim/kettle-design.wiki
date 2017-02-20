[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# Relations

* [Entity](#entity) := [Tag](#tag)
* [Player](#player) := [Entity](#entity)

## Tag

```kettle:types/tag``` object holds a property of a certain entity. It's a key-value object.
All tags for a certain entity together represent the state of that entity.

* Name: The numeric value of the tag to identify it, 
see [All known tags from the HearthStone client](https://github.com/HearthSim/python-hearthstone/blob/master/hearthstone/enums.py); and
* Value: The numeric value for the dereferenced ```Name``` property.

```javascript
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

```kettle:types/entity``` is an object representing the state of a stateful something in the game. 
The game itself is an entity, the hero's and each card are entities.

* EntityID: Identifier of the entity; and
* Tags: List of properties defining the state of the entity.

```javascript
{
    "type": "kettle:types/entity",
    "entity": 
    {
        /*REQ*/ "entityID" := kettle:games/[game_id]/entities/[entity_id],
        /*REQ*/ "tags" := 
                [
                    kettle:types/tag,
                    kettle:types/tag,
                     ..
                ]
    }
}
```

## Player

```kettle:types/player``` holds information about players participating in the game.
A ```kettle:types/player``` object is the bridging type between 
```kettle:games/[game_id]/entities/[entity_id]``` (inside the game) with the game account (outside of the game).

* PlayerID: Identifier of the player; and
* GameAccountID: The identifier of the game account related to the ```PlayerID``` property; and
* CardBack: The numeric value of the cardback used by this player; and **TODO: Create enum for all possible cardbacks**
* Entity: The entity object of this player.

```javascript
{
    "type": "kettle:types/player",
    "player": 
    {
        /*REQ*/ "playerID" := kettle:games/[game_id]/players/[player_id], // 1 or 2 (for 2 player games)
        /*REQ*/ "game_accountID" := kettle:accounts/[account_id],
        /*REQ*/ "card_back" := integer,
        /*REQ*/ "entity" := kettle:types/entity,
    }
}
```