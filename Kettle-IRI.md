[Kettle page on hearthsim.net](https://hearthsim.info/kettle/)

# The Kettle IRI

An IRI is the international equivalent to URI, which is used to IDENTIFY things. 
URI's cannot identify 2 things at the same time, there must be a 1-on-1 mapping in the URI->thing direction!

These identifiers must not be seen as a dictionary key, but rather as a flat value.
*It's not the purpose of URI to point to the LOCATION of things, that's URL.*

The Kettle IRI is defined as:

```scheme:authority/path```

The scheme is always the string ```kettle```.

The authority element is only used in the context of actuals games.

The path can be split up into components by exploding on the forward slash character ```/```.
All components of the IRI are lowercased, using snake_case if multiple words are needed.

## Definitions

### Types

Types is the parent of all protocol objects that are used to transport information. 
To construct the identifier of 1 element of this container, the first part of the path must equal to ```types```.

eg: ```kettle:types/create_game``` is the identifier of the [CreateGame object](https://github.com/HearthSim/kettle-design/wiki/Game-setup#creategame).

* Minimal value: N/A
* Maximum value: N/A
* Underlying type: **object**
* Empty: N/A

### Accounts

Accounts is the parent of all game accounts that are known and future known by the game database.
To construct the identifier of 1 game account, the first part of the path must equal ```account```.

eg: ```kettle:account/1465140039``` is the identifier of the 1 account with ```1465140039``` as ID-property.

* Minimal value: 1
* Maximum value: unbound
* Underlying type: **string**
* Empty: N/O

### Cards

Cards is the parent of all cards from the game. Known and future known. They are known by the game database 
and simulators. To construct the identifier of 1 card, the first part of the path must equal ```cards```.

eg: ```kettle:cards/CS2_196``` is the identifier of the 1 card whith ```CS2_196``` as CardID-property.

* Minimal value: N/A
* Maximum value: N/A
* Underlying type: **string**
* Empty: YES

### Games

Games is the parent of all games ever played, being played and played in the future.
To construct the identifier of 1 game, the first part of the path must equal ```games```.

eg: ```kettle:games/452155414214``` is the identifier of the 1 game with ´´´452155414214``` as GameID-property.

* Minimal value: 1
* Maximum value: unbound
* Underlying type: **string**
* Empty: NO

### Entities

Entities are all objects that have state within the game. Each game in itself is an entity, so is each hero, heropower and cards.
Entity ID's are the way to identify them when the ACTUAL NAME of the entity is hidden. 
These ID's are set by a monotone counter when the corresponding entity is created while the game is created by the simulator.
All existing entities have matching EntityID's over all perspectives of players. (Entity 1 is the same entity for both players)

To construct the identifier of 1 entity, the procedure is to build upon the URI for games.

eg: ```kettle:games/1/entities/250``` is the identifier of the 1 entity with ```250``` as EntityID-property from
the 1 game that has ```1``` as GameID-property.

* Minimal value: 1
* Maximum value: unbound
* Underlying type: **int32**
* Empty: N/A

### Players

Players is the parent of all participants in a game. A player is the owner of a deck of cards and is represented in the game
by a hero (card). Normally there are maximum 2 players within each game.

To construct the identifier of 1 player, the procedure is to build upon the URI for games.

eg: ```kettle:games/1/players/1``` is the identifier of the 1 player with ```1``` as PlayerID-property from
the 1 game that has ```1``` as GameID-property.

* Minimal value: 1
* Maximum value: 2
* Underlying type: **int32**
* Empty: N/A

## Usage

Each IRI definition describes it's own underlying type and practical values.
If an IRI is used within the protocol definition, it's underlying type is assumed with respect to the practical values!

If an IRI is enclosed within double quotes (""), the literal string representation of the URI is assumed.
