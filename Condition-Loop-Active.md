[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/LoopActiveCondition.java)

[Modifier](Modifiers) condition: `loopactive`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks if the target currently has a loop active in the spell specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `loop` - [`LoopSpell`](LoopSpell) internal name
```yml
- loopactive (loop)(operator)(amount) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
