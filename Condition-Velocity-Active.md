[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/VelocityActiveCondition.java)

[Modifier](Modifiers) condition: `velocityactive`




# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the entity is in the air because its velocity was changed by the specified [`VelocitySpell`](VelocitySpell).


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `spell` - [`VelocitySpell`](VelocitySpell) internal name
```yml
- velocityactive (spell) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
