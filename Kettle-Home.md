[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# The Kettle Protocol

Kettle is a JSON-based protocol used to communicate game state and player inputs for Hearthstone. 
Both entities participating in the communication use the protocol in a request->response style.
It is closely modeled after the real Hearthstone protocol, but does not use Protobufs.

# Structure

The Kettle data is sent in 'Network Byte Order', meaning Big-endian. By default, TCP/IP implementations should convert primitives from 
'Host Byte Order' to 'Network Byte Order' for you.

Every Kettle packet begins with an unsigned int32 which encodes the size of the rest of the packet, in bytes.
What follows is an UTF-8 JSON-encoded array. 
Each element is a dictionary of EXACTLY TWO items:

* A **Type** key, which value contains the name of the packet type;
* A key matching the value of ```Type```. It's value contains the actual packet data, structured according to this wiki.

[Link to Fireplace implementation of the protocol](https://github.com/jleclanche/fireplace/blob/master/kettle/kettle.py)

Textual representation of the ```CreateGame``` packet:
```
255
[{
    "Type": "CreateGame",
    "CreateGame": {
        "Players": 
        [
            {"ID": 1, "Name": "Adys", "HeroID": "HERO_06a", "Cards": ["CS1_001", "CS1_001", "CS1_001", "CS1_001", "CS1_001", "CS1_001", ...]},
            {"ID": 2, "Name": "Citiral", "HeroID": "HERO_01", "Cards": ["CS1_001", "CS1_001", "CS1_001", "CS1_001", "CS1_001", "CS1_001", ...]},
        ],
        "ScenarioID": 2,
    },    
}]
```

# Packet type index (WIP)

The following ```Types``` are defined by the protocol:

* ActionStart (TODO)
* ActionEnd (TODO)
* Choices (TODO)
* CreateGame (TODO)
* EntityChoices (TODO)
* FullEntity (TODO)
* GameEntity (TODO)
* HideEntity (TODO)
* MetaData (TODO)
* Options (TODO)
* Player (TODO)
* ShowEntity (TODO)
* TagChange (TODO)


# Other sources

[Homestone's Fireplace communication snippet](https://github.com/HearthSim/HomeStone/blob/feat-playing/HackstoneServer/game/FireplaceProcessWrapper.cs)

[Stove's Kettle communication snippet](https://github.com/HearthSim/Stove/blob/master/pegasus/game/kettle.go)