[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/PulserActiveCondition.java)

[Modifier](Modifiers) condition: `pulseractive`




# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks how many pulsers the target has.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `pulser` - [`PulserSpell`](PulserSpell) internal name
- `operator` - Optional [operator](Modifiers#operator)
- `value` - Optional integer value
```yml
- pulseractive (pulser)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
