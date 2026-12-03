[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/passive/WorldChangeListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `worldchange`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player teleports to another world.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a comma-separated list of world names.
```yml
triggers:
    - worldchange (worlds)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
