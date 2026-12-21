[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/teams/src/main/java/me/afterchange/spellengine/teams/conditions/SameTeamCondition.java)

[Modifier](Modifiers) condition: `sameteam`

> [!IMPORTANT]
> Requires the [Teams addon](Teams-Addon) (`SpellEngineTeams`, since 3.0.0).



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the caster and the target are in the same [team](Teams-Addon). It fails if one of them is not in a team. Without a target, it fails.

For the scoreboard teams of Minecraft, use [`onsameteam`](Condition-On-Same-Team).


## [String Format](Modifiers#string-format-condition) Options:

```yml
- sameteam [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
