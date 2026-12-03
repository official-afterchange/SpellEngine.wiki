# Description:

Custom recipes can be defined in the `general.yml` file or any spell file. The main configuration looks like this:
```yml
recipes:
  randomKey:
    # (Recipe configuration section)
    # type:
    # . . .
```



# Configuration:

| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `type` | See [Recipe types](#recipe-types) below. | String |  |
| `result` |  | [[Magic Item String]] or [[Magic Item Config]] |  |
| `quantity` | Quantity of the result. | Integer | `1` |
| `namespaced-key`<br>(alias: `namespace-key`) | This [namespaced key](https://minecraft.wiki/w/Resource_location) makes the recipe unique from all other recipes. The default namespace is `magicspells`, but any is supported. | String | `spellengine:(configKey)` |


# Recipe types:

## `shaped`:

| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `group` | An optional text identifier that can be used to group recipes in the Recipe Book under one entry. | String |  |
| `auto-discover` | Recipes marked as `true` will be discovered by any online player. | Boolean | `true` |
| `category` | | [Category](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/recipe/CraftingBookCategory.html) | `misc` |
| `shape` | For a 3x3 recipe, it should have 3 string elements, each 3 characters long. For 2x2, it should be a 2-element list of 2 characters. Take a look below for an example. | String List |  |
| `ingredients ` | Map of the ingredients. Key-value pair, where the key is a shape character, and the value is a [Recipe Choice](#recipe-choice). Unmapped characters usually represent air. | Config Section |  |

Example:
```yml
shape:
  - "I#I"
  - "III"
  - "III"
ingredients:
  I: iron_ingot
```


## `shapeless`:

| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `group` | An optional text identifier that can be used to group recipes in the Recipe Book under one entry. | String |  |
| `auto-discover` | Recipes marked as `true` will be discovered by any online player. | Boolean | `true` |
| `category` | | [Category](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/recipe/CraftingBookCategory.html) | `misc` |
| `ingredients` | Map of the ingredients. Key-value pair, where the key is ignored, and the value is a [Recipe Choice](#recipe-choice). | Config Section |  |

Example:
```yml
type: shapeless
result: written_book
ingredients:
  1: book
  2: inc_sac
  three: feather
```


## `stonecutting`:

| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `auto-discover` | Recipes marked as `true` will be discovered by any online player. | Boolean | `true` |
| `ingredient` |  | [Recipe Choice](#recipe-choice) |  |


## `smithing`:

| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `auto-discover` | Recipes marked as `true` will be discovered by any online player. | Boolean | `true` |
| `base` |  | [Recipe Choice](#recipe-choice) |  |
| `template` | | [Recipe Choice](#recipe-choice) |  |
| `addition` |  | [Recipe Choice](#recipe-choice) |  |
| `copyNbt` | Defines whether to copy the NBT from the `base` item to the `result`. | Boolean | `true` |


## `blasting`, `campfire`, `furnace`, or `smoking`

Cooking recipes.

| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `group` | An optional text identifier that can be used to group recipes in the Cooking Book under one entry. | String |  |
| `auto-discover` | Recipes marked as `true` will be discovered by any online player. | Boolean | `true` |
| `category` | | [Category](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/recipe/CookingBookCategory.html) | `misc` |
| `ingredient` |  | [Recipe Choice](#recipe-choice) |  |
| `experience` | Number of experience points to reward. | Double | `0` |
| `cooking-time` | Server ticks duration. | Integer | `0` |


## `potion`:


| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `input` |  | [Recipe Choice](#recipe-choice) |  |
| `ingredient` |  | [Recipe Choice](#recipe-choice) |  |



---
# Recipe Choice:

Recipe Choice defines what items are allowed as ingredients for a recipe in a specific slot. It may either be [Recipe Choice Tags](#recipe-choice-tags) or specific [Items](#items).


## Recipe Choice Tags:

- Tags may be prefixed with `tag:` or `#`, with supported values being:
  - [Material tags](https://jasperlorelai.eu/paperdocs/-/com/destroystokyo/paper/MaterialTags.html)
  - [Block tags](Registry#block-tags)
  - [Item tags](Registry#item-tags)


### Singular:

```yml
ingredient: "tag:armor"
```


### List:

Example of a slot that accepts any armor piece. This is the same as the singular `armor` material tag.
```yml
ingredient:
- "tag:helmets"
- "tag:chestplates"
- "tag:leggings"
- "tag:boots"
```


## Items:

Accepts [[Magic Item String]] and [[Magic Item Config]].

### Singular:

Example:
```yml
# May be in config format:
ingredient:
  type: stick
  name: "<gold>Magic Twig"
# Or string format:
ingredient: 'stick{name: "<gold>Magic Twig"}'
```


### List:

An example of an ingredient may be a stick named "Magic Twig", **colored gold or red**.
```yml
type: stonecutting
# 
ingredient:
# Compact config format:
- {type: stick, name: "<gold>Magic Twig"}
# String format:
- 'stick{name: "<red>Magic Twig"}'
- ...
```
