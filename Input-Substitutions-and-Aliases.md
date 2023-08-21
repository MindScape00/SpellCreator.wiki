# Input Substitutions (aka: %t and such, but way more extended).
These allow you to create dynamic inputs in Arcanum using blizz-like Chat Substitution tokens. Most of these tokens work exactly like Macro-Talk, a retail AddOn that expands the Chat Substitution system as well. Like-wise, Substitution Tokens are prioritized by the length of the code; longer codes are processed first. This means that %tl will be processed before %t. The codes are case-insensitive so %Tl is equivalent to %tL.

Example: `%t the %tg %tr %tc` to print out your target's name, gender, race, and class (i.e., `Ananyria the Female Void Elf Mage`)


#### Substitution Order
It should be noted that substitutions are performed in the following order:
1. Substitution Tokens
2. Script Substitutions
3. ArcSpell Aliases (these are technically just translations to simplify them into ArcSpell Inputs).
4. ArcSpell Inputs

## Substitution Tokens
### Direct Substitutions
* `%n` - Your name
* `%z` - Your current zone
* `%sz` - Your current sub-zone (or zone if no sub-zone)
* `%loc` - Your map coordinates
* `%lt` - Local time
* `%rt` - Realm time

### Unit Substitutions
* `%t` - Name of your target
* `%f` - Name of your focus
* `%m` - Name of mouseover unit
* `%p` - Name of your pet
* `%tt` - Name of your target's target

#### Unit Substitution Suffixes
You can suffix those with one of the following to return other pieces of data about the unit :
* `l` - Level
* `c` - Class
* `cl` - Unit classification (not localized)
* `g` - Gender
* `r` - Race
* `gu` - Guild
* `rm` - Realm (works with other realms, in a dungeon for instance)
* `h` - Health
* `hm` - Max Health
* `ha` - Health out of Max Health (XX/XX)
* `hp` - Health percentage (XX%)
* `pw` - Power - Depending on the unit power, can be mana, focus, energy and so on
* `pwm` - Max Power
* `pwa` - Power out of Max Power (XX/XX)
* `pwp` - Power percentage
* `pwt` - Power Type (Mana, Focus, Energy, Rage, etc)
* `ic` - Raid icon
* `gn` - Raid group number - Only if target is in the same raid as you, or you are in a raid
* `nt` - Name with title
* `ut` - Title
* `rpn` - TRP3 RP Full Name (Fallback: Unit/Character Name)
* `rpnf` - TRP3 RP First Name (Fallback: Unit/Character Name)
* `rpnl` - TRP3 RP Last Name (Fallback: Unit/Character Name)
* `rpr` - TRP3 RP Race (Fallback: Unit/Character Race)
* `rpc` - TRP3 RP Class (Fallback: Unit/Character Class)

### Substitution Formatting Modifiers
These allow you to modify the formatting of the final text of the substitution. These are added after all unit tokens and any suffixes : 
* `lower` - Converts the string to all lowercase
* `upper` - Converts the string to all UPPERCASE
* `b` - Changes all "<no %s>" replies to blank replies. For example, `%tgu` on a target with no guild replies with "<no guild>", but `%tgub` will just return blank.

Example: `%zlower` in Dranosh Valley would give you `dranosh valley`

# ArcSpell Inputs & Aliases
These are inputs & aliases provided by Arcanum for extended dynamic variables. Similar to the tokens above, these are direct replacements. However, these are case sensitive, so they need to be typed exact.
### General
* `@input#@` - Substitutes in the value from the ArcSpell's inputs. Replace the # with any number to coincide with the input variable. Inputs can be passed using ARC:CAST/ARC.PHASE:CAST, or using Sparks.

### Items (From Item Integration / On Use)
* `@itemID@` - The ID of the item used to cast the spell.
* `@itemName@` - The name of the item.
* `@itemLink@` - The click-able chat-link of the item.
* `@itemIcon@` - The inventory icon of the item.

### ArcVars
* `@var:ARCVAR@` - Substitutes the value of an ArcVar. Replace ARCVAR with that name of the ArcVar you want to use.
* `@pvar:ARCVAR@` - Substitutes the value of a Phase ArcVar. Replace ARCVAR with that name of the Phase ArcVar you want to use.

### Scripting
* `%{script}` - Runs the given script and replaces the input with the script results, or blank if nothing is returned from the script. Replace 'script' with your actual script - 
  * NOTES: 
    * This is limited and cannot use another `}` in your script or else it will terminate early and error. 
    * This is evaluated / runs IMMEDIATELY, not when the action itself fires on delay. If you want to delay, you'll need to use a proper Macro Script action.
    * You can use this to get data from any other WoW API and add the return from it into your input. 
  * Example: `%{return %th - 15}` to dynamically get the target's health, minus 15.