[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/AngleCondition.java)

[Modifier](Modifiers) condition: `angle`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` |



# Description:

Passes if the location angle is equal/less/more than the defined value to the other location (does not support caster-checked `modifiers`).


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `operator` - [Operator](Modifiers#operator)
- `angle` - Double
```yml
- angle (operator)(angle) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
