[[English|Home]] | [[简体中文|Home-zh-CN]]

# Attribute Bridge

Bridge attribute modifiers between Minecraft mods with configurable conversion ratios.

**Documentation version:** 1.0.3 · **Minecraft:** 1.20.1 · **Loader:** Forge · **Java:** 17

Developed against Forge 47.4.23. Install matching Attribute Bridge versions on both the client and server. Singleplayer uses the integrated server's configuration.

## What it does

| Mode | Source attributes | Receiving attributes |
| --- | --- | --- |
| Replacement | Their modifiers stop affecting their own values. | One target receives weighted contributions from the other members, plus its own modifiers. |
| Combination | Every member keeps its own modifiers. | Every member also receives weighted contributions from all other members. |

**Base values stay with their original attributes.** Replacement does not completely disable the source attribute's base behavior. Conversion ratios scale outgoing modifier amounts, not final attribute values.

## Get started

1. Download the JAR from [Releases](https://github.com/hp3081925122/Attribute-Bridge/releases).
2. Install it in the client and server `mods` folders. Use Java 17 and Minecraft 1.20.1 Forge.
3. Start the server or enter a singleplayer world once to generate the configuration folder.
4. Add rules using the [[configuration tutorial|Configuration]]. Rules are empty by default.
5. Run `/attributebridge reload` with operator permission after editing the files.

```text
config/attribute_bridge/
├── replace.json
└── combine.json
```

The filename selects the mode. Do not add a `mode` field inside a group.

## Documentation

- [[Configuration tutorial|Configuration]] — complete examples for both modes and conversion ratios.
- [[Field reference|Reference]] — defaults, duplicate UUID handling, synchronization and migration.
- [[Commands and troubleshooting|Troubleshooting]] — inspect effective modifiers and diagnose common problems.
- [[简体中文文档|Home-zh-CN]]

## Links

[Source code](https://github.com/hp3081925122/Attribute-Bridge) · [Downloads](https://github.com/hp3081925122/Attribute-Bridge/releases) · [Report an issue](https://github.com/hp3081925122/Attribute-Bridge/issues)
