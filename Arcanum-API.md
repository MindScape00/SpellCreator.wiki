# ArcVars
ArcVars are a system to store data between ArcSpells & scripts in a clean, easily accessible way. There are two types of ArcVars...

## Personal
Personal ArcVars are stored for the current session only, and are stored directly by the value name provided. These are primarily for storing the "state" of a spell, I.e., a toggle. 

#### Syntax
Set a Value:
`ARC:SET(name, value)`

Get / Retrieve a Value:
`ARC:GET(name)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| name | string | the name of the value, for retrieving or changing it later |
| value | string/any | the value |

#### Example
`ARC:SET("torchEnabled", "yes")`

`if ARC:GET("torchEnabled") == "yes" then ARC:CAST("disable disableTorch") else ARC:CAST("enableTorch") end`

## Phase
Phase ArcVars are saved FOR THAT PLAYER ONLY, in the current phase. They are not saved to everyone in the phase. Data saved into Phase ArcVars are saved between sessions. 

This system is designed for saving data for a specific player in the current phase, I.e., phase quest progress.

#### Syntax
Set a Value:
`ARC.PHASE:SET(name, value)`

Get / Retrieve a Value:
`ARC.PHASE:GET(name)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| name | string | the name of the value, for retrieving or changing it later |
| value | string/any | the value |

#### Example
`ARC.PHASE:SET("MyCoolQuestStage", "1")`

`ARC.PHASE:GET("MyCoolQuestStage")`


# Utilities

### Toggle Aura
Toggles an Aura, based on Spell ID, On or Off, depending if you had the aura already applied or not.

#### Syntax
`ARC:TOGAURA(id)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| Spell ID | integer | The Spell ID to Apply or Remove |

#### Example
`ARC:TOGAURA(310785)`

***

### Server Command
Executes a server command (aka dot '.' commands). The dot is not required, but can be supplied if you want. This is a short-hand utility/wrapper to make processing commands quicker & easier, without needing to call SendChatMessage directly and supply the chat channel, etc.

#### Syntax
`ARC:CMD(command)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| Command | string | The command you would like to execute |

#### Example
`ARC:CMD("cheat fly")`

***

### Copy Text
Opens a Dialog Pop-Up with the text to copy from an editbox. Does not use your chatbox, meaning it won't accidentally delete or conflict with anything you may be typing also.

#### Syntax
`ARC:COPY(text)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| Text | string | The text you would like to show to copy |

#### Example
`ARC:COPY("http://epsilonwow.net")`

***

### Cast ArcSpell
Casts an ArcSpell by it's CommID.

#### Syntax
`ARC:CAST(commID)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| commID | string | The commID of the ArcSpell you wish to cast |

#### Example
`ARC:CAST("MyCoolSpell")`

***

### Stop Casting ArcSpell
Stops casting an ArcSpell by it's CommID. Does not differentiate from personal & phase spells, and will stop any running spell with that CommID.

#### Syntax
`ARC:STOP(commID)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| commID | string | The commID of the ArcSpell you wish to stop |

#### Example
`ARC:STOP("MyCoolSpell")`

***

### Stop All ArcSpells
Stops casting all currently running ArcSpells. Does not differentiate from personal & phase spells, and will stop both.

#### Syntax
`ARC:STOPSPELLS()`

#### Example
`ARC:STOPSPELLS()`

***

### Get Random Argument
Takes a list of arguments and returns a random one.

#### Syntax
`ARC:RAND(arg1, arg2, ...)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| arg# | any | Any value that should be an option to return |

#### Example
`print("I really like", ARC:RAND("Apples", "Bananas", "Oranges"))`

***

### Get Random Weighted Argument
Takes a pool of random, weighted arguments, and returns one randomly, based on the weighting. Total chance is a divisor of the total number of the weighting.

#### Syntax
`ARC:RANDW(argPool)`

`ARC:RANDW({ {arg1_weight, arg1_val}, {arg2_weight, arg2_val}, … })`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| Arg Pool | table/array | An array style table containing the Args and their weights as sub-arrays. |

#### ArgPool Structure
Each ArgPool Item should contain another table with the number for weighting at position 1, and the return value at position 2. 
> `{weight, returnVal}`

#### Example
`print("My favorite fruit is", ARC:RANDW({{1,"Apple"},{5,"Banana"},{1,"Cherry"}}))`
> Here, there's a 1 in 7 chance to get Apple, 5 in 7 chance for Banana, and 1 in 7 chance for Cherry. 7 comes from the addition of 1, 5, and 1.
