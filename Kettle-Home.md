[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# The Kettle Protocol

Kettle is a JSON-based protocol used to communicate game state and player inputs for Hearthstone. 
Both entities participating in the communication use the protocol in a request->response style.
It is closely modeled after the real Hearthstone protocol, but does not use Protobufs.
->Protobuffer has the limitation that it doesn't officially compile into javascript.

# Structure

The Kettle data is sent in 'Network Byte Order', meaning Big-endian. By default, TCP/IP implementations should convert primitives from 'Host Byte Order' to 'Network Byte Order' for you.

The content of all strings used as key is lower cased, using "snake_case" for content consisting of multiple words. This is also true for ```Type``` values. The only exception on this rule is the full- and sub string "ID", which is always expressed in UPPERCASE without prefixed underscore.
The content of string used as value are not restricted to any rules.

## Header
Every Kettle packet begins with an unsigned int32 which encodes the version of the protocol and size of the rest of the packet. The version number is not allowed to change once the first kettle message has been transported. The server will respond with an error object if the kettle version is not supported/not the latest definition.

* The 4 most significant bits (bitmask: 0xF0000000) will indicate the version number, where **0x1** indicates ```alpha``` version.

* The next bits (bitmask: 0x0FFFFFFF) represent the size, in bytes, of the data contained by the current packet. This permits 255 megabytes of data within one packet.

## Data
The header is immediately followed by an UTF-8 JSON-encoded array. Unicode is chosen to have complete support for international alphabets.
Each element is an object, containing EXACTLY TWO properties:

* A **Type**. 
It's value contains a valid [IRI] that gives semantic value to the ```Payload``` item. The scheme will always be "kettle", the container "packets", ending with the actual packet type. The format results in a string resembling ```kettle:packets/packet_type```; and
* A **Payload**, named after ```Type```.
The key name is derived from the value of ```Type```, specifically the single component contained by ```kettle:packets```. This name is not allowed to contain one of the [reserved characters of IRI].
It's value contains the actual packet data. The data could be a primitive value, a list of values or a JSON object. 
See [Object Type index](https://github.com/HearthSim/kettle-design/wiki/Kettle-Home/#object-type-index-wip) for more information.

Textual representation of a Kettle packet, containing the [```CreateGame```](https://github.com/HearthSim/kettle-design/wiki/Game-setup#creategame) object:
```
0x0 0xFFFFFFF
[{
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
}]
```

# Object type index (WIP)

The following ```Types``` are defined by the protocol:

* ActionStart (TODO)
* ActionEnd (TODO)
* ChooseEntities (TODO)
* [CreateGame](https://github.com/HearthSim/kettle-design/wiki/Game-setup#creategame)
* EntityChoices (TODO)
* FullEntity (TODO)
* [GameCreated](https://github.com/HearthSim/kettle-design/wiki/Game-setup#gamecreated)
* GameEntity (TODO)
* [GameJoined](https://github.com/HearthSim/kettle-design/wiki/Game-setup#gamejoined)
* GetGameState (TODO)
* HideEntity (TODO)
* [JoinGame](https://github.com/HearthSim/kettle-design/wiki/Game-setup#joingame)
* MetaData (TODO)
* Options (TODO)
* Player (TODO)
* ShowEntity (TODO)
* TagChange (TODO)


# Reference material

[IRI]: https://www.wikiwand.com/en/Internationalized_Resource_Identifier
[reserved characters of IRI]: https://tools.ietf.org/html/rfc3986#section-2.2

[Link to Fireplace implementation of the protocol](https://github.com/jleclanche/fireplace/blob/master/kettle/kettle.py)

[Homestone's Fireplace communication snippet](https://github.com/HearthSim/HomeStone/blob/feat-playing/HackstoneServer/game/FireplaceProcessWrapper.cs)

[Stove's Kettle communication snippet](https://github.com/HearthSim/Stove/blob/master/pegasus/game/kettle.go)