[[English|Troubleshooting]] | [[简体中文|Troubleshooting-zh-CN]]

# Commands and troubleshooting

## Commands

All commands require permission level 2.

| Command | Purpose |
| --- | --- |
| `/attributebridge reload` | Read both configuration files, invalidate cached attribute values and send rules to online clients. |
| `/attributebridge list` | List active groups, modes and attribute IDs. Ratios are not displayed here. |
| `/attributebridge inspect <entity> <attribute>` | Show native base value, effective value, native/effective modifier counts and effective modifier details. |

Example:

```text
/attributebridge inspect @s minecraft:generic.attack_damage
/attributebridge inspect @s minecraft:generic.armor
```

The selected entity must be a living entity with the registered attribute. Use these commands after entering a world; a title-screen launch does not load server rules.

## Why is the old rule still active after reload?

A failed reload keeps previous rules. Read the command error and server log. Check JSON syntax, misspelled fields, unregistered IDs, duplicated attributes/names, `target`, and conflicting global options. Remove `mode` from the new files.

## Why does the source still have an effect?

Only modifiers are redirected. Base values remain native. Another mod may also use a custom calculation, cached value or direct modifier reads instead of standard final attribute queries. With `add_missing_attributes: false`, an entity missing any group member skips the whole group.

## Why does the item tooltip number differ?

Attribute names can be redirected, while item tooltip numbers still describe original modifier entries and may include vanilla display adjustments. Inspect the entity's effective values rather than treating the tooltip as a converted-value report.

## Why are client and server values different?

Use matching mod versions on both sides, keep `sync_attributes` enabled unless synchronization is handled elsewhere, and check that all referenced attributes are registered on the client. A client that cannot apply server rules is disconnected with a mismatch message.

## Are modifiers permanently copied into saves?

No synthetic persistent bridge copies are created. Modifiers remain stored under their original attributes, and standard addition/removal paths keep using their original UUIDs. Standard final-value calculations combine them at read time. A mod bypassing that path may need a dedicated compatibility fix.

## Suggested in-game checks

For your actual modpack, verify equipping and removing items, effect expiration, reconnecting, saving/reopening the world, configuration reload, language changes and client/server agreement. Check weighted amounts through `inspect`, including percentage modifiers and duplicate UUID policies.

For an issue, include mod versions, both configuration files, reproduction steps, relevant server/client log excerpts and both attributes' `inspect` output. [Open an issue](https://github.com/hp3081925122/Attribute-Bridge/issues).
