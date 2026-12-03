[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/command/ListSpell.java)

```yml
spell-class: ".command.ListSpell"
```



# Description:

This spell lists the player's known spells, which may be filtered with options. If the caster has the `spellengine.advanced.list` permission (none by default), they may pass a player whose spells would be listed using [the cast command](Commands#se-cast-self) or [subspell `args`](Cast-arguments#args).



# Configuration:

Some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Type | Default | Supports expressions |
|:-------|:----:|:-------:|:--------------------:|
| `spells-to-hide` | String List |  | `false` |
| `reload-granted-spells` | Boolean | `true` | `true` |
| `only-show-castable-spells` | Boolean | `false` | `true` |
| `str-prefix` | [Rich Text](Expression#rich-text) | `"Known spells:"` | `true` |
| `str-no-spells` | [Rich Text](Expression#rich-text) | `"You do not know any spells."` | `true` |
| `filter` | [Spell Filter Config](Spell-Filter#config) and, [Spell Filter String](Spell-Filter#string) | | `false` |
