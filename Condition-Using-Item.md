[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/UsingItemCondition.java)

[Modifier](Modifiers) condition: `usingitem`




# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` (not needed) |



# Description:

Passes if the item specified is being actively "used" or consumed. If no item is specified, it passes for any item.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `item` - Optional [[Magic Item String]]
```yml
- usingitem (item) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
