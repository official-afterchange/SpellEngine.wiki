[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spelleffects/effecttypes/SwingHandEffect.java)

```yml
effect: swinghand
```




# Description:

Force an entity to swing one of their hands.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `hand` | Which hand swings. | `mainhand` or `offhand` | `mainhand` |



# Example:

```yml
swing_hand:
    spell-class: ".instant.DummySpell"
    effects:
        swing:
          position: caster
          effect: swinghand
```
