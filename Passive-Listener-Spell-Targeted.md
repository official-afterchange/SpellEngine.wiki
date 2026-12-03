[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/passive/SpellTargetedListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `spelltargeted`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity has been targeted by another entity with a spell.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a string-based [Spell Filter](Spell-Filter#legacy-string).
```yml
triggers:
    - spelltargeted (filter)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
