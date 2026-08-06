Below are some clever tips, tricks, and scripts to help you elevate your Arcanum usage!

# Table of Contents
1. [Single/Limited Use Sparks](#singlelimited-use-sparks-per-person)
2. [Self-Deleting Sparks](#self-deleting-spark-on-use-optional-number-of-uses)
3. [Spawn Object with Randomization](#spawn-object-with-randomization)
4. [Adding Item Requirements to an ArcSpell](#adding-item-requirements-to-an-arcspell)
5. [Phase Checkpoint System](#phase-checkpoint-system)

***
<details>

<summary>Single/Limited-Use Sparks</summary>

# Single/Limited-Use Sparks (Per Person)
This will set up a Spark using Requirements, and an ArcSpell to toggle that requirement, so that the Spark is single or limited-use for each person.

Benefits:
* Dynamic! You don't need to change anything, unless you want to change the number of uses a spark has. In this example, we've set the usage limit to 1. You can adjust this in the Spark Requirement script (in this example, the `>= 1` where 1 is the number of charges/uses).
* Works for everyone, even if they're not a phase member+

Limitations:
* Only tracked across individual players.
* Only hidden for a person after they use the number of uses.
* Can only be called when the Spark is visible & active (but that shouldn't be any issue).

The Spark Requirement Script (Add Conditions -> Macro Script type condition):

```lua
if tonumber(ARC.PHASE:GET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc)) or 0) >= 1 then return false else return true end
```

The Actions to include in the ArcSpell used by the Spark:
> * Action: Macro Script
> * Input: 
```lua
ARC.PHASE:SET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc), ARC.PHASE:GET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc)) and (ARC.PHASE:GET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc))+1) or 1)
```
</details>

***
<details>

<summary>Self Deleting Spark</summary>

# Self Deleting Spark (On Use, Optional Number of Uses):
This will set-up an ArcSpell that can track the Spark that is using it & delete the Spark after a certain number of uses.

Benefits: 
* Dynamic, you do not need to change anything except if you want to change the number of uses a spark has. In this example, we set the usage limit to 3 (Set in Action, the `== 3` part). Change the usage limit to 1 to make it single-use, obvs.

Limitations: 
* Only a Phase Member or higher can actually delete the Spark, so y'know - this doesn't work for phase guests.
* Can only be called when the Spark is visible & active. 
* Does not track uses across multiple players / people, only individual people.
* The spark will however be deleted for everyone.


The actions to create this - All of these are done in the ArcSpell being used by the Spark, not on the actual Spark itself.

> * Action 1
> > * Delay: 0
> > * Action: Macro Script
> > * Input: 
```lua
ARC.PHASE:SET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc), ARC.PHASE:GET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc)) and (ARC.PHASE:GET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc))+1) or 1)
```

> * Action 2
> > * Delay: 0.1
> > * Action: Macro Script
> > * Input: 
```lua
if ARC.PHASE:GET("Spark"..table.concat(ArcanumSparkPopupFrame.button.cdData.loc)) == 3 then ARC.XAPI.sparks.removeTriggerFromPhaseDataByMapAndIndex(select(4, UnitPosition("player")), ArcanumSparkPopupFrame.button.index) end
```
</details>

***

<details>

<summary>Spawn Object with Randomization (i.e., random scale / rotation)</summary>

# Spawn Object with Randomization:
This Macro Script can be used to spawn a Gob with random additional parameters. For example, a random scale, or a randomized rotation.

Adjust the #low & #high to replace them with the numbers you want.

Note it will only use integers (whole numbers) by default.  To get decimals you need to factor low and high to add the decimal places in hundreds and then divide by that. For example, if you wanted the scale between 1 and 2, up to 2 decimal places, you'd adjust the random like so: `random(100,200)/100`

```lua
/run ARC:CMD("go spawn 123456 pitch " .. random(#low,#high) .. " roll " .. random(#low,#high) .. " scale " .. random(#low,#high))
```
</details>

***

<details>

<summary>Adding Item Requirements to an ArcSpell</summary>

# Adding Item Requirements to an ArcSpell:

You can add an item requirement to an ArcSpell by using a conditional 'Stop This ArcSpell (If)' action. This action takes a script as input and allows you to stop the ArcSpell if the conditions are met. Using inverse logic, we can test if they have all the items, allow the spell to continue, otherwise stop the spell, with an optional message on their screen that it failed for not having the required items. 

Make the first action a "Stop This ArcSpell (If)" with a delay of 0, and set the input script as...

```lua
if (GetItemCount(itemID1) >= #numberRequired and GetItemCount(itemID2) >= #numberRequired) then return false; else ARC.XAPI.UI.errorMessage("You don't have the required items to do this."); return true; end
```
- Make sure to add in your item ID's and the number of each you need to craft. If you need more than two items, just add another "and GetItemCount(itemID) >= #numberRequired" after the last one in the script above [ but before that last closing parenthesis, ), after the numberRequired ].
- All actions after this need to be with a delay longer than 0. For example, if your only other action is an "Add Item" action - you should set that with a delay of 0.01 or more. This ensures that it does not trigger before the Stop This ArcSpell test.

</details>

***

<details>

<summary>Phase Checkpoint System</summary>

# Phase Checkpoint System:

Creating a Phase Checkpoint System can actually be done pretty easily in Arcanum, using ArcVars & clever setup of Phase Tele's.
To create a basic version, you can do the following:

1. Creating the 'Claim Checkpoint' Spells:
   1. Create a new ArcSpell with a "ARC.API -> Set Phase Variable" action, delay 0, with the following input: `PhaseCheckpoint | 1`
   2. That's it. Repeat but change the input to `PhaseCheckpoint | 2` for the 2nd checkpoint, and so on, increasing the number for each checkpoint. 
   3. Feel free to adjust the name of the variable if you want to make it more obscure and harder for people to guess and 'cheat' their checkpoint by setting it themselves. If you do, make sure to adjust below everywhere it is named as 'PhaseCheckpoint' also.
      - Reminder: Phase ArcVars are stored per-phase & per-player, so PhaseCheckpoint in your phase is not the same as PhaseCheckpoint in another phase, and each player keeps their own PhaseCheckpoint data. This means you do not need to worry about conflicting names with other phases/players at all.
   4. If you have another ArcSpell already at your checkpoints, this action can be embedded with any kind of delay you want. 

2. Creating the Recall/Return to last Checkpoint ArcSpell:
   1. Make the first action a "Stop This ArcSpell (If)" with a delay of 0, and set the input script as...

      ```lua
      if ARC.PHASE:GET("PhaseCheckpoint") == nil then ARC.XAPI.UI.raidWarning("You haven't unlocked a checkpoint yet.", 1, 0, 0); return true end
      ```

      - Feel free to adjust the raidWarning message, or remove/change it as you see fit. Other options include `ARC.XAPI.UI.errorMessage`, or just a simple `print`. 

   2. Make the 2nd action a Macro Script with a delay of 0.1, and set the input as...

      ```lua
      ARC:CMD(".ph tele checkpoint" .. ARC.PHASE:GET("PhaseCheckpoint"))
      ```

      - This action must have a longer delay than the Stop This ArcSpell (If) to ensure it does not trigger before the stop.

   3. Create Phase tele's at each checkpoint location you'd like the checkpoint to teleport them to, and name them as `checkpoint1`, `checkpoint2`, etc.
      - Feel free to adjust the naming here as well to be more obscure if you need, but you'll still want to keep using the **SAME NAME** for all checkpoints, with just the 1, 2, 3, etc changed at the end, to ensure the automated system works, otherwise you'd need to do a lot more coding / scripting to test & teleport to locations. 
        - While this means it's not as easy to name them more specific / descriptive names, you can always place two tele's, one for the checkpoint and one for yourself / officers with a more specific name.

</details>

***