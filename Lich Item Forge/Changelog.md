# Lich Item Forge

## Changelog

### 0.13

- Infusions
  - Melee Weapons
    - **Embolden Allies** - Fixed incorrect Torso tag, allowing the ability to appear on generated chest items.
  - Leg Armor
    - **Heavily Armored** - 2 cost. Gives +3 defense but disables using mounts.
- Weapons
  - **Breachgun** - Fixed cooldown reduction applying to all Magic Weapon abilities instead of just Magic Weapon (base). Fixed disabling mount slot.

### 0.12

- Infusions
  - All Weapons
    - **Mage Slayer** - 2 cost. Attacks deal +40% damage against battlemage units, support units, and wizard kings.
    - **Status Effect Immunity: Burning** - 1 cost.
    - **Rampant Fire** - Cost changed from 2 to 1. Added ground effect exclusive tag, can no longer be used with the Magma Orb pantheon item or the Cleansing Fire infusion.
      - *My Rampant Fire infusion was not added to the Magma Orb purely due to wanting to avoid the headache that would arise from circular references. This means items made from the pantheon template won't place additional ground fire when used with Area Damage infusions.*
    - **Combust** - 2 cost. Deal 10 fire damage, with an additional +10 per stack of burning.
  - Melee Weapons
    - **Embolden Allies** - 2 cost. Gives allies in a 2-hex radius 3 rally and 2 strengthened.
    - **Anathema** - 2 cost. Chance to instantly kill magic origin unit. Base 140% chance for single shot weapons, 110% for repeating.
    - **Fire Aura** - 3 cost. Deal 8 fire damage and inflict burning to adjacent enemies at start of turn.
    - **Frost Aura** - 3 cost. Deal 8 frost damage and inflict chilled to adjacent enemies at start of turn.
    - **Shivermist Spiders** - 3 cost. Enemies killed turn into weakened ice spiders.
    - **Assassinate** - cost reduced from 2 to 1.
    - **Power Cleave** - cost reduced from 2 to 1.
    - **Whirlwind** - cost reduced from 2 to 1.
  - Ranged Weapons
    - **Take Aim** - 1 cost. A 3-leave-1 action that gives +80% accuracy to the next ranged attack.
  - Magic Weapons
    - **Lithorine Shardlancer Companion** - 3 cost. Summons a Lithorine Shardlancer at the start of combat.
  - Leg Armor
    - **Quickened Movement** - 2 cost. Gives +1 combat speed, stacking with the infusions Fast Movement and Very Fast Movement as well as mounts.

### 0.11

- Infusions
  - All Weapons
    - **Rampant Fire** - 2 cost. Base attacks set the ground beneath the target on fire. Works with area damage infusions.
      - *Fixed size AoE attacks (blast and line) will always set the ground on fire in the full AoE. AoE effects that chain between units (chain and cascade) only set fire beneath affected units.*

### 0.10

- Infusions
  - All Weapons
    - **Cleansing Fire** - Cost reduced from 3 to 2.
    - **Area Damage - Line** - Can now apply additional effects to secondary targets.
    - **Area Damage - Cascade** - Can now apply additional effects to secondary targets.
    - **Area Damage - Blast** - Can now apply additional effects to secondary targets.
    - **Area Damage - Chain** - Can now apply additional effects to secondary targets.
  - Melee Weapons
    - **Bloody Edge** - 4 cost. Increases crit chance and damage by +50%.
      - *The original item this is from is only tier 3, but the math on the effects of this infusion when compared to the existing crit chance and crit damage infusions would put this even higher than 4 cost. I'm keeping it at 4 so that it can at least be crafted, but it is really good efficiency if all you care about is crit.*
  - Rings
    - Fixed Lucky Ring tooltip missing the value of the crit chance modifier.
  - Amulets & Misc
    - **+10% Magic Damage** - Cost increased from 1 to 2.
    - **+10% Melee Damage** - Cost increased from 1 to 2.
    - **+10% Missile Damage** - Cost increased from 1 to 2.

- Known Issues
  - **Heavy Charge**
    - The implementation of this infusion is clunky and leads to some incorrect tooltips when used. Because the bonuses are added as bonus effects to the base charge ability of the weapon, the charge ability will still show as being blocked by units with charge resistance even though it will actually bypass charge resistance as intended.
    - Unless I figure out a way to fix the base charge tooltip when this infusion is applied, the only solution I can think of is to disable the base charge strike ability of the weapon and add a heavy charge strike to the unit, but I would need to make a few variants of the infusion for the different types of charges. There are 3 that I currently know of: basic charge weapons, the flame hammer, and lances.

### 0.9

- Magic Items
  - **Staff of the Magi** - Fixed missing +10% magic damage property.
- Infusions
  - All Weapons
    - **True Damage** - Cost reduced from 3 to 2.
    - **Area Damage - Line** - Cost reduced from 3 to 2.
    - **Area Damage - Cascade** - Cost reduced from 3 to 2.
    - **Area Damage - Blast** - Cost reduced from 3 to 2.
    - **Area Damage - Chain** - Damage percentage buffed from 30% to 50%.
  - Melee Weapons
    - **Executioner** - 3 cost. Chance to instantly kill a tier 1-3 unit, with the chance increasing based on the missing health of the target.
      - *Single shot attacks have a base 120% chance and repeating has a base 100% chance. Scaling is 0-1 based on how much remaining hp the target has. A full health target has a 0% chance to die, a target at 0 hp has the full chance. Obviously 0 is dead, so 1 hp is very close to full chance. For single shots this will basically always kill unless the max hp of the target is insanely low. But there's a super slim chance repeating attacks don't, and I'm not sure if I like that or not.*
    - **Mana Siphoner** - 3 cost. On unit kill, gain +10 combat casting points.
    - **Heavy Charge** - 2 cost. Makes charge ignore charge resistance.
      - *This is kinda hacky, it adds the property to the normal charge strike of the weapon. Ideally I'd replace that charge ability with the heavy charge strike ability, both for a cleaner tooltip and also that gives +30% per hex traveled instead of +20%. But I'm not sure if that has edge cases like the flame greathammer or maybe lances? I may need other heavy charge strike abilities made for those weapons if I go this route. Like the flame greathammer would need +8 fire damage per hex instead of +5 or something like that.*
  - Magic Weapons
    - **+10% Magic Damage** - 1 cost. Stacks with the +10% Magic Damage property on armor and misc items.
    - **Ignore 2 Status Resistance** - 1 cost. Stacks with the Ignore 2 Status Resistance property on armor.
    - **Ignore 2 Resistance** - 1 cost.

### 0.8

- Infusions
  - Head
    - Fixed Control Loss Immunity effect not displaying in tooltips.
  - Chest
    - Fixed Quill Hide effect not displaying in tooltips.
    - Fixed Charge Resistance effect not displaying in tooltips.
  - Legs
    - **Pass Through** - Duplicate infusion removed. Requirement changed from 3 Astral Dew to 2.
    - Fixed Slow Immunity effect not displaying in tooltips.
    - Fixed Immobilized effect not displaying in tooltips.
  - Ring
    - **Swindler's Luck** - Fixed missing crit chance property.
    - Fixed Morale Loss Immunity effect from not displaying in tooltips.
    - Fixed Frenzy effects from not displaying in tooltips.
  - Weapons
    - Fixed missing tooltip strings for Quickloader infusion.
    - **Smiting Weapon** - 1 cost. Adds +4/+8 spirit damage on repeating/single attacks against undead and fiends.
    - **Inflict Volatile Charge** - 1 cost. Gives a 30/60% chance for single/repeating attacks to inflict volatile charge.
    - **Volatile Summon** - 1 cost. Makes units summoned by the unit have Volatile Summon, causing them to explode on death.
    - **Gravecall** - Changed to work on orbs and sword+staff. Effect changed from summong a decaying zombie every turn for the first 3 turns, to summong a decaying zombie every 2 turns.
      - *Summoning decaying zombies at the very start of combat is not particularly good considering they drain hp each turn, and this is a 3 cost infusion. This version is I think more interesting, but I may need to increase the time between summons to 3 or perhaps 4 turns if it is too strong in practice. Or too clunky.*
- Magic Materials
  - Many infusions that required either 2 or 3 magic materials to unlock have had their required count reduced by 1. Infusions that only required a single magic material are unchanged.

### 0.7

- Infusions
  - Helmet
    - **Judgement Aura** - Fixed incorrect property modifier.
  - Ring
    - Fixed tooltips for Lucky and Opportunist.

### 0.6

- Ranged Weapons
  - Carbine
    - Fixed Item Forge variant of the Carbine to use the correct visuals as it instead used the sword and pistol models.
    - Fixed Item Forge variant to no longer disable mounts, matching the base Carbine.
    - Carbine Snapshot damage reduced from 25 to 20.
      - *The intent for this is to keep the intended spirit of the carbine, being a magelock that works while mounted, but not have it be objectively better than the normal magelocks or crossbows.*
    - Carbine Shoot damage reduced from 38 to 30.
      - *The damage of the 3-action shoot ability is actually just a x1.5 damage copy from the Snapshot ability, so no resources were changed for this effect.*

### 0.5

- Staff & Wand Item Abilities
  - **Wand of Whirlpools** - Added as infusion, cost 4. Once per battle restriction removed. Cooldown set to 4.
  - **Dirge of the Damned** - Once per battle restriction removed. Cooldown set to 5.
    - *This ability has a built-in reset mechanic, but I still want it to recharge on its own. The unit version of the spell is unchanged.*
- Infusions
  - Head
    - **Demoralizing Vision** - Cost reduced from 3 to 2.
    - **Terrifying Aura** - 3 cost. Same as ring infusion.
    - **Judgement Aura** - 3 cost. Applies condemned to adjacent enemies.
  - Legs
    - **Fleeting** - 1 cost. Hero isn't stopped by enemy zone of control.
  - Ring
    - **Natural Regeneration** - Cost increased from 3 to 4.
      - *Done to maintain parity with the Silver Seas patch notes where the premade item Ring of Regeneration's tier was increased from 2 to 3.*
    - **Frenzy** - 2 cost.
    - **Killing Momentum** - 2 cost.
  - Amulets & Misc Items
    - **Swindler's Luck** - 5 cost. Gives +15% crit chance.
    - **10% Magic Damage** - 1 cost. Magic damage increase.
    - **10% Melee Damage** - 1 cost. Melee damage increase.
    - **10% Ranged Damage** - 1 cost. Ranged (missile) damage increase.
      - *These are all 1 cost because of the precedent set by the Locket of Channeling, a tier 2 item that gives +10 combat casting points and now also gives +10% magic damage. Since the +10 combat casting point infusion already exists and costs 2, to recreate the item the damage passive must by necessity only cost 1. I personally don't think I like having flat damage increases here at such low cost, but my goal is to allow recreating any existing items via the item forge, which means adding these infusions as they are now.*
    - **Halo of Nekron** - 5 cost. Weakening aura and gives strengthened to the wearer.
    - **Fiery Rebirth** - 5 cost. Revive after 1 turn, dealing fire damage to nearby enemy units.
  - Melee Weapons
    - **All for One** - 2 cost. At the start of combat, gain defense and resistance for each adjacent friendly unit.
    - **One for All** - 3 cost. Adjacent friendly units gain +20% damage.

### 0.4

- Staff & Wand Item Abilities
  - **Summon Spirit Hawk** - Cost reverted to 1.
    - *(This infusion is used by both staffs and wands, where many other abilities used by both have two seperate infusions allowing for different point costs depending on the item. For parity, this infusion should be 1 cost on staffs and 2 on wands. Reverting to 1 cost for the time being.)*
- Fixes
  - Fixed wands also using the incorrect Raise Undead ability. Only the premade wand used the item version of the spell, both of the item forge infusions used the necromancer's version from the tome of necromancy.
  - Fixed Raise Undead action cost from full action to single use.
  - Fixed infusion name for Torso Magic Crit Chance.
  - Fixed Lucky Ring infusion description.

### 0.3

- New Infusions
  - Armor
    - **Torso 20% Magic Crit Chance** - 2 cost.
    - **Torso 10% Magic Crit Chance** - 1 cost.
    - **Torso 10% Melee Crit Chance** - 1 cost.
    - **Torso 20% Melee Crit Chance** - 2 cost.
    - **Torso 10% Ranged Crit Chance** - 1 cost.
    - **Torso 20% Ranged Crit Chance** - 2 cost.
    - **Torso Quill Hide** - 1 cost. Applies bleeding to melee attackers.
    - **Torso Charge Resistance** - 2 cost. Gives charge resistance, countered by heavy charge.
    - **Torso Obscured** - 4 cost. Gives 40% accuracy penalty to ranged attackers.
    - **Torso Phase** - 2 cost. Gives the Phase ability, full action leaves one point teleport.
    - **Head Ignore 1 Status Resistance** - 1 cost. Attacks ignore 1 status resistance.
    - **Head Ignore 2 Status Resistance** - 2 cost. Attacks ignore 2 status resistance.
    - **Head Ignore 3 Status Resistance** - 3 cost. Attacks ignore 3 status resistance.
    - **Head Demoralizing Vision** - 3 cost. Melee attacks have a chance at gaining Remorsed.
    - **Head Brave** - 1 cost. Lose 50% less morale.
    - **Head Control Loss Immunity** - 2 cost. Gain immunity to loss of control effects.
    - **Legs Fiery Wake** - 2 cost. Ignites flammable obstacles and grants immunity to Burning.
    - **Legs Freedom of Movement** - 2 cost. Grants immunity to Slowed and Immobilized.
    - **Legs Pass Through** - 2 cost. Grants the ability to move through obstacles.
  - Amulets & Misc Items
    - **Amulet HP +10** - 2 cost.
    - **Amulet Cloud in a Bottle** - 2 cost. Free action ability to push units back and apply wet.
  - Rings
    - **Opportunist** - 1 cost. Gives +30% damage to retaliation attacks.
    - **Lucky Ring** - 1 cost. Gives +5% crit chance.
    - **Natural Regeneration** - 3 cost. Gives Natural Regeneration, healing 10% hp per turn in combat and 10 hp per turn in the world map.
    - **Life Steal** - 3 cost. Gives life steal on attacks.
    - **Lightning Immunity** - 5 cost.
    - **Blight Immunity** - 5 cost.
    - **Fire Immunity** - 5 cost.
    - **Frost Immunity** - 5 cost.
    - **Spirit Immunity** - 5 cost.
    - **Morale Immunity** - 5 cost. Gives immunity to morale status effects.
- Fixes
  - Fix staves using a different Raise Undead ability than wands.
  - Fix Summon Spirit Hawk infusion cost, is now properly 2 cost.

### 0.2

- Fixes
  - Fixed broken tag links in filter for % damage infusions, now correctly prevents applying a 10% and 20% damage infusion to the same item.
  - Fixed ranged damage infusion cost, from 1 to the correct value of 2.

### 0.1

- Staff & Wand Item Abilities
  - **Spawn Hatchling Ability** - Once per battle restriction removed. Action cost set to single. Cooldown set to 4.
  - **Summon Spider Ability** - Once per battle restriction removed. Action cost set to single. Cooldown set to 4.
  - **Summon Spider Monarch** - Once per battle restriction removed. Cooldown set to 5.
  - **Cryptblade** - Cooldown increased to 3.
  - **Summon Spirit Hawk** - Infusion cost increased to 2. Once per battle restriction removed. Action cost set to single. Cooldown set to 4.
  - **Heal** - Once per battle restriction removed. Cooldown set to 2.
  - **Mass Heal** - Once per battle restriction removed. Cooldown set to 3.
  - **Raise Undead** - Once per battle restriction removed. Cooldown set to 3.
  - **Polymorph** - Once per battle restriction removed. Cooldown set to 3.
  - **Resurrection** - Once per battle restriction removed. Cooldown set to 4.
  - **Domination** - Once per battle restriction removed. Cooldown set to 4.
  - **Wand of Fire Breath** - Once per battle restriction removed. Cooldown set to 2.
    - *(This only affects the premade Wand of Fire Breath. The infusion variants already worked this way, this just changes the premade item to parity.)*
  - **Summon Rose Knight** - Once per battle restriction removed. Cooldown set to 5.
  - **Summon Umbral Demon** - Once per battle restriction removed. Cooldown set to 4.
    - *(Cooldown set to 4 instead of 5 because it can summon units between tier 2 and 4, unlike Rose Knight or Spider Monarch.)*
  - **Hysteria Storm** - Once per battle restriction removed. Cooldown set to 4.
    - *(Only affects the item forge infusion ability, the unit ability is unchanged.)*
- Dual Wield Weapons
  - **Pistol and Sword** - Fire Magelock ability range increased to 4.
    - *(Compared to the Sword and Crossbow weapons, the pistol has less range, a 1 turn cooldown, and less damage in exchange for 50% armor pen. I think this is a bit much, so the range was bumped to match the offhand crossbows.)*
- New Infusions
  - **Quickloader** - 1 cost. A new infusion for the Pistol and Sword and Breachgun and Axe weapons that reduces the cooldown of their firearm abilities by 1. This reduces the pistol cooldown to 0, removing it entirely.
  - **Cryptblade** - 5 cost. A new infusion for misc items that gives the Cryptblade's effect from the removed Shadow rite.
  - **Torso 10% Melee Damage** - 1 cost. Melee variant of the magic damage infusion.
  - **Torso 20% Melee Damage** - 2 cost. Melee variant of the magic damage infusion.
  - **Torso 10% Ranged Damage** - 1 cost. Ranged (missile) variant of the magic damage infusion.
  - **Torso 20% Ranged Damage** - 2 cost. Ranged (missile) variant of the magic damage infusion.
  - **Head 10% Magic Damage** - 2 cost. Magic damage increase for the head slot.
  - **Head 10% Melee Damage** - 2 cost. Melee damage increase for the head slot.
  - **Head 10% Ranged Damage** - 2 cost. Ranged (missile) damage increase for the head slot.
