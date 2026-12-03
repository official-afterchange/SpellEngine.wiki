[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/command/TeachSpell.java)

```yml
spell-class: ".command.TeachSpell"
```



# Description:

This spell teaches the passed player the passed spell. You can pass the player and the spell to teach using [the cast command](Commands#se-cast-self) or [subspell `args`](Cast-arguments#args).



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `require-known-spell` |  | Boolean | `true` |
| `str-usage` | Sent if no spell cast arguments are passed. | [Rich Text](Expression#rich-text) | `"Usage: /cast teach <target> <spell>"` |
| `str-no-spell` |  | [Rich Text](Expression#rich-text) | `"You do not know a spell by that name."` |
| `str-no-target` |  | [Rich Text](Expression#rich-text) | `"No such player."` |
| `str-cant-teach` |  | [Rich Text](Expression#rich-text) | `"You can't teach that spell."` |
| `str-cant-learn` |  | [Rich Text](Expression#rich-text) | `"That person cannot learn that spell."` |
| `str-cast-target` | Sent to the target if `str-on-teach` is `null`, which it is by default. | [Rich Text](Expression#rich-text) | `"%a has taught you the %s spell."` |
| `str-already-known` |  | [Rich Text](Expression#rich-text) | `"That person already knows that spell."` |


## Additional Placeholders:

* `str-cast-self/target`:
    - `%s`: Spell name.
