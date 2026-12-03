[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spelleffects/effecttypes/FireworksEffect.java)

```yml
effect: experience
```




# Description:

Fake the change in experience level and/or progress for the player target of the effect.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `level` |  | Integer |  |
| `progress` | `[0, 100]` | Integer |  |
| `reset` |  | Boolean | `false` |



# Example:

```yml
effects:
  - position: caster
    effect: experience
```
