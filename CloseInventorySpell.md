[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/targeted/CloseInventorySpell.java)

```yml
spell-class: ".targeted.CloseInventorySpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Closes the player target's inventory or menu.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Default |
|:-------|:------------|:-------:|
| `delay` | Delay in server ticks after which to close the inventory. | `0` |
