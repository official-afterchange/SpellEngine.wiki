[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/targeted/EntitySilenceSpell.java)

```yml
spell-class: ".targeted.EntitySilenceSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that toggles mob sounds.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `target-state` | [Boolean State](Other-Data-Types#boolean-state) | `"toggle"` |



# Example:

```yml
sound:
    spell-class: ".targeted.EntitySilenceSpell"
    range: 20
    target-state: toggle
    can-target: nonplayers
```
