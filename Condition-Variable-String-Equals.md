[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/VariableStringEqualsCondition.java)

[Modifier](Modifiers) condition: `variablestringequals`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (checks caster's `modifiers`) |



# Description:

Passes if the player's string variable value matches the one specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `varName` - [Variable](Variables) name
- `operator` - `:` (`=` may be used)
- `value`:
  - The value must be a string, with no space character. Value can be `null` to check for empty values.
  - It may also be a variable name to match two variables.
```yml
- variablestringequals (varName)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
