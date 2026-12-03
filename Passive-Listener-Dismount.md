[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/passive/DismountListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `dismount`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever the caster dismounts from an entity.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional, but it may be a comma-separated list of [Entity Types](Registry#entity-type).
```yml
triggers:
    - dismount (types)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
