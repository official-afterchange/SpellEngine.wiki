# Description:

**SpellEngineTeams** (`SpellEngineTeams-<version>.jar`) adds teams to SpellEngine. Teams control whether spells can target players of the same team (friendly fire) and of other teams.

It requires SpellEngine. Its configuration is in `plugins/SpellEngineTeams/config.yml`.



# How targeting works:

When a spell targets another player (a spell a player casts on themselves, such as with `target-self: true`, is never blocked):
- If the caster or the target is not in a team, targeting is allowed.
- If both are in the same team, targeting is allowed only if the team has `friendly-fire: true`.
- If they are in different teams, the caster's team `can-target` and `cant-target` lists decide.

For [beneficial](Spell-Configuration) spells (`beneficial: true`) the rule is reversed: they can only target players that harmful spells could **not** target (for example teammates when friendly fire is off).

A player is in a team if they have the team's permission.



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `use-cache` | Caches the team of each player instead of checking permissions every time. | Boolean | `true` |
| `clear-cache-on-death` | Clears a player's cached team when they die. | Boolean | `false` |
| `teams` | Config section of teams, keyed by team name. | Config Section | |


## Team Options:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `permission` | Permission that puts a player in this team. | String | `spellengine.team.<team name>` |
| `friendly-fire` | Whether harmful spells can target members of the same team. | Boolean | `false` |
| `can-target` | If set, this team can only target the listed teams. | String List | |
| `cant-target` | This team cannot target the listed teams. | String List | |


## Example:

```yml
use-cache: true
clear-cache-on-death: false

teams:
    admins:
        permission: "spellengine.team.admins"
        friendly-fire: false
    team1:
        permission: "spellengine.team.one"
        friendly-fire: false
        can-target:
          - team2
    team2:
        permission: "spellengine.team.two"
        friendly-fire: false
        cant-target:
          - admins
```



# Commands:

| Command | Description | Permission (Default) |
|:--------|:------------|:--------------------:|
| `/spellengineteams create <name>`<br/>Aliases: `new`, `make` | Creates a new team with the permission `spellengine.team.<name>`. | `spellengineteams.manage` (OP) |
| `/spellengineteams list` | Lists the existing teams. | `spellengineteams.manage` (OP) |
| `/spellengineteams info <name>`<br/>Alias: `about` | Shows the configuration of a team. | `spellengineteams.manage` (OP) |
