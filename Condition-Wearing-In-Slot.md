[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/WearingInSlotCondition.java)

[Modifier](Modifiers) condition: `wearinginslot`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the player has the item specified in the specific wearable slot.


## [String Format](Modifiers#string-format-condition) Options:



- `groups` - [Slot groups](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/EquipmentSlotGroup.html) (old ones are still supported) separated by `,` and optionally negated by the `!` prefix
- `items` - [Magic Items](Magic-Item-String) separated by `|`
```yml
- wearinginslot slotGroups=items [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
