Sounds are a very important aspect of any character. They communicate valuable information about the context of the game and the character's personality, on top of making the game feel more lively. Thusly, sounds were one of the first things we sought to establish in ***Chaos Fortress***.

### This wiki page outlines all of the officially-supported sound options you can place in your config, as well as how you can customize them.

# *Sound Options*
`sound_spawn` - Plays when the character respawns under ordinary circumstances.

`sound_spawn_angry` - Plays when the character spawns and is "angry". Characters become "angry" if the player has a poor K/D/A, or their team is losing by a wide margin. Defaults to `sound_spawn` if left blank.

`sound_spawn_happy` - Plays when the character spawns and is "happy". Characters become "happy" if the player has a very good K/D/A, or their team is winning by a wide margin. Defaults to `sound_spawn` if left blank.

`sound_spawn_intro` - Plays when the character spawns for the first time. Defaults to `sound_spawn` if left blank.

`sound_killed` - Plays when the character is killed.
- `sound_killed_(character config name here)` - Plays when the character is killed by a specific other character. Takes priority over `sound_killed`. See ***[Sound Variables](https://github.com/SupremeSpookmaster/Chaos-Fortress/wiki/Sounds#sound-variables)*** for more details.
- `sound_suicide` - Plays when the player accidentally kills themselves. Takes priority over `sound_killed` and `sound_killed_character` and `sound_killed_(character config name here)`.

`sound_kill` - Plays when the character scores a kill.
- `sound_kill_(character config name here)` - Plays when the character kills a specific other character. Takes priority over `sound_kill`. See ***[Sound Variables](https://github.com/SupremeSpookmaster/Chaos-Fortress/wiki/Sounds#sound-variables)*** for more details.

`sound_assist` - Plays when the character scores an assist.

`sound_replace` - These sounds replace all of the character's class dialogue, like FF2's `catch_phrase`.
- `sound_replace_specific_sound` - Functions the same as sound_replace, but only if a *specific* class dialogue is triggered. Useful for custom objective-related dialogue. Takes priority over `sound_replace`. See ***[Sound Variables](https://github.com/SupremeSpookmaster/Chaos-Fortress/wiki/Sounds#sound-variables)*** for more details.

`sound_bighit` - Plays if the character survives taking a huge amount of damage. Has an extra variable which can be configured to determine the specific minimum required amount of damage which triggers this. See ***[Sound Variables](https://github.com/SupremeSpookmaster/Chaos-Fortress/wiki/Sounds#sound-variables)*** for more details.

`sound_ultimate_ready` - Plays when this character's Ultimate Ability is ready.

`sound_ultimate_activation` - Plays when this character uses their Ultimate Ability. Takes precedence over `sound_ultimate_activation_friendly`, `sound_ultimate_activation_hostile`, and `sound_ultimate_activation_self`.

`sound_ultimate_activation_friendly` - Plays only to friendly players when this character uses their Ultimate Ability.

`sound_ultimate_activation_hostile` - Plays only to enemies when this character uses their Ultimate Ability.

`sound_ultimate_activation_self` - Plays only to the user when this character uses their Ultimate Ability.

`sound_ultimate_react_friendly` - Plays when a nearby ally uses their Ultimate Ability.
- `distance` - Only trigger this sound if the Ultimate Ability was activated within X hammer units of this character. See ***[Sound Variables](https://github.com/SupremeSpookmaster/Chaos-Fortress/wiki/Sounds#sound-variables)*** for more details.

`sound_ultimate_react_hostile` - Plays when a nearby enemy uses their Ultimate Ability. 
- `distance` - Only trigger this sound if the Ultimate Ability was activated within X hammer units of this character. See ***[Sound Variables](https://github.com/SupremeSpookmaster/Chaos-Fortress/wiki/Sounds#sound-variables)*** for more details.

`Custom Sounds` - ***Chaos Fortress*** supports custom sound cues. You can trigger them under your own custom circumstances in your plugin with CF_PlayRandomSound().

# *Sound Variables*
`level` - The sound level to use for this sound (1-255). ***Default: 100***

`source` - The source of the sound. ***Default: 0***
- `0` - Plays to everyone, but is local to the player. Can be used with `level` to control how far away the sound can be heard.
- `1` - Plays only to this character. This is forced for `sound_ultimate_activation_self` and cannot be changed.
- `2` - Plays only to friendly players, not including this player. This is forced for `sound_ultimate_activation_friendly` and cannot be changed.
- `3` - Plays only to hostile players. This is forced for `sound_ultimate_activation_hostile` and cannot be changed.

`volume` - The volume to use for this sound (min 0.0). ***Default: 1.0***

`channel` - The sound channel (SNDCHAN) to use for this sound. All Ultimate activation sounds are forced to `4` and cannot be changed. ***Default: 7 (SNDCHAN_VOICE)***
- `0` - SNDCHAN_AUTO
- `1` - SNDCHAN_BODY
- `2` - SNDCHAN_ITEM
- `3` - SNDCHAN_REPLACE
- `4` - SNDCHAN_STATIC
- `5` - SNDCHAN_STREAM
- `6` - SNDCHAN_USER_BASE
- `7` - SNDCHAN_VOICE
- `8` - SNDCHAN_VOICE_BASE
- `9` - SNDCHAN_WEAPON

`global` - If set to any value above 0, this sound will play at max volume to ALL players, regardless of where they are. This is enabled by default for all Ultimate activation sounds and must be manually disabled. ***Default: 0***

`chance` - The likelihood of this sound actually playing if it is triggered (0.0 - 1.0). ***Default: 1.0***

`specific_sound` - The specific sound file to replace with this sound if it plays. Used only by `sound_replace_specific_sound`. ***Default: N/A***

`damage_amount` - The minimum damage survived in one hit to trigger this sound. Used only by `sound_bighit`. ***Default: N/A***

`distance` - Used by `sound_ultimate_react_friendly` and `sound_ultimate_react_hostile` to determine the max range in which this character will react to the activation of Ultimate Abilities. ***Default: 800.0***

# *Examples*
<details>

**<summary>Basic Spawn Sounds Setup</summary>**

```
"sound_spawn"
{
     "1"     "chaos_fortress/john/spawn_neutral.mp3"
}

"sound_spawn_angry"
{
     "1"     "chaos_fortress/john/spawn_angry.mp3"
}

"sound_spawn_happy"
{
     "1"     "chaos_fortress/john/spawn_happy.mp3"
}

"sound_spawn_intro"
{
     "1"     "chaos_fortress/john/spawn_intro.mp3"
}
```

</details>

<details>

**<summary>Kill Sounds Setup</summary>**

```
"sound_kill"
{
     "chaos_fortress/john/kill_1.mp3"
     {
          "chance"     "0.66"
     }
     "chaos_fortress/john/kill_2.mp3"
     {
          "chance"     "0.66"
     }
}

"sound_kill_bob" //Triggered if this character kills a character with the CFG name "bob".
{
     "1"  "chaos_fortress/john/kill_bob.mp3"
}

"sound_killed"
{
     "1" "chaos_fortress/john/killed_1.mp3"
     "2" "chaos_fortress/john/killed_2.mp3"
}

"sound_killed_bob" //Triggered if this character is killed by a character with the CFG name "bob".
{
     "1"    "chaos_fortress/john/killed_bob.mp3"
}
```

</details>

<details>

**<summary>Sound Replacement Setup</summary>**

```
"sound_replace"
{
     "chaos_fortress/john/catch_replace.mp3" //10% chance to replace any given class dialogue from this character.
     {
          "chance"     "0.1"
     }
}

"sound_replace_specific_sound"
{
     "chaos_fortress/john/push_the_cart.mp3" //Guaranteed to replace "vo/medic_cartstaycloseoffense01.mp3" whenever it triggers.
     {
          "specific_sound"     "vo/medic_cartstaycloseoffense01.mp3"
     }
}
```

</details>

<details>

**<summary>Big Hit Setup</summary>**

```
"sound_bighit"
{
     "chaos_fortress/john/big_hit.mp3" //Play if he survives an attack that deals 200+ damage, or at least 75% of his HP.
     {
          "damage_amount"     "200" 
          "damage_proportion" "0.75"
     }
}
```

</details>

<details>

**<summary>Ultimate Ability Setup</summary>**

```
"sound_ultimate_ready"
{
     "1" "chaos_fortress/john/ultimate_ready.mp3"
}

"sound_ultimate_activation_hostile"
{
     "chaos_fortress/john/you_are_all_going_to_die_haha.mp3"
     {
          "global"     "1" 
          "level"     "120" 
     }
}

"sound_ultimate_activation_friendly"
{
     "chaos_fortress/john/they_are_all_going_to_die_haha.mp3"
     {
          "global"     "1"
          "level"     "120" 
     }
}

"sound_ultimate_activation_self"
{
     "chaos_fortress/john/i_am_going_to_kill_them_all_haha.mp3"
     {
          "level"     "120" 
     }
}

"sound_ultimate_react_friendly"
{
     "chaos_fortress/john/react_to_friendly_ult.mp3"
     {
          "distance"    "800.0"
     }
}

"sound_ultimate_react_hostile"
{
     "chaos_fortress/john/react_to_hostile_ult.mp3"
     {
          "distance"    "800.0"
     }
}
```

</details>