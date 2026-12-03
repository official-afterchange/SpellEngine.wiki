[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spelleffects/effecttypes/ParticlesPersonalEffect.java)

```yml
effect: particlespersonal
```



# Description:

Plays a particle effect only on a select target.



# Configuration:

Extends configuration from the [[Particles Effect]]. These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Default |
|:-------|:------------|:-------:|
| `target` | Can be: `caster`, `target`, or `position`. | `position` |
