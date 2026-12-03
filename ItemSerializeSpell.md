[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/command/ItemSerializeSpell.java)

```yml
spell-class: ".command.ItemSerializeSpell"
```



# Description:

Spell serialises the handheld item into different supported [ItemStack object formats](Magic-Item-Config#formats) and saves it in YAML format as a magic item in `./plugins/SpellEngine/items/` (SpellEngine does not load these items, you have to move them to a spell file or `general.yml` just like any other [[Magic Items]]).



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `serializer-key` | Can be [`external::spigot`](https://www.spigotmc.org/wiki/itemstack-serialization/). It can also be [`external::vanilla`](https://minecraft.wiki/w/Argument_types#item_stack). | String | `"external::spigot"` |
| `indentation` | This is the indentation the ItemStack YAML object will generate. | Integer | `4` |



# Example:

```yml
item-serialise:
    spell-class: ".command.ItemSerializeSpell"
    indentation: 2
    serializer-key: external::vanilla
    str-cast-self: "Item serialised."
```
