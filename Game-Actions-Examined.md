A game action consists of 8 numbers:

* VerbNoun: 150*verb+noun
* Condition: 5 repeats of condition+20*value
* Action12: 150*action1+action2
* Action34: 150*action3+action4

### VerbNoun
This number determines the **Action Type**, and the verb and noun values derived from the VerbNoun number as follows:

`
verb = VerbNoun / 150
`

`
noun = VerbNoun % 150
`
**Action Types**

1. Player driven - verb > 0, text entered by the player triggers an action
1. Game driven - verb == 0, an action occurs following a player action. The noun determines the probabilty of the action occuring - a value of 0 or 100 indicates it will occur every turn, or will occur if noun <  rnd(100).




#### Player Driven
The 


### Unpacking the action

## Verb / Noun


As can be seen from the table of actions on the previous page, actions can have up to two arguments and conditions up to one. The arguments for actions are stored in the condition block - the result of this means that the number of condition arguments present affects the type of actions that can be stored.

