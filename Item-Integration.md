ArcSpells & ArcTags can be attached to items, allowing you to make items with entirely custom Use effects.

## ArcSpell <-> Item Connections

* You can connect ArcSpells with items for a quick and easy way to make your items interactive. 
  * ArcSpells can be linked to any item (i.e., Forged Items, Items with a Use effect already (stacks), and items that did not have a Use effect originally).
  * You can connect multiple ArcSpells to one item, or one ArcSpell to multiple items. There's really no limit here.
Connected items will have a custom 'Use:' text added to their tooltip, based on the ArcSpell's description, if it has one.
  * To start, simply right click an ArcSpell in your Personal or Phase Vault, select Assign Item, and then Connect Item. You can then type in an Item ID, or shift-click in a link to an item. (Phase Vault linking is only available to Officer+)

## ArcTag -> Item Forge Descriptions

* Forged items can have ArcTags set in their description in order to trigger custom Use actions.
  * Unlike ArcSpell Item connections, these do NOT generate automatic 'Use:' text for the tooltip, and you should do your best to describe it in the item description directly.
  * Alternatively, as of SL, you can now add text AFTER an ArcTag in an item description and it will be interpreted to be used as the 'Use:' text. For example: "<arc_cast:commID>Cast Something Cool!" would show a 'Use: Cast Something Cool!' in the item's tooltip instead of having it in the description directly.
  * Items will however have an indicator (ArcCast) added to their tooltip to let you know that it has an ArcTag attached. Holding SHIFT or CTRL when the tooltip is visible will allow you to preview the script attached to the item.
  * Available ArcTags for Items: (format: <arc_tag:command/text>)
    * cmd -> Runs the server command given (Example command/text: gps for 5)
    * macro -> Runs the macroscript given (Example command/text: print("Hello, I'm a talking item!") )
    * cast -> Casts an ArcSpell from your Personal Vault by the commID given
    * pcast -> Casts an ArcSpell from the Phase Vault by the commID given
    * save -> Saves the ArcSpell from the Phae Vault to your Personal Vault, by the commID given
    * copy -> Shows a pop-up dialog to copy the text given
    * eat -> Performs a pre-set generic food-in-hand & eat anim spell, and removes one copy of that item. Does not need the _del extension tag, it is done automatically to mirror consumable items.
    * drink -> Performs a pre-set generic drink-in-hand & drink anim spell, and removes one copy of that item. Does not need the _del extension tag, it is done automatically to mirror consumable items.
    * consume -> Performs a pre-set generic eat/drink anim spell (but doesn't put anything in your hand), and removes one copy of that item. Does not need the _del extension tag, it is done automatically to mirror consumable items.
    * togaura -> Toggles the given aura by spell ID, applying it if not already on, or removing it if you already have that aura.
  * You may also specify an extension tag to trigger specific extra effects if the action succeeds. These are added as additional _xtag's after the main ArcTag.
    * Currently, there's only one supported xtag: 
    * _del -> delete that item on successful use. This mimics the idea of making an item consumable. See the examples below for one potential use!

## ArcTag Examples:
* .forge item set desc 14017550 This stone glimmers like the night sky. Right-Click to Toggle it's Effects! <arc_macro:ARC.TOGAURA(291362)>
  * On use, this will toggle aura 291362 on your character. Note this is using the ARC.API as well to easily implement toggling the aura without scripting it yourself.
* .forge item set desc 14017550 Right-Click to crush the stone and absorb the power inside. <arc_cmd_del:cast 277098>
  * This will cast the spell 277098, then delete the item from your inventory.
