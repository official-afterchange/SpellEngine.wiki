[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/targeted/MarkSpell.java)

```yml
spell-class: ".targeted.MarkSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Since `1.1.0`. The targeted variant of [`MarkSpell`](MarkSpell): puts the caster's mark on the entity they look at (`range`, `can-target`). The mark follows the entity: recalling to it, or casting at it, goes where the entity is now. When the entity is not loaded or no longer exists, the mark stays where it was last seen.

Cast as a sub-spell at an entity, it marks that entity; at a location, it marks the location.

It is a mark spell like the instant one: [`RecallSpell`](RecallSpell), [`CastAtMarkSpell`](CastAtMarkSpell), [`RemoveMarksSpell`](RemoveMarksSpell) and the [`hasmark`](Condition-Has-Mark) condition accept it as their `mark-spell`.



# Configuration:

The options of [`MarkSpell`](MarkSpell#configuration) (`permanent-marks`, `enable-default-marks`, `default-mark`, `use-as-respawn-location`), plus the targeting options (`range`, `can-target`...).



# Example:

```yml
mark-target:
    spell-class: ".targeted.MarkSpell"
    range: 20
    can-target: [players, nonplayers]
    permanent-marks: false
    str-cast-self: You marked your target.

recall-to-target:
    spell-class: ".instant.RecallSpell"
    mark-spell: mark-target
```
