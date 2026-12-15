[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/worldguard/src/main/java/me/afterchange/spellengine/worldguard/conditions/WorldGuardRegionMembershipCondition.java)

[Modifier](Modifiers) condition: `worldguardmembership`

> [!IMPORTANT]
> Requires [**WorldGuard**](https://dev.bukkit.org/projects/worldguard) and the [WorldGuard addon](WorldGuard-Addon) (`SpellEngineWorldGuard`, since 2.0.0).



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` |



# Description:

Passes if the player has membership status in the top-level region the player is standing in.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `type` - `owner`, `member`, or `member_only`
```yml
- worldguardmembership (type) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
