[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/instant/VelocitySpell.java)

```yml
spell-class: ".instant.VelocitySpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `true` |



# [Spell Effect Positions](Spell-Effects#effect-positions):

* `special` - Plays the effect at the target's location every tick as they jump.



# Description:

Instant spell. A spell that sets your velocity upon the direction you are looking at. Spell power affects this spell.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `speed` | The speed of the velocity. | Float | `40` |
| `velocity` | A fixed velocity to set, instead of `speed` in the direction the caster is looking. Spell power does not change it. | [Vector](Other-Data-Types#vector) |  |
| `power-affects-speed` | Whether the spell's power multiplies the speed. | Boolean | `true` |
| `cancel-damage` | Defines if the velocity change should cause fall damage. | Boolean | `true` |
| `add-velocity-instead` | Whether the velocity should be added instead of set. | Boolean | `false` |
| `blocked-directions` | Directions the spell cannot push towards: `up`, `down`, `north`, `south`, `east`, `west`. The part of the velocity going that way is removed, so with `up` blocked, a caster looking up is pushed horizontally. Not an expression. | String List |  |
| `keep-speed` | With `blocked-directions`, whether the velocity left keeps the full speed. If false, it keeps only what remains once the blocked part is removed. | Boolean | `true` |



# Example:

```yml
velocity:
    spell-class: ".instant.VelocitySpell"
    speed: 40
    cancel-damage: false

dash:
    spell-class: ".instant.VelocitySpell"
    speed: 30
    blocked-directions: [up]
```
