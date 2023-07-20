# Welcome to the Arcanum wiki!

## What is Arcanum?
Arcanum is a UI for creating timed macros, similar to using /in, but with a UI & extra features, such as easy sharing, Gossip integration, Pop-up Buttons, and more!
_Arcanum allows you to easily create timed-sequences of 'actions'. Actions can range from casting default spells, performing animations/emotes, and even spawning game objects - technically speaking, there's almost no limit to what actions can be!_

Please note, this wiki is still a WIP and will be updated as features are rolled out & I have more time to write out documentation.

## Arcanum Basics - Terminology
### General
* **ArcSpell**: The custom sequence of events, combined into a spell using Arcanum. ArcSpell will be used as the term to differentiate from standard WoW Spells.
* **Personal Vault**: Where all of your personal saved ArcSpells are stored.
* **Phase Vault**: A phase-based storage system to store & share ArcSpells with anyone in the phase, and used in Gossip integrations.
* **Spell Command / commID**: The custom 'command' you give to your spell. This is what will be used to cast the spell via '/arcanum commID', or other commands asking for the commID.
* **Sparks**: Location-based ArcSpell prompts. See the Sparks page for more details!

### The Forge Interface
* Spell Info (Attic): The area at the top of the Forge that allows you to set the following:
  * Spell Name: The full name used to identify the spell. These are not unique, but how annoying would it be to have two spells named the same, so you should probably give it a good name.
  * Spell Command (commID): As above in the General terminology, this is the 'command' for your spell, which is also used as the unique identifier in other parts of the addon when needed.
  * Spell Description: An optional description for the spell. You can put anything here, this is just for flavor!
  * Icon: The icon of the spell. This will be used anywhere a spell makes a visual appearance, including Quickcast & Sparks.
  * Cast/Channel Checkbox: Toggle the spell between using a standard Castbar, a Channeling styled bar, or disable the castbar entirely. Note: spells under 0.25 seconds long will never show a castbar. 
  * Cooldown: How long (in seconds) before the spell can be cast again. You may leave it at 0 or blank to have no cooldown. 
  * Profile: The profile that the spell is saved under. By default, they get saved under your current character. Profiles are just for organization, you can always access other profiles in the vault as well to access, cast, and edit those spells. You can always change a spell's profile later in the vault as well.
 
* Action Rows: The rows in the UI, denoted with a gem on the left. Each row is used for defining an action, based on the following criteria:
  * Delay: The time between when you 'cast' your ArcSpell, and the action takes place. Delays do NOT stack. (I.e., Two actions with a delay of '2' will both occur at the same time, 2 seconds after the ArcSpell is cast).
  * Action: What you want to actually happen. (I.e., cast a spell, do an animation, morph yourself, equip an item, etc...)
  * Self: This is a toggle modifier to change some actions to use the 'self' flag in their command (i.e., using ".aura #id self" instead, so it auras yourself and not a target). 
  * Input: Any additional input required for the action - i.e., for a "Emote" action, this would be the ID of the anim you wish to use.
  * Revert: If the action should be undone after another delay, given in seconds. Not everything can be undone, but most common/simple actions can be. Revert occurs that many seconds after the action it is tied to, NOT from the time the spell was cast.
 
* Bottom Buttons (Basement):
  * Create / Save: Creates a new spell, prompting to overwrite if another spell with the same name is already in your vault, or if editing a spell, saves your changes.
  * Vault: Opens the vault menu, where you can access your Personal & Phase Vaults.
  * Cast: This button will cast the current actions in the Forge. This is useful for testing your actions before saving.
  * Clear & Reset Icon: This will reset the forge interface, prompting if there's any unsaved changes first, allowing you to reset it and start a new spell.
