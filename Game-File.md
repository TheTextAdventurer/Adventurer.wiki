The game files, also known as DAT files, used by the [Adventurer application](https://github.com/TheTextAdventurer/Adventurer) are in the **Scott Free**, which consists of data arranged into groups that define various items used in the game.

The data is stored as either a number or string, and can separated by a space or carriage return. A string is any characters (except inverted commas) enclosed by inverted commas, and a number is just that.

For example, the following is a definition for an item and consists of a string and number

> "Evil smelling mud/MUD/"  1


It consists of the following groups:

1. **Header** - 12 lines that define the numbers of items 2 - 7, and other required game variables.
1. **Actions** - these cause things to happen in the game based on user input, probability or the completion of a turn. A single action is composed on 8 numbers.
1. **Words** - the verbs and nouns recognised by the game.
1. **Rooms** - the rooms in the game. Each room composed of 7 lines, six numbers that specify the room exits (north, south, east, west, up and down) and a string for the room description.
1. **Messages** - strings that represent messages displayed to the player by the game.
1. **Items** - things that the player can interact with, a string describing the item and a number being the room it starts in. One line per item.
1. **Action comments** - strings that represents comments for the actions above, one line per action.
1. **Footer** - three numbers that specify game information.

## Group locations
The locations of items 2 - 8 are dependant upon the values specified in the header

1. **Actions** - begins on line 13 and end at line 8 * the header value for number of actions.
1. **Words** - begins at Actions end + 1, and end at Actions end + 1 + the header value for number of actions * 2.
1. **Rooms** - begins at Words end + 1, and end at Words end + 1 + the header value for number of rooms.
1. **Messages** - begins at Rooms end + 1, and end at Rooms end + 1 + the header value for number of Messages.
1. **Items** - begins at Messages end + 1, and end at Messages end + 1 + the header value for number of Items.
1. **Action comments** - begins at Items end + 1, and end at Items end + 1 + the header value for number of Actions.
1. **Footer** - begins at Action Comments end + 1.

## Game Files in more information

The [Adventurer application](https://github.com/TheTextAdventurer/Adventurer) offers three command line switches that convert the game file into different formats that can be helpful in understanding the data format.

The command

> Adventurer.exe -fadv01.dat

Will convert the file adv01.dat into a commented XML file.

The command

> Adventurer.exe -radv01.dat

Will convert the file adv01.dat into a uncommented XML file.

The command

> Adventurer.exe -cadv01.dat

Will add multiline comments to the file adv01.dat.