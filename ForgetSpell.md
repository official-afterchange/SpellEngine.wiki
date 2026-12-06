[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/command/ForgetSpell.java)

```yml
spell-class: ".command.ForgetSpell"
```



# Description:

This spell removes spells from a player. You can pass a player and the spell to remove using [the cast command](Commands#se-cast-self) or [subspell `args`](Cast-arguments#args). If `allow-self-forget` is true, the only argument passed should be the spell to forget or `*` for all spells. If it's false, and the player has the `spellengine.advanced.forget` permission (none by default), then the first argument should be a player name, and the second should be a spell or `*` for all spells. Forgetting all spells keeps the ones with [`always-granted`](Spell-Configuration), such as `help` and `list`.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `allow-self-forget` | If this is true the passed spell cast argument should be a spell or `*` for all spells. Otherwise, if the player has the `spellengine.advanced.forget` permission, the first argument should be a player name and the second should be a spell or `*` for all spells. | Boolean | `false` |
| `str-usage` | Sent when the spell is used without valid arguments. | [Rich Text](Expression#rich-text) | `"Usage: /cast forget <target> <spell>"` |
| `str-no-spell` | Sent when the caster does not know the spell given. | [Rich Text](Expression#rich-text) | `"You do not know a spell by that name."` |
| `str-no-target` | Sent when the player given is not found. | [Rich Text](Expression#rich-text) | `"No such player."` |
| `str-reset-self` | Sent to the caster after they forget all of their spells. | [Rich Text](Expression#rich-text) | `"You have forgotten all of your spells."` |
| `str-doesnt-know` | Sent when the target does not know the spell. | [Rich Text](Expression#rich-text) | `"That person does not know that spell."` |
| `str-cast-target` | Sent to the target after they forget a spell. | [Rich Text](Expression#rich-text) | `"%a has made you forget the %s spell."` |
| `str-reset-target` | Sent to the caster after they reset the target's spellbook. | [Rich Text](Expression#rich-text) | `"You have reset %t's spellbook."` |
| `str-cast-self-target` | Sent to the caster after they forget a spell themselves. | [Rich Text](Expression#rich-text) | `"You have forgotten the %s spell."` |


## Additional Placeholders:

* `str-cast-self/target`:
    - `%s`: Spell name.
