[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/PotionEffectCondition.java)

[Modifier](Modifiers) condition: `potioneffect`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the entity has an active potion effect that matches.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `effect` - [Effect type](Registry#potion-effect-type)
- `operator` - If `potency` is specified this determines comparison. [Operator](Modifiers#operator)
- `potency` - Integer
```yml
- potioneffect (effect)(operator)(potency) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
