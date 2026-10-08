[[English|Reference]] | [[简体中文|Reference-zh-CN]]

# Field reference

## Root fields

| Field | Default | Meaning |
| --- | --- | --- |
| `schema_version` | Required: `1` | Configuration schema version. |
| `groups` | Required | An array of groups; use `[]` to disable all rules in this file. |
| `add_missing_attributes` | `false` | Allow missing group attributes to be created on an entity when accessed. |
| `sync_attributes` | `true` | Mark group attributes as syncable through native attribute packets. |
| `missing_attribute_policy` | `"error"` | Unregistered IDs reject the reload; `"skip_group"` skips the whole affected group and logs a warning. |

`add_missing_attributes` and `sync_attributes` are global settings. They may be specified in either file. If only one file supplies a value, the other inherits it; if both supply it, their values must match. `missing_attribute_policy` is evaluated separately for each file.

Without `add_missing_attributes`, an entity missing any group member skips the entire group, preventing source modifiers from being suppressed without a usable target. Enabling it can change other mods' attribute-presence checks; added instances use the attribute's registered default base value.

Synchronization flags enabled by the mod stay enabled for the current process. Changing the option to `false` does not undo those flags. Additional attributes may increase synchronization traffic. Disable this option only when the required client synchronization is handled elsewhere.

## Group fields

| Field | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Enable the group. Disabled groups do not resolve their attribute IDs. |
| `name` | Generated | Unique name. Missing names use the filename and original array index, such as `replace_0`. |
| `attributes` | Required | Object mapping attribute IDs to outgoing ratios; 2–64 members in an enabled group. |
| `target` | Required in replacement | Receiving group member. Forbidden in combination groups. |
| `redirect_translation` | `true` | In replacement mode, use the target's translation key for source attribute names. |
| `duplicate_policy` | `"keep_all"` | Preserve contributions with the same UUID across different native attributes. Use `"prefer_self"` to keep only one. |

Do not specify `mode`: `replace.json` and `combine.json` select it. Unknown fields are rejected to catch misspellings.

### Duplicate UUID policy

With `keep_all`, the same UUID stored under two different attributes contributes twice. With `prefer_self`, the receiving attribute's native modifier wins first; remaining collisions are resolved by the order of IDs in `attributes`. Deduplication spans all operation types. A zero-ratio source exports nothing and does not occupy a UUID slot.

### Translation behavior

Replacement redirects standard `Attribute.getDescriptionId()` reads to the target's translation key. Names follow the selected game language. Combination keeps separate names. Translation redirection follows global rules even if a particular entity skips a group because it lacks a member.

This does not rewrite registry IDs or item modifier entries. Tooltips can contain multiple lines with the same translated name, and their displayed numbers can still be the original unscaled amounts. Hardcoded names, cached components, or custom overrides may need additional compatibility work.

## Limits and migration

- Each input file: at most 64 KiB and 256 group entries, including disabled entries.
- Combined active normalized rules: at most 64 KiB and 256 groups.
- Each enabled group: 2–64 attributes. Large groups with frequently changing modifiers cost more to recalculate.
- Ratios have no fixed upper bound, but must be finite and nonnegative. Very large ratios can reach attribute limits.
- If neither new file exists and `config/attribute_bridge.json` exists, its groups are split automatically by their old modes. The original file is retained.
- Once the new files exist, the legacy file is not read. If just one new file exists, the missing file is generated with empty rules.

[[Configuration tutorial|Configuration]] · [[Commands and troubleshooting|Troubleshooting]]
