[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/worldguard/src/main/java/me/afterchange/spellengine/worldguard/conditions/WorldGuardStateFlagCondition.java)

[Modifier](Modifiers) condition: `worldguardstateflag`

> [!IMPORTANT]
> Requires [**WorldGuard**](https://dev.bukkit.org/projects/worldguard) and the [WorldGuard addon](WorldGuard-Addon) (`SpellEngineWorldGuard`, since 2.0.0).



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` |



# Description:

Passes, if the top-level region the player is standing in, has the **state** flag specified set to **ALLOW**.


## [String Format](Modifiers#string-format-condition) Options:

```yml
- worldguardstateflag (flag) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
