# In-Game
## Mutations
### Gigantism
A reimagining of the uncommon vanilla Gigantism defect and Gigantic modifier with improvements to some of the vanilla mechanics, and swathes of additions, including, but not limited to:
- Ability to level up the defect.
- Natural weapons that scale with Gigantism's rank. 
- New bonuses from Gigantism and adjustments to most existing vanilla ones.
- Options for starting with gigantic equipment, and to exclude grenades from starting-equipment gigantification (for balance).
- Options for gigantifying the equipment that gigantic NPCs generate with (including merchants, and their stock), and, similarly to the player, to exclude grenades (typically, their radius is doubled!)
- The ability to fit into smaller spaces as required. No more late-game soft-lock!
### Elongated Paws
An addition intended for everyone's favourite cavalcade of albino quill-bears, these long-boys will get you wielding all manner of unwieldy equipment.
- A new single-level mutation that allows you to use gigantic weapons without being gigantic yourself; giant hands in mutation form.
- All urshiib have this mutation as a matter of course, and as such, they look favourably on any mutant (or otherwise) blessed with this genetic gift.
- If you're already a gigantic creature, Elongated Paws lets you wield gigantic two-handed weapons one-handed.
### Burrowing Claws (Managed)
Wraps vanilla Burrowing Claws into the new modular Managed Natural Equipment system introduced by this mod, allowing it to play nice with the additions.
- Alone, the Burrowing Claws mutation functions as it always did, providing slightly scaling natural weapon damage and a hefty bonus when hitting walls.
- In conjunction with other Managed Natural Equipment mutations, the natural weapon damage scales in parallel with any scaling implemented by those other mutations, albeit a little slower, but the functionality of and bonuses to digging remain and can even be improved by certain combinations.
### Crystallinity (Managed)
Wraps vanilla Crystallinity into the new modular Managed Natural Equipment system introduced by this mod, allowing it to play nice with the additions.
- The crystalline points that tip the quincunx of a crystal creature's anatomy retain their stats and attributes, but now scale with the bonuses offered by other mutations instead of being overwritten, or overwriting them.
- Crystallinity itself is affected by Gigantism, granting a larger refraction chance.
### Other Natural Equipment Mutations
Several mutations that grant natural equipment of a non-weapon or non-hand variety have had minor patches made to them, either to bring them in line with conventions established elsewhere in the game (such as having uncapped penetration), or to ensure that the new system of managing other mutations doesn't interrupt or disturb their intended behaviour.
A non-exhaustive list:
- Horns' natural equipment now has uncapped penetration.
- Mutations and anatomy that grant natural equipment, whether slot-blocking or default, should go missing less frequently when recovering from an amputation or other similar regaining of a limb intended to house such natural equipment.
## Cybernetics
### Gigantic Exoframe
Gigantism is no longer within the exclusive domain of mutants!
- 4 Models of gigantic exoframes to bring enormity to true kin.
  - Gigantic Exoframe Alpha - Carbide (2¢): 2 levels of Improved Gigantism.
  - Gigantic Exoframe Delta - Fullerite (4¢): 5 levels of Improved Gigantism.
  - Gigantic Exoframe Sigma - Flawless Crysteel (8¢): 10 levels of Improved Gigantism.
  - Gigantic Exoframe Delta - Zetachrome (16¢): 16 levels of Improved Gigantism.
- Gigantic exoframes take up the body slot, blocking the use of relevant equipment, but can be unimplanted.
- This cybernetic also offers an exclusive, per-tier bonus to some of Gigantism's features. 
### Handbones
- Integration with the new modular Managed Natural Equipment system introduced by this mod (WIP).
## Modifications
### Gigantic
Scarcity of gigantic equipment and items is now (optionally) a thing of the past!
- Optionally enable modifying objects with the Gigantic modifier, including the addition of a datadisk: Gigantic.
- Optionally reduce the rarity of gigantic items appearing out in the world.
- Several new effects for gigantic items, including, but not limited to:
  - Light sources: double the radius.
  - Backpacks (Hoversled): twice and half as much reduction of weight.
  - Armor with carry capacity (Nylon Bodypack): a quarter more carry capacity (20% -> 25%).
  - Folding Chairs specifically: transformation into a legitimate wrestling weapon.
## Managed Natural Equipment
A new system that aims to bring modularity to natural equipment mutations, allowing for combining their bonuses when they would otherwise overlap.
- Managed Natural Equipment mutations will apply a stacking set of bonuses to your base natural weapon, typically a fist (but whatever you've got instead!), in favour of outright replacing them.
- These bonuses act exactly like tinkering modifications, because they are. They're simply exclusive to natural equipment and can't be learned.
- The exact function of the modification is based on the mutation that grants it. For example:
  - Gigantism gives, mutation level based:
    - bonus natural weapon damage die count,
    - bonus natural weapon to damage, and 
    - a penalty, later bonus, to natural weapon hit chance.
  - Burrowing Claws gives, mutation level based:
    - a small amount of scaling to natural weapon damage die size,
    - additional penetration against walls, and 
    - penetrating hits against walls, a damage floor of 25% of the target's HP.
  - Combined, 
    - Gigantism confers its above bonuses, 
    - while Burrow Claws stops scaling its damage die size, it continues to give its penetration bonus against walls, and
    - by being gigantic, your burrowing claws have their damage floor against walls increased to 50%, requiring only 2 penetrating hits to destroy!
## Options, Options, and Options
### Balance
- Choose whether starting the game with gigantism means your starting equipment is also gigantic.
  - Exclude grenades if you feel they're too powerful, being gigantic at the start.
- Choose whether gigantic is a learnable modification, or if you'll need to hunt down any equipment you want to use.
- Choose whether gigantic is the rare modification it normally is, or only uncommon instead.
- Choose whether creatures that spawn with gigantism also spawn with gigantic equipment (this includes merchants and their stock).
  - Exclude grenades if you feel they're too powerful in the hands of your foes.
### Debugging
- Get increasingly verbose debug entries to Player.log and, optionally, the in-game message queue. Handy for modders wanting to track what this mod is doing, or for non-modders to help us diagnose bugs they might have found.
# For Modders
_This section is a WIP and will have links to pages with extended information in them, hopefully, soon._
## NaturalEquipmentManager
This `IPart` is the bread and butter of this mod's modular natural equipment system.

It's merged onto every object that inherits from the couple of different BaseObjects that all vanilla Natural Equipment inherits from.

It listens for a couple of different modded events, interacting with the different mutations, cybernetics, and sundry IParts that want to make use of it, and mediating between those, the IModifications they define, and the Natural Equipment it manages.
## NaturalEquipmentMods
### ModNaturalEquipment\<T\>
`where T: is an IPart that implements IManagedDefaultMutationEquipment`

This IPart is the butter in the bread and butter of this mod. It does nothing on its own, but it provides a robust framework for making most of the common changes a mutation might make to natural equipment.

It can be used most readily by simply instantiating it with your custom mutation in the place of T (provided it meets the restrictions) inside the mutation's class, configuring it and making the adjustments you'd like, and then storing it where the NaturalEquipmentManager can find it (also inside the mutation's class).

Alternatively, modifications that inherit from this class can be used, allowing for substantially more control over the exact behaviour of the modification, on top of the entirely optional default behaviour. Add Event listening/handling, add "on applied" adjustments to anything accessible from the modification, anything you could do with a regular IModification.

Provides:
- Overloadable methods to easily change what the mod displays in the description of the target GameObject.
- A `struct` (Adjustment) for easily configuring and storing the intended changes to the target GameObject, and several of the parts it's likely to have (`MeleeWeapon`, `Render`, etc.) 
## Managed Default Natural Equipment Base Classes
What a mouthful!
### BaseManagedDefaultNaturalEquipmentMutation\<T\>
`where T: is an IPart that implements IManagedDefaultMutationEquipment` (use a circular typing)

This is the bread in the bread and butter of this mod. All mutations looking to interface with the Managed Natural Equipment system will need to either inherit from this mutation (recommended) or inherit from (or be) an IPart that implements the IManagedDefaultMutationEquipment interface.

The majority of what's required is "under the hood", with all of its functionality completely optional. A mutation should be able to inherit from this Class, use none of its additions, and be treated otherwise like a `BaseDefaultNaturalEquipmentMutation`, meaning you're not forced into interacting with any single one of its features. Use what appeals to you, and ignore the rest.

Provides:
- Several overloadable methods for easily tailoring your modded mutation's interaction with the system.
- "Container" members that are automatically iterated over during key steps for storing NaturalEquipmentMods.
- Handling for several new events added by this mod.
### BaseManagedDefaultNaturalEquipmentCybernetic\<T\>
`where T: is an IPart that implements IManagedDefaultMutationEquipment` (use a circular typing)

Exactly as above, but intended for cybernetic implants. The majority of the guts are identical, but there are minor changes to account for the fact that cybernetics (typically, in vanilla) don't level up, and that the object the IPart is attached to is the implant and not the implanted.

All the same members are available and behave, superficially, exactly like they do for the Mutation equivalent.
## Events & Handlers
This mod adds several new events, some during modded interactions, others patched into the start or end (sometimes both) of different vanilla interactions in order to piggy-back on those processes occurring. The idea is to keep the amount of harmony patching, and its drawbacks, to a minimum by blending it with the existing, highly extensible event/handler system.
### BodyPartsUpdated
`BeforeBodyPartsUpdatedEvent` is fired once on the `Body`'s `ParentObject` (Actor/Wielder) at the beginning of `Body.FireEventOnBodyparts(eBodypartsUpdated)` (cascading to each Natural Equipment), which is the final method called by `Body.UpdateBodyParts()` (via harmony prefix).
- This event tells each `NaturalEquipmentManager` to reset its collected Modifications in preparation for receiving a fresh set.

`UpdateNaturalEquipmentModsEvent` is fired once on the Actor immediately after the above event via the same patch (via harmony prefix).
- This event tells each of the mutations, cybernetics, etc, that want their IModifications applied to update their NaturalEquipmentMods with the values appropriate to their level/configuration.

`AfterBodyPartsUpdatedEvent` is fired once on the Actor at the end of `Body.UpdateBodyParts()` (via harmony postfix).
- This event tells each `NaturalEquipmentManager` to fire its own series of events and signals the beginning of the Management process.
### ManageDefaultEquipment
`BeforeManageDefaultEquipmentEvent` is fired by each `NaturalEquipmentManager` on both the natural equipment `GameObject` (Equipment) it manages and the `BodyPart` by which that Equipment is "equipped".
- This event provides an opportunity for other IParts to perform actions immediately prior to a given Equipment being managed, whether the actions are intended to target the equipment or not.

`ManageDefaultEquipmentEvent` is fired by each `NaturalEquipmentManager`, on the Actor and ends with a call to the `NaturalEquipmentManager`'s `ManageNaturalEquipment()` method, where the IModifications are processed.
- This represents the last opportunity to perform adjustments to the process before all of the IModifications are applied to their intended Equipment.

`AfterManageDefaultEquipmentEvent` is fired by each `NaturalEquipmentManager` on itself.
- This event serves as a "hook" for performing sundry actions at the very first point immediately after each Equipment is "minted".
### ModGiganticApplied
These events are exposed as high as `The.Game` and as such, can be handled with single registered handlers instead via individual parts attached to given objects. This cuts down on "IPart spam", something Unity apparently doesn't love.

`BeforeModGiganticApplied` is fired on `The.Game` and the GameObject on which `ModGiantic` is being applied, at the start of `ModGigantic.ApplyModification()` (via harmony prefix).
- This event provides an early opportunity to add to the effects that ModGigantic is capable of applying to different objects. Increasing the radius of the `LightSource` part is one example used by this mod.

`AfterModGiganticApplied` is fired on `The.Game` and the GameObject on which `ModGiantic` is being applied, at the end of `ModGigantic.ApplyModification()` (via harmony postfix).
- This event provides a late opportunity to add to the effects that ModGigantic is capable of applying to different objects, as well as the ability to target already applied effects and potentially reverse or alter them.
### DescribeModGigantic
These events are exposed as high as `The.Game` and as such, can be handled with single registered handlers instead via individual parts attached to given objects. This cuts down on "IPart spam", something Unity apparently doesn't love.

`BeforeDescribeModGiganticEvent` is fired on `The.Game` and the GameObject on which `ModGiantic` has been applied every time ModGigantic has `GetDescription()` called, which is typically when it wants to handle the modified object's `GetShortDescriptionEvent` (via harmony prefix, blocks vanilla behaviour)
- This event provides an early opportunity to make additions to the list of very variable changes that ModGigantic makes to different objects. It's not a good contender for modifying description elements that already exist, since there's no way to guarantee the description element has been added yet.

`DescribeModGiganticEvent` is fired on `The.Game` and the GameObject on which `ModGiantic` has been applied immediately after the above event (via harmony prefix, blocks vanilla behaviour).
- This event serves as the last opportunity to remove or make adjustments to the description elements collected by the prior event. _Additions_ should only be made here very sparingly, as they become impossible to reliably adjust.
### RapidAdvancement
`BeforeRapidAdvancementEvent` fired once on the relevant GameObject (Actor) at the start of `Leveler.RapidAdvancement()` (via harmony prefix).
- This event provides an opportunity to perform actions when a rapid advancement eligible creature would be rapidly advancing, before they do so. The action needn't affect the rapid advancement itself, and might be intended to only happen in parallel.
- This effect can be achieved by instead Handling the Actor's `BeforeLevelGainedEvent`, but requires level matching, which other mods might adjust.

`AfterRapidAdvancementEvent` fired once on the Actor at the end of `Leveler.RapidAdvancement()` (via harmony postfix).
- This event provides an opportunity to perform actions when a rapid advancement eligible creature has finished rapidly advancing.