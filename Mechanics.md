## BookGUIMechanic
This mechanic allows you to open a BookGUI for a player.

> [!NOTE]
> Requires an entity targeter that returns a player

> [!TIP]
> Supports Mythic Placeholders, Adventure and PAPI

> [!WARNING]
> Doesn't support Math

**Arguments**
* contents - Contents of the BookGUI
* title - Title of the book item
* author - Author of the book item

**Example**

`- bookgui{contents="Hello";title="welcome to the server";author="server owner"}`


## EvaluateMechanic
Evaluates a math or boolean expression and returns the result in the <scope.var.expression_result> variable

> [!NOTE]
> Requires an entity targeter, the entity is which to parse the papi placeholders for, if a no player entity is returned the skill will cast and parse the placeholders for the "null" player.

> [!TIP]
> Supports Math, Mythic Placeholders and PAPI

**Arguments**
* expression - The expression to evaluate
* scope - The scope of the variable result

**Example**

  `- evaluate{expression=2+3+4<2+99 || 4*4^2>99 } @NearestPlayer{r=10} ~onSpawn`

  `- msg{m="expr is false"} @trigger ~onInteract ?variableEquals{var=caster.expression_result;val=0.0}`

  `- msg{m="expr is true"} @trigger ~onInteract ?variableEquals{var=caster.expression_result;val=1.0}`

  `- msg{m="var = <caster.var.expression_result>"} @trigger ~onInteract`


## HideChatMechanic
This mechanic hides all the chat messages for a specific player for a duration

> [!NOTE]
> Requires an entity targeter, if that targeter doesn't return a player the mechanic will not cast

> [!TIP]
> Supports Mythic Placeholders, Adventure and PAPI

> [!TIP]
> If the player has the permission alchemist.bypasshiddenchat they will still be able to see chat messages

> [!CAUTION]
> This will not persist across server restarts

**Arguments**
* duration - how long to keep the chat hidden for, in ticks

**Example**

`- hidechat{duration=200}`


## MirrorPlayerSkinMechanic
This mechanic replaces the mob's disguise with the skin that the player looking at it is wearing. In case of multiple players, the mob will have a different skin disguise for each player

> [!NOTE]
> Requires no targeter

> [!WARNING]
> Requires LibsDisguises

**Example**

`- mirrorplayerskin`

## OpenChestMechanic
This mechanic sends a packet mimicking a player opening a chest to the player's client, thus the chest appears to be open as if another player was opening it.

> [!NOTE]
> Requires a location targeter

> [!WARNING]
> Requires ProtocolLib

**Arguments**
* action - Whether to open or close the chest, can only be "open" or "close"
* audience - An entity targeter that returns the players to send the packet for

**Example**

`- openchest{action="open";audience=@pir{r=100}}`


## PrimedTntMechanic
Spawns a PrimedTnT

> [!NOTE]
> Requires a location targeter

**Arguments**
* break - boolean, if the primed tnt should break blocks
* damage - boolean, if the primed tnt should deal damage to nearby entities
* fuse - how long should the primedtnt's fuse last for, in ticks

**Example**

`- primedtnt{break=false;fuse=80;damage=true}`


## SetWorldBorderMechanic
Sets a world border for a player, the center of the border is the origin of this skill

> [!NOTE]
> Requires an entity targeter that returns a player

> [!TIP]
> The arguments radius, time, damageAmount, damageBuffer, warningTicks, warningDistance support Mythic Placeholders

**Arguments**
* radius - The radius of the border
* cancelOnQuit - boolean, if the border should disappear
* remove - boolean, if true this will remove the existing world border
* time - The time the border will last for, in ticks
* damageAmount - The amount of damage the border will deal if outside of it
* damageBuffer - The amount of blocks a player may safely be outside the border before taking damage.
* warningTicks - The warning time that causes the screen to be tinted red when a contracting border will reach the player within the specified time.
* warningDistance - The warning distance that causes the screen to be tinted red when the player is within the specified number of blocks from the border.

**Example**

`- setworldborder{r=5;coq=false;time=20}`


## SlerpRotateMechanic
This mechanic sends a packet mimicking a player opening a chest to the player's client, thus the chest appears to be open as if another player was opening it.

> [!NOTE]
> Requires no targeter but the **CASTER HAS TO BE A DISPLAY ENTITY**

> [!TIP]
> All arguments except "mode" support Mythic Placeholders

**Arguments**
* x - Rotation on the X axis in degrees
* y - Rotation on the Y axis in degrees
* z - Rotation on the Z axis in degrees
* time - Time to complete the rotation, in ticks
* loops - How many times to loop the rotation
* mode - SET or ADD

**Example**

`- slerprotate{x=90;y=90;z=90;mode=add;ticks=200;loops=1}`


## StringBuilderMechanic
This uses reflection in order to allow you to invoke java's StringBuilder methods to manipulate mythic String variables, this is a mechanic for advanced users.

> [!NOTE]
> Requires no targeter

> [!WARNING]
> This uses reflection thus the operations may be performance heavy

**Arguments**
* string - Supports Mythic Variables, the String variable to manipulate
* var - The variable to place the result of the operation 
* action - The method(s) to invoke, split by "." This is an ordered operation.

**Example**

`- stringbuilder{string=Hello;var=greeting;action=append(java.lang.String World!),reverse()}`

The example will place the text "!dlroWolleH" in the skill scoped <skill.var.greeting> variable

