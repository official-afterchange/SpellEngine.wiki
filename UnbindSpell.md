[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/command/UnbindSpell.java)

```yml
spell-class: ".command.UnbindSpell"
```



# Description:

This spell unbinds the passed spell (or `*` for all spells) from the held item if they were previously bound to it. You can pass a spell using spell (or `*` for all spells) using cast arguments are passed either with [the cast command](Commands#se-cast-self) or [subspell `args`](Cast-arguments#args).



# Configuration:

Some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `allowed-spells` | Spells allowed to be unbound by this Unbind spell. | String List |  | `false` |
| `str-usage` | Message sent if no cast arguments were passed. | [Rich Text](Expression#rich-text) | `"You must specify a spell name."` | `true` |
| `str-no-spell` | Sent when the caster does not know the spell given. | [Rich Text](Expression#rich-text) | `"You do not know a spell by that name."` | `true` |
| `str-not-bound` | Sent when the spell is not bound to the held item. | [Rich Text](Expression#rich-text) | `"That spell is not bound to that item."` | `true` |
| `str-unbind-all` | Sent after every spell is unbound from the held item. | [Rich Text](Expression#rich-text) | `"All spells from your item were cleared."` | `true` |
| `str-cant-unbind` | Sent when the spell cannot be unbound. | [Rich Text](Expression#rich-text) | `"You cannot unbind this spell"` | `true` |


## Additional Placeholders:

* `str-cast-self`:
    - `%s`: Spell name.
