# NOTICE
This wiki page is more than likely NOT up-to-date. You are encouraged to look at the source code for [cf_include.inc](https://github.com/SupremeSpookmaster/Chaos-Fortress/blob/main/addons/sourcemod/scripting/include/cf_include.inc) and read all of the forwards and natives there instead.

### This wiki page outlines all of *Chaos Fortress*' forwards and natives, alongside descriptions of what they do and how they are intended to be used. 
**NOTICE: In order to use any of these, you must `#include <cf_include>`.**

<details>
<summary>
Natives
</summary>

`CF_GetRoundState()` - Returns an **int** based on the round state. 0: Pre-Game, 1: Round is Active, 2: Round Has Ended. Useful if you want to write an ability (especially a passive one) which is only active while the round is active.

`CF_GetKillstreak(int client)` - Returns an **int** equal to the chosen client's current killstreak, AKA the number of kills they have scored in their current life. Used internally for killstreak announcements, but could likely be used in some creative ways for ability plugins.
- `client` - **int value**. The client whose killstreak to retrieve.

`CF_SetKillstreak(int client, int kills, int killer)` - Sets the chosen client's killstreak, AKA the number of kills they have scored in their current life. Used internally for killstreak announcements, but could likely be used in some creative ways for ability plugins.
- `client` - **int value**. The client whose killstreak to set.
- `kills` - **int value**. The client's new killstreak.
- `killer` - **int value**. The player who scored the kill to update this killstreak. Used internally to announce the end of a long killstreak.

`CF_GetM2Status(int client)` - Returns a **bool** regarding whether or not the chosen client was holding their alt-fire key during the previous frame. Used internally to detect button presses.
- `client` - **int value**. The client whose alt-fire to check.

`CF_GetM3Status(int client)` - Returns a **bool** regarding whether or not the chosen client was holding their special attack key during the previous frame. Used internally to detect button presses.
- `client` - **int value**. The client whose special attack to check.

`CF_GetReloadStatus(int client)` - Returns a **bool** regarding whether or not the chosen client was holding their reload key during the previous frame. Used internally to detect button presses.
- `client` - **int value**. The client whose reload to check.

</details>

<details>
<summary>
Forwards
</summary>

***CF_OnTakeDamageAlive and CF_OnPlayerRunCmd both have multiple forwards, all with the same variables. For the sake of organization, I will only list these variables once.***

`CF_OnTakeDamageAlive_Pre(int victim, int attacker, int inflictor, float damage, int damagetype, int weapon, float damageForce[3], float damagePosition[3], int damagecustom)` - Called whenever a player takes damage, before any modifications have been made. You may return an **Action** to alter the behavior of the damage instance (Plugin_Continue to change nothing, Plugin_Changed if you changed a variable such as the damage, Plugin_Handled or Plugin_Stop to prevent the damage from occurring entirely). **To keep things organized, use this in conjunction with the other CF_OnTakeDamageAlive forwards instead of the normal OnTakeDamageAlive SDKHook.**
- `victim` - **int value**. The player who took damage.
- `attacker` - **int value**. The player who dealt damage.
- `inflictor` - **int value**. The entity which inflicted the damage (EX: Engineer's sentry gun in vanilla TF2).
- `damage` - **float value**. The damage dealt.
- `damagetype` - **int value**. The type of damage dealt, such as `DMG_BLAST`.
- `weapon` - **int value**. The weapon which dealt the damage.
- `damageForce` - **float vector**. The force of the damage dealt, used for calculating ragdoll velocity.
- `damagePosition` - **float vector**. The position from which `damageForce` is applied to ragdolls.
- `damagecustom` - **int value**. Custom damage types, such as `DMG_BACKSTAB`.

`CF_OnTakeDamageAlive_Bonus(ALL OF THE SAME VARIABLES AS CF_OnTakeDamageAlive_Pre())` - Called whenever a player takes damage, after CF_OnTakeDamageAlive_Pre(). **This is where you should put your damage bonuses, such as "during X event, this character deals Y% more damage".**

`CF_OnTakeDamageAlive_Resistance(ALL OF THE SAME VARIABLES AS CF_OnTakeDamageAlive_Pre())` - Called whenever a player takes damage, after CF_OnTakeDamageAlive_Pre() and CF_OnTakeDamageAlive_Bonus(). **This is where you should put your damage penalties, such as "during X event, this character takes Y% less damage".**

`CF_OnTakeDamageAlive_Post(ALL OF THE SAME VARIABLES AS CF_OnTakeDamageAlive_Pre())` - Called whenever a player takes damage, after all of ***Chaos Fortress***' other damage forwards. **This is where you should put anything that depends on damage dealt, such as "this character gains 1 imaginary resource for every 20 points of damage dealt".**

`CF_OnPlayerRunCmd(int client, int &buttons, int &impulse, int &weapon)` - Called whenever a player runs a command. You may return an **Action** to alter the behavior of the command (Plugin_Continue to change nothing, Plugin_Changed if you changed a variable such as the buttons pressed, Plugin_Handled or Plugin_Stop to prevent the command from occurring entirely). **To keep things organized, use this in conjunction with the other CF_OnPlayerRunCmd forwards in your ability plugins instead of the normal OnPlayerRunCmd forward.**
- `client` - **int value**. The client who ran the command.
- `buttons` - **int value**. The buttons involved in this command.
- `impulse` - **int value**. Copyback buffer containing the current impulse command.
- `weapon` - **int value**. Entity index of the new weapon held by the player, 0 if weapon was not swapped.

`CF_OnPlayerM2(ALL OF THE SAME VARIABLES AS CF_OnPlayerRunCmd())` - Called whenever a player presses their alt-fire button. Useful for custom abilities which do something on M2 but do not use ***Chaos Fortress***' built-in ability system.

`CF_OnPlayerM3(ALL OF THE SAME VARIABLES AS CF_OnPlayerRunCmd())` - Called whenever a player presses their special attack button. Useful for custom abilities which do something on M3 but do not use ***Chaos Fortress***' built-in ability system.

`CF_OnPlayerReload(ALL OF THE SAME VARIABLES AS CF_OnPlayerRunCmd())` - Called whenever a player presses their reload button. Useful for custom abilities which do something on reload but do not use ***Chaos Fortress***' built-in ability system.

`CF_OnKillstreakChanged(int client, int kills)` - Called when a player's ***Chaos Fortress*** killstreak is changed. Is only called for each player once every 0.2s to prevent infinite loops from occurring if the killstreak is changed via `CF_SetKillstreak()` in this forward.
- `client` - **int value**. The client whose killstreak was changed.
- `kills` - **int value**. The new killstreak.