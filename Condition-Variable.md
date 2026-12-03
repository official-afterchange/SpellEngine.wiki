[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/VariableCondition.java)

[Modifier](Modifiers) condition: `variable`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (checks caster's `modifiers`) |



# Description:

Checks the player's variable.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `varName` - [Variable](Variables) name
- `operator` - [Operator](Modifiers#operator)
- `value` - Double value or [variable](Variables) name
```yml
- variable (varName)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
