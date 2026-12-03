[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/targeted/CollisionSpell.java)

```yml
spell-class: ".targeted.CollisionSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that sets entity collision.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `target-state` | [Boolean State](Other-Data-Types#boolean-state) | `toggle` |



# Example:

```yml
collision:
    spell-class: ".targeted.CollisionSpell"
    range: 20
    target-state: toggle
    can-target: nonplayers
```
