[Source Code](https://github.com/official-afterchange/SpellEngine/tree/main/core/src/main/java/me/afterchange/spellengine/castmodifiers/conditions/SignTextCondition.java)

[Modifier](Modifiers) condition: `signtext`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `false` (not needed) |
| Has Location Target | `false` (not needed) |



# Description:

Passes if the sign at the defined location contains the defined text.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `side` - `front;` (default) or `back;`
- `lines` - [Formatted text](Expression#formatted-text), separated by `\\n` or, `\n`.
```yml
- signtext (side);(world),(x),(y),(z),(lines) [modifier action]

# Example:
- signtext world,0,1,0,<gold>Hello__world\n:) required
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)
