[Source Code](https://github.com/official-afterchange/SpellEngine/blob/main/core/src/main/java/me/afterchange/spellengine/spells/buff/ReflectSpell.java)

```yml
spell-class: ".buff.ReflectSpell"
```



# Targeting:

This spell can be cast by/on all living entities.



# Description:

A buff spell that allows the entity to reflect spells in two different ways:
- Whenever an entity targets another target with a spell:
  - The caster-target relationship will be reversed for the targeted spell.
- Whenever **specific** projectile-like spells are about to target an entity that has `ReflectSpell` active (and the projectile is listed in `delayed-reflection-spells`), the caster-target relationship will be reversed, and the projectile will be redirected. The certain projectile spells this applies to:
  - [`BeamSpell`](BeamSpell), [`BlockBeamSpell`](BlockBeamSpell), [`ProjectileSpell`](ProjectileSpell), [`HomingMissileSpell`](HomingMissileSpell), [`HomingProjectileSpell`](HomingProjectileSpell), [`ItemProjectileSpell`](ItemProjectileSpell), [`ParticleProjectileSpell`](ParticleProjectileSpell), and [`VolleySpell`](VolleySpell).



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever a spell is successfully reflected.



# Configuration:

Some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `shield-breakers` | List of spell names that, if targeted by, will cause Reflect to turn off instead of redirecting. | String List |  | `false` |
| `delayed-reflection-spells` | List of projectile spells that are allowed to initially target entities because their redirection will be handled separately, on inpact, and in an animated manner (literal redirection). | String List |  | `false` |
| `reflected-spell-power-multiplier` | Power multiplier for the reflected spell. | Float | `1` | `true` |
| `constant-reflected-spell-power-multiplier` | Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `spell-power-affects-reflected-power` | Whether the reflected targeted spell power should be multiplied by the Reflect's power. | Boolean | `false` | `true` |
| `delayed-reflection-spells-use-payload-shield-breaker` | Defines whether projectile spells listed in `shield-breakers` should be able to break the shield on impact, separately from the projectile targeting the entity initially. | Boolean | `true` | `true` |



# Example:

```yml
reflect:
    spell-class: ".buff.ReflectSpell"
    num-uses: 5
    shield-breakers: [shield_breaker]
    delayed-reflection-spells: [missile]
```
