[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/PermissionSpell.java)

> This spell extends its options from [[Instant Spell]].
```yml
spell-class: ".PermissionSpell"
```



# Description:

Temporarily grants the caster the configured permission node.



# Configuration:

Some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `duration` | The duration, in ticks, the player will receive the permission for. | Integer | `0` | `true` |
| `permission-nodes` | A list of permission nodes to grant to the caster. | String List |  | `false` |



# Example:

```yml
permission:
  spell-class: ".PermissionSpell"
  duration: 100
  permission-nodes:
    - spellengine.grant.*
```
