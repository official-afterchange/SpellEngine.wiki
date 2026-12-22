This page takes you from installing SpellEngine to your first spell of your own. Each step links to the pages that cover it in full.



# 1. Install SpellEngine

1. Use a [Paper](https://papermc.io/) server of a [supported version](Supported-Versions), with Java 25.
2. Put `SpellEngine-<version>.jar`, from the [releases page](https://github.com/official-afterchange/SpellEngine/releases/latest), in the `plugins` folder.
3. Start the server. SpellEngine creates its folder, `plugins/SpellEngine/`:

| File | What it holds |
|:-----|:--------------|
| `general.yml` | The [general options](General-Configuration): casting with items, cooldowns, storage... |
| `mana.yml` | The [mana system](Mana-Configuration). |
| `zones.yml` | The [no-magic zones](No-Magic-Zones). |
| `defaults.yml` | Options given to every spell of a spell class, see [Spell Templates](Spell-Templates). |
| `spells-regular.yml`, `spells-command.yml` | The default spells: you can change them, or remove them. |

Every file of this folder whose name starts with `spell` and ends with `.yml` holds spells.



# 2. Try a default spell

Operators know every spell (`ops-have-all-spells` in `general.yml`). Hold a stick and left-click: you cast the default `leap` spell, which is bound to the stick. You can also cast a spell by its name with the [cast command](Commands#se-cast-self): `/c leap`.

`/c list` shows the spells you know, and `/c help <spell>` describes one.



# 3. Write your own spell

Create a file named `spells-mine.yml` in `plugins/SpellEngine/`:

```yml
# The name of the spell, used in commands and by other spells.
dash:
    # What the spell does: here, launch the caster. Every spell class is in the Spell List.
    spell-class: ".instant.LeapSpell"
    description: Dash forward.
    # Left-click with a feather to cast it.
    cast-item: feather
    # Options of the LeapSpell.
    forward-velocity: 30
    upward-velocity: 5
    cancel-damage: true
    # Options every spell has.
    cooldown: 5
    cost: [mana 10]
    str-cast-self: You dash forward.
    # Every player knows it.
    always-granted: true
```

Then run [`/se reload`](Commands#se-reload) and left-click with a feather.

- The options under the spell name are of two kinds: those every spell has (`cast-item`, `cooldown`, `cost`, `str-cast-self`...), listed on [Spell Configuration](Spell-Configuration), and those of its spell class, on the page of that class in the [Spell List](Spell-List): here [`LeapSpell`](LeapSpell).
- The file is YAML: indentation matters, with spaces only. The [YAML Guide](YAML-Guide) explains the syntax.
- If the spell does not load, the server log says why after `/se reload`. Errors are also written in `plugins/SpellEngine/errors/`.



# 4. Add effects

[Spell Effects](Spell-Effects) show particles, play sounds and more, at a position of the cast. Add this to the spell:

```yml
    effects:
        trail:
            position: caster
            effect: particles
            particle-name: cloud
            count: 15
            horiz-spread: 0.5
            vert-spread: 0.2
        whoosh:
            position: caster
            effect: sound
            sound: entity.breeze.wind_burst
```



# 5. Let players use it

`always-granted: true` gives the spell to everyone. Without it, a player must know the spell:
- an operator teaches it with `/c teach <player> <spell>`;
- or a permission grants it, see [Permissions](Permissions#grant).

Players also need the [`cast` permission](Permissions) of the spell, which they have by default.



# 6. Go further

- [Spell Chaining](Spell-chaining): a spell that casts other spells, one after the other or on what it hits.
- [Modifiers](Modifiers): conditions that change a cast, such as "only at night" or "more power below half health".
- [Variables](Variables): values kept per player or for the whole server, to make counters, levels or states.
- [Passive spells](PassiveSpell): spells cast by what happens to the player (taking damage, jumping, joining...).
- [Magic Items](Magic-Items) and [Custom Recipes](Custom-Recipes): items for your spells.
- The [FAQ](FAQ), and the [issues](https://github.com/official-afterchange/SpellEngine/issues) for bugs.
