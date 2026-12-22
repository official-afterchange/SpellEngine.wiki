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

Passes if the **state** flag specified is **ALLOW** where the player is standing, as WorldGuard gives it: with `__global__`, parent regions and regions of the same priority. Flags registered by other plugins are found too.


## [String Format](Modifiers#string-format-condition) Options:

```yml
- worldguardstateflag (flag) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
