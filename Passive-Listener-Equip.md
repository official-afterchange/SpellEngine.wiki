[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/passive/EquipListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `equip`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `false` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player equips their armor. The trigger activates for non-players as well.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional, but it may be a pipe-separated (`|`) list of items in the [[Magic Item String]] format.
```yml
triggers:
    - equip (items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
