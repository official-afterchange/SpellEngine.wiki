[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spelleffects/effecttypes/BlockBreakEffect.java)

```yml
effect: blockbreak
```




# Description:

Block break cracking.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `range` | Display range. | Integer | `32` |
| `stage` | Breaking stages follow the interval `[0,9]`, and values outside that range reset the cracking overlay. | Integer | `0` |
