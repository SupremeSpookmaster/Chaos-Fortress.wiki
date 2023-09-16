### This page lists all of the abilities used to make each of the default characters in *Chaos Fortress.*
The majority of these abilities are universal, meaning they will work on any character regardless of whether or not it was specifically made for them. 

Certain abilities may be marked with the following symbol(s) to indicate important information:
 - ⚠️: This ability was specifically designed for one particular character. You are not recommended to use it on any other character(s); it will still work as intended if you decide to do so, you just won't have much control over specific details.
 - ❗: This ability WILL NOT work as intended (or in some cases, at all) on ANY character other than the one it was specifically made for. It is highly recommended that you instead either find a different ability or make your own.
 - ⏬: This is a held ability, and will only work as intended if placed in a held ability slot.

## Generic Abilities Pack (cf_generic_abilities)
This ability pack was designed to handle any and all common, or "generic", abilities, such as spawning weapons.
<details>

<summary>Click to view all abilities provided by cf_generic_abilities.</summary>

**Generic Weapon** (generic_weapon)

This ability gives the user a weapon. It is designed to work seamlessly with ***Chaos Fortress***' weapon spawning system, giving it additional functionality such as custom attribute support and ability activation when it attacks. 

This ability utilizes a custom sound slot: `sound_timed_weapon_removed_classname` is called when a timed weapon is unequipped, where classname is replaced with the classname of the weapon which was unequipped. So, for example, if we equip a timed weapon with the classname "tf_weapon_knife", this ability will trigger a sound slot titled `sound_timed_weapon_removed_tf_weapon_knife` when that weapon reaches its time limit and is unequipped.

```
"ability_X"
{
	"ability_name"		"generic_weapon"
			
	"slot"			""				//Ability activation slot.
			
	"classname"		""				//The weapon's classname.
	"index"			""				//The weapon's index.
	"level"			""				//The weapon's level. Purely cosmetic.
	"quality"		""				//The weapon's quality. Purely cosmetic.
	"weapon_slot"		""				//The weapon's slot. 0 is primary, 1 is secondary, 2 is melee.
	"reserve"		""				//Ammo held on reserve.
	"clip"			""				//Ammo in the clip.
	"attributes"		""				//The weapon's attributes.
	"visible"		""				//If set to 1, the weapon can be seen by players. Otherwise, it is invisible. The weapon will ALWAYS be visible to the user in first-person, set "model_override" to "models/empty.mdl" if you want it to be completely invisible to everybody.
	"unequip"		""				//When this weapon is spawned, should the weapon previously held in this weapon's slot be unequipped?
	"fire_ability"		""				//Optional ability name of the ability to activate when this weapon shoots.
	"fire_plugin"		""				//Optional plugin name of the ability to activate when this weapon shoots.
	"fire_sound"		""				//Optional sound slot (IE "sound_shoot_gun") as specified in "sounds" to use when this weapon shoots.
	"force_switch"		""				//Force the player to switch to this weapon? 0: No, anything else: yes.
        "duration"		""				//Optional weapon duration. If set to anything above 0.0, the weapon will be automatically unequipped after this much time has passed.
			
	"custom_attributes"					//Custom attributes support. Put all of your custom attributes in this section.
	{
		"my_custom_attribute"		"my_custom_value"
	}
			
	"plugin_name"		"cf_generic_abilities"
}
```

**Generic Conditions** (generic_conditions)

This ability simply applies [TF2 conditions](https://wiki.teamfortress.com/wiki/Cheats) to the client.
```
"ability_X"
{
	"ability_name"		"generic_conditions"
			
	"slot"			""				//Ability activation slot.
			
	"conds"			""				//Conditions to be applied, as well as their durations, separated by semicolons as such: condition ; duration ; condition ; duration, etc etc.
			
	"plugin_name"		"cf_generic_abilities"
}
```

**Generic Cooldown** (generic_cooldown)

This ability forces a cooldown on a given ability slot. Useful for if you need to block a certain ability slot while another one is active, or if you want an ability with a global cooldown.
```
"ability_X"
{
	"ability_name"		"generic_cooldown"		//Ability activation slot.
			
	"slot"			""
			
	"cd_slot"		""				//Ability slot to place on cooldown. 1 for ult, 2 for M2, 3 for M3, 4 for reload. Defaults to cf_abilitytype_custom.
	"override"		""				//If set to anything other than 0, this will override whatever the chosen slot's current cooldown is.
	"duration"		""				//Cooldown duration.
	"delay"			""				//If set to anything other than 0, the cooldown is delayed by one frame so this doesn't interfere with other cooldown application sources.
			
	"plugin_name"		"cf_generic_abilities"
}
```
</details>

## Sound Pack (cf_soundpack)
This is a very small ability pack created for the sole purpose of changing the sound level of a specific sound produced by the character using it or their weapon.
<details>

<summary>Click to view all abilities provided by cf_soundpack.</summary>

**Sound Level** (soundpack_level)

This ability passively changes the sound level and volume of a specified sound produced by the character using it. This is very useful on characters who have weapons which are too loud in-game, such as Mercenary's assault rifle which was so loud it broke the game's audio if more than two were firing it at the same time in close proximity.

```
"ability_X"
{
	"ability_name"		"soundpack_level"
			
	"slot"			""				//Ability activation slot, completely irrelevant to this ability and does nothing.

	"sound"			""				//The sound to detect, IE "weapons/shoot_smg.wav"
	"level"			""				//The sound level to apply (0-255, 100 is default).
	"volume"		""				//The volume to apply (0.0-1.0, 1.0 is default).
			
	"plugin_name"		"cf_soundpack"
}
```

</details>

## Mercenary (cf_mercenary)
This ability pack manages all abilities which were made specifically for Mercenary.

<details>

<summary>Click to view all abilities provided by cf_mercenary.</summary>

⏬ **Sprint** (merc_sprint) ⏬

Allows the user to sprint while active. This ability utilizes two custom sound slots: `sound_merc_sprint_start` is used when the sprint begins, and `sound_merc_sprint_end` is used when the sprint ends.

```
"ability_X"
{
	"ability_name"		"merc_sprint"
			
	"slot"			""				//Ability activation slot. REMINDER: THIS IS A HELD ABILITY! It does NOTHING if it is not placed in a held ability slot.
	
	"max_duration"		""				//The max duration the sprint can be used.
	"cooldown"		""				//Cooldown duration per second of use.
	"min_cd"		""				//Minimum cooldown duration.
	"max_cd"		""				//Maximum cooldown duration.
	"potency"		""				//Speed bonus attribute used.
			
	"plugin_name"		"cf_mercenary"
}
```

**Frag Grenade** (merc_frag)

Throws a grenade launcher pipe after a very short delay, with specified velocity and damage. This ability utilizes one custom sound slot: `sound_merc_grenade` is used when the grenade is actually thrown.

```
"ability_X"
{
	"ability_name"		"merc_frag"
			
	"slot"			""				//Ability activation slot.

	"damage"		""				//Damage dealt.
	"velocity"		""			        //Throw velocity.
        "is_jarate"		""				//This is only used by Mercenary and will only work as intended on sniper class characters, set it to 0 for any other character. Gives the character a Festive Jarate and then immediately forces them to throw it, to simulate the act of throwing a grenade. If you REALLY want to use this, copy Mercenary's "generic_weapon_frag" into your config's abilities section.
			
	"plugin_name"		"cf_mercenary"
}
```

</details>