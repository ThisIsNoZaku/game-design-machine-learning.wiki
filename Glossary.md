This document describes the meaning of names and terms in the system.
### Agent
An **Agent** is a decision maker that exists outside of the rules of the game. In a physical game, this is the humans playing the game.

In the learning sysyem, these are an abstraction over the networks being trained and/or [Dummies](#Dummy) 

### Automaton
A rule-driven surrogate for a player.

Because **Automatons** exist _within the rules of the game_, they should be defined using rules and not as [Agents](#Agents).

### Dummy
A **Dummy** (as in "training dummy") is an Agent which makes decisions programmatically, rather than using a learning network.

They are used to set baselines against which learning networks can be compared and trained.

Dummies may also be combined with learning Agents to form hybrids, to customize Agent behavior without requiring further training.

### Entity
An **Entity** is a discrete "thing" that exists within the game- a piece, a card, a character, etc.

Things may or may not be Entities in different circumstances. For example, in a game of Yahtzee, the dice would not be Entities, as each die is interchangeable and all they do is generate random numbers. (In such a scenario, the rules would not even use 'dice', simply generate random numbers instead.) In a game like [The White Castle](https://boardgamegeek.com/boardgame/371942/the-white-castle), however, dice remember the values that they roll and will exist in locations on the board. In this case, the dice themselves would be Entities.

Broadly, an Entity will be something that is stateful in some way.

### Game Instance
A **Game Instance** encapsulates the stateful information needed to execute a game.

### Learning Model
A **Learning Model** contains the learned information about a game, such as property standardization, string vocabularies, embeddings and calculated encoding plan.

The **Learning Model** is versioned to a particular **Game Definition**.

### Game Model
A **Game Model** is a superset of a **Game Definition**. Where a Definition contains the information to execute the game, the Model contains the information to allow Agents to train on it, such as value normalization/standardization, embeddings, etc.

The Model may be frozen or unfrozen. When frozen, the model is immutable, it will not be updated as a result of play. 

### Globals
Any stateful values that are not "attached" to anything else will be stored in the **Globals**. This includes things like turn order, the player whose turn it is, how many turns have passed, etc.

### Zone
A **Zone** is a place where Entities can exist and/or which can contain other **Zones** and/or which are stateful.

For example, the board in chess is a Zone, with each space a subzone of it. In a card game like Magic: The Gathering

Zones _can_ be, but are not required to be, stateful. in a game like [Pandemic](https://boardgamegeek.com/boardgame/30549/pandemic) for example, the locations on the board themselves have state such as the number of cubes there, the presence of a research center.

What constitutes a **Zone** is deliberately very broad. Not only locations on a board, but hands of held cards, discard piles, supplies of limited pieces, etc.