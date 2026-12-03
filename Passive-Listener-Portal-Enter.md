[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/passive/PortalEnterListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `portalenter`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity enters a portal created by the [`PortalSpell`](PortalSpell).



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a string-based [Spell Filter](Spell-Filter#legacy-string) filtering for the [`PortalSpell`](PortalSpell).
```yml
triggers:
    - portalenter (filter)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
