[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/teams/src/main/java/me/afterchange/spellengine/teams/conditions/InTeamCondition.java)

[Modifier](Modifiers) condition: `inteam`

> [!IMPORTANT]
> Requires the [Teams addon](Teams-Addon) (`SpellEngineTeams`, since 2.1.0).



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the caster, or the target in `target-modifiers`, is in the [team](Teams-Addon) specified. With `*`, passes if they are in any team.

Only players are in teams. For the scoreboard teams of Minecraft, use [`onteam`](Condition-On-Team).


## [String Format](Modifiers#string-format-condition) Options:

```yml
- inteam (team|*) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
