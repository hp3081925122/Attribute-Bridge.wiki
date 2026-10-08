[[English|Configuration]] | [[简体中文|Configuration-zh-CN]]

# Configuration tutorial

Edit files in `config/attribute_bridge/`. These are server rules; clients receive them automatically. Both files use JSON objects with `schema_version: 1` and a `groups` array.

## Replacement example

This demonstration converts attack-damage modifiers into armor at 50%. It intentionally bridges different gameplay quantities; choose appropriate attributes and ratios for your modpack.

**`replace.json`**

```json
{
  "schema_version": 1,
  "groups": [
    {
      "enabled": true,
      "name": "attack_damage_to_armor",
      "attributes": {
        "minecraft:generic.attack_damage": 0.5,
        "minecraft:generic.armor": 1
      },
      "target": "minecraft:generic.armor",
      "redirect_translation": true,
      "duplicate_policy": "keep_all"
    }
  ]
}
```

**`combine.json`**, while using this example:

```json
{
  "schema_version": 1,
  "groups": []
}
```

An attack-damage `+10` modifier contributes `+5` armor. It no longer increases attack damage. Native armor modifiers are unchanged. The player's native base attack damage remains `1` unless something else changes it.

`target` must also appear in `attributes`. Its own ratio is unused in replacement mode because its own modifiers are not exported back to itself.

## Combination example

To try this alternative with the same attributes, first set `replace.json` to the empty configuration above. Then use:

**`combine.json`**

```json
{
  "schema_version": 1,
  "groups": [
    {
      "enabled": true,
      "name": "attack_damage_and_armor",
      "attributes": {
        "minecraft:generic.attack_damage": 0.5,
        "minecraft:generic.armor": 2
      },
      "duplicate_policy": "keep_all"
    }
  ]
}
```

Do not specify `target` in a combination group.

If attack damage has a native `+10` modifier and armor has a native `+4` modifier:

| Receiving attribute | Modifier contribution before native operations and limits |
| --- | --- |
| Attack damage | Own `+10`, plus armor's `+4 × 2`: `+18` total |
| Armor | Own `+4`, plus attack damage's `+10 × 0.5`: `+9` total |

Each attribute then uses its own base value and native calculation. Members need not have equal final values.

## How ratios work

- The key is the attribute's registered ID; the number is its **outgoing** conversion ratio.
- `1`: full amount; `0.5`: half; `2`: double; `0`: no outgoing contribution.
- Ratios must be finite and nonnegative. Negative numbers and strings such as `"50%"` are invalid.
- A member's own modifiers are never multiplied by its own ratio.
- All three native operations keep their types: `ADDITION`, `MULTIPLY_BASE`, and `MULTIPLY_TOTAL`.
- A modifier amount of `+20%` becomes `+10%` at ratio `0.5`. This scales the bonus amount, not the complete multiplier or final value.
- Each receiver reads the other members' native modifiers, so bridged contributions do not feed back into the group.
- In groups with more than two members, each source exports the same weighted contribution to every other receiver in combination mode.

## Rules shared by both files

An attribute may belong to only one active, successfully loaded group across the two files. Group names must also be unique across loaded groups. For multiple sources and one target, put them in a single replacement group.

An old attribute array is still accepted and means ratio `1` for every member. Object syntax is recommended for new rules.

Run `/attributebridge reload` after editing. If either file is invalid or the groups conflict, the reload fails and previously active rules remain in use. A running older mod build must be restarted after upgrading the JAR.

Next: [[Field reference|Reference]] · [[Commands and troubleshooting|Troubleshooting]]
