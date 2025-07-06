## BookGUIMechanic
This mechanic allows you to open a BookGUI for a player.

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

> [!TIP]
> Supports Math, Mythic Placeholders and PAPI

**Arguments**
* expression - The expression to evaluate
* scope - The scope of the variable result

**Example**

  `- evaluate{expression=2+3+4<2+99 || 4*4^2>99 } @NearestPlayer{r=10} ~onSpawn`

  `- msg{m="expr is false"} @trigger ~onInteract ?variableEquals{var=caster.result;val=0.0}`

  `- msg{m="expr is true"} @trigger ~onInteract ?variableEquals{var=caster.result;val=1.0}`

  `- msg{m="var = <caster.var.result>"} @trigger ~onInteract`



