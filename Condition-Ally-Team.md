[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/teams/src/main/java/me/afterchange/spellengine/teams/conditions/AllyTeamCondition.java)

[Modifier](Modifiers) condition: `allyteam`

> [!IMPORTANT]
> Requires the [Teams addon](Teams-Addon) (`SpellEngineTeams`, since 2.1.0).



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the caster and the target are in the same [team](Teams-Addon), or in allied teams (one of the two lists the other in its `allies`). It fails if one of them is not in a team. Without a target, it fails.


## [String Format](Modifiers#string-format-condition) Options:

```yml
- allyteam [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
