[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/targeted/SaveLocationSpell.java)

```yml
spell-class: ".targeted.SaveLocationSpell"
```




# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Targeted location spell, which can store specific location properties in the player-caster's variables, such as: world, position, or rotation.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description |
|:-------|:-----------:|
| `variable-world` | **String [Variable](Variables)** name |
| `variable-x` | **Numeric/String [Variable](Variables)** name |
| `variable-y` | **Numeric/String [Variable](Variables)** name |
| `variable-z` | **Numeric/String [Variable](Variables)** name |
| `variable-yaw` | **Numeric/String [Variable](Variables)** name |
| `variable-pitch` | **Numeric/String [Variable](Variables)** name |



# Example:

```yml
save_target_block:
    spell-class: ".targeted.SaveLocationSpell"
    helper-spell: true
    variable-x: temp_x
    variable-y: temp_y
    variable-z: temp_z
```
