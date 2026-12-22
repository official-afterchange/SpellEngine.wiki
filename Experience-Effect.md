[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spelleffects/effecttypes/ExperienceEffect.java)

```yml
effect: experience
```




# Description:

Fake the change in experience level and/or progress for the player target of the effect.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `level` | The experience level shown to the player. Their real level does not change. | Integer |  |
| `progress` | How full the experience bar is, from `0` to `100`. | Integer |  |
| `reset` | Shows the player's real level and progress again, undoing a previous fake change. | Boolean | `false` |



# Example:

```yml
effects:
  - position: caster
    effect: experience
```
