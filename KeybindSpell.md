[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/command/KeybindSpell.java)

```yml
spell-class: ".command.KeybindSpell"
```

> [!NOTE]
> This spell is relatively unreliable at the moment as it relies on usernames being constant.
>
> For a hotbar of spells that leaves your items alone, see [`SpellBarSpell`](SpellBarSpell).



# Description:

This spell binds a spell to a hot bar slot. Spells are then cast on hand animation. To bind and cast spells, you are required to be holding some non-air item. You can clear and bind spells using [the cast command](Commands#se-cast-self) or [subspell `args`](Cast-arguments#args) by passing either `clear`, `clearall` or a spell name.



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `wand-item` | Fake item displayed when a bound slot is selected. | [[Magic Item String]] | `"blaze_rod"` |
| `default-spell-icon` | Fake item displayed on bound unselected slots. | [[Magic Item String]] | `"redstone"` |
