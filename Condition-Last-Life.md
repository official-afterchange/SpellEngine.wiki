[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/LastLifeCondition.java)

[Modifier](Modifiers) condition: `lastlife`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks the ticks lifetime of the player's previous life.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `operator` - [Operator](Modifiers#operator)
- `value` - Integer - server ticks
```yml
- lastlife (operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
