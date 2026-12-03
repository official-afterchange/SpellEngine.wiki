[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/buff/ext/DisguiseSpell.java)

```yml
spell-class: ".buff.ext.DisguiseSpell"
```



# Targeting:

This spell can be cast by/on all living entities.



# Description:

This spell disguises the entity disguise as another entity. This spell requires [Lib's Disguises](https://www.spigotmc.org/resources/libs-disguises-free.81/) which also requires [PacketEvents](https://github.com/retrooper/packetevents).



# Buff Uses:

The buff spell doesn't have [Uses](Buff-Spell#uses).



# Configuration:



| Option | Description |
|:-------|:------------|
| `disguise` | [Disguise command arguments](https://www.spigotmc.org/wiki/lib-s-disguises-using-the-commands/#constructing-a-disguise-using-a-command) (Find out the appropriate options for a mob with `/dhelp <entityType>`). Supports dynamic values through [string](Expression#string) expressions. |


### Example 2:

```yaml
Disguise:
    spell-class: ".buff.ext.DisguiseSpell"
    name: "Disguise"
    toggle: true
    disguise: "Tropical_Fish setPattern CLAYFISH setPatternColor BLUE setBodyColor RED"
```
