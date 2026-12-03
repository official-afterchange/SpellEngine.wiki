[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/OwnedLoopActiveCondition.java)

[Modifier](Modifiers) condition: `ownedloopactive`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks if the target currently has a loop active that was cast by the caster.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `loop` - [`LoopSpell`](LoopSpell) internal name
```yml
- ownedloopactive (loop)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
