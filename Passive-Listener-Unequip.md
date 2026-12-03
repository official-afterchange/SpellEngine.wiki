[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/passive/UnequipListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `unequip`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `false` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player removes their armor. The trigger activates for non-players as well.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a pipe-separated (`|`) list of items in the [[Magic Item String]] format.
```yml
triggers:
    - unequip (items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
