[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# Relations

* UserUI  ->  [No response] | Gameserver   -> Player
* UserUI  ->  [No response] | Player       -> GameServer

# Types

## UserUI

```kettle:types/user_ui``` objects are used to communicate interactions of players with the game. 

There are only two types of interaction. Each object can only represent 1 of the two types!
Both Player and GameServer are allowed to send these objects freely, but should restrain from flooding the connection
with these updates.

* Emote: The ID of an emote; **TODO: replace with emote enum**
* PlayerID: The ID of the player;
* MouseInfo: Contains information about the player's mouse cursor.
    * ArrowOrigin: Entity used to draw an action arrow starting from it;
    * HeldCard: EntityID of the card that's about to be put into play;
    * HoverCard: EntityID of the card underneath the player's cursor;
    * x: X coordinate of the mouse cursor;
    * y: Y coordinate of the mouse cursor. These coordinates are unused.

```javascript
{
    "type": "kettle:types/user_ui",
    "user_ui": 
    {
        /*REQ*/ "playerID" := kettle:games/[game_id]/players/[player_id]
        /*OPT*/ "emote" := integer,
        /*OPT*/ "mouse_info":
                {
                    /*OPT*/ "arrow_origin" := kettle:games/[game_id]/entities/[entity_id]
                    /*OPT*/ "held_card" := kettle:games/[game_id]/entities/[entity_id]
                    /*OPT*/ "hover_card" := kettle:games/[game_id]/entities/[entity_id]
                    /*OPT*/ "x" := integer,
                    /*OPT*/ "y" := integer, 
                }
    }
}
```

# Other sources

[Homestone's Fireplace communication snippet](https://github.com/HearthSim/HomeStone/blob/feat-playing/HackstoneServer/game/FireplaceProcessWrapper.cs)

[Stove's Kettle communication snippet](https://github.com/HearthSim/Stove/blob/master/pegasus/game/kettle.go)