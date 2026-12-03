[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/passive/GrindstoneListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `grindstone`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player puts an item in a grindstone slot.



## [String Format](PassiveSpell#string-format-trigger) Options:

Each argument is optional and may be `any` or a pipe-separated (`|`) list of items using the [[Magic Item String]] format.
```yml
triggers:
    - grindstone (upperItems) (lowerItems) (resultItems)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
