[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/command/HelpSpell.java)

```yml
spell-class: ".command.HelpSpell"
```



# Description:

Displays cast information of the passed spell through [the cast command](Commands#se-cast-self) or [subspell `args`](Cast-arguments#args). Only the spells the player knows can be described, never helper spells (`helper-spell: true`), even for operators.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `str-usage` | [Rich Text](Expression#rich-text) | `"Usage: /cast help <spell>"` |
| `str-no-spell` | [Rich Text](Expression#rich-text) | `"You do not know a spell by that name."` |
| `str-desc-line` | [Rich Text](Expression#rich-text) | `"%s - %d"` |
| `str-cost-line` | [Rich Text](Expression#rich-text) | `"Cost: %c"` |


## Additional Placeholders:

* `str-desc-line`:
    - `%s`: Spell name.
    - `%d`: Spell `description`.
* `str-cost-line`:
    - `%c`: Spell's `str-cost`.
