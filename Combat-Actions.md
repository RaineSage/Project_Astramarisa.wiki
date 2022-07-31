These are essentially the different "moves" that can be used in game, either by the player or by enemies. Since there are multiple kinds of actions (attacks, heals, buffs, etc.), we've decided to split these into different types. However, there are some features that are common between many/all of them, so we will go over those aspects here!

* Target Type: Who should be a valid target for this move? Currently only "Ally" and "Enemy" are options, but a "Both" option can be added if needed.
* Target Spread: How many or how far should this attack hit? Right now, the "Single" and "All" are options to indicate single target spells or full party AOE spells. _Currently not implemented in game._
* Element Type: What element should this action have? None is a valid option.
* Power Factors: Currently used in attacks and heals, essentially is how we leave the damage/heal calculation to the player. There are currently two types: "Flat" and "Scaled". Flat versions heal or damage the same amount each time. For instance, an attack with flat damage and a power amount of 5 will always deal 5 damage. Scaled will consider the power amount as a "multiplier" for the user's stat. For instance, if the power factor is 0.5, the stat type is set to atttack, and attacker's attack stat is 20, then the attack will deal 10 damage. Multiple power factors can be included for a single attack.
* Buff Power Factors: Essentially the same as power factors. Flat/Scaled versions to adjust a player's stat by a set amount or a multiplicative amount. There is also a turn duration for each of them to determine how long these buffs should last.
* Damage Type: Should the attack be physical, magical, or true damage? The target's physical or magical defense will be considered in calculation. If this is true damage, then no resistance at all will be considered.

**Planned Updates** 

* %HP damage for attacks (like attacks that always cut HP amounts by half for instance)
* Attack names