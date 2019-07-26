Armor weight is a realistic option which can be used to add weight to armor sets. Some armor pieces are considered heavy and slow the player's movement speed down by a specific percentage (configurable in the main plugin config). For instance, when the `speed malus` is set to 5%, wearing 4 pieces of a heavy armor set will slow the player down by 20%.

However you may setup [[classes|Player-Classes]] like warriors, tanky healers or paladins which resist more this weight speed debuff by giving them more _Speed Malus Reduction_. This is a unique RPG statistic which represents the percentage of the speed malus (due to armor weight) which is **negated**.

## Example
The speed malus is set to 5%. Heavy armors are iron, gold and diamond sets.

A warrior with 30% _Speed Malus Reduction_ wears a leather chestplate and iron leggings, boots and helmet. The player is therefore wearing 3 heavy armor pieces, therefore the speed malus is equal to `3 * 5 = 15%`. Since this warrior has 30% _Speed Malus Reduction_, 30% of that 15% speed malus is negated, what's left is `15% * ( 1 - 30%) = 15% * 0.7 = 10.5%`.\
The total speed malus reduction is 10.5% for a warrior, whereas it could have been 15% if the player were a mage with 0% _Speed Malus Reduction_.