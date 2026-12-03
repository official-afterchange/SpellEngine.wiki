[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/targeted/RiptideSpell.java)

```yml
spell-class: ".targeted.RiptideSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Causes the entity to play the Riptide animation for a specified duration of time.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `duration` | Duration specified in ticks before the Riptide animation ends. Set to 0 to define an infinite duration. | Integer | `40` |



# Example:

```yml
RiptideSpell:
    spell-class: ".targeted.RiptideSpell"
    duration: 40
```
