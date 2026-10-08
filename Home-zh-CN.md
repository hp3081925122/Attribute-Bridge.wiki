[[English|Home]] | [[简体中文|Home-zh-CN]]

# Attribute Bridge 中文文档

按可配置的比例，在不同属性之间桥接修饰符。

**文档版本：** 1.0.3 · **Minecraft：** 1.20.1 · **加载器：** Forge · **Java：** 17

开发环境为 Forge 47.4.23。客户端和服务端均需安装相同版本的 Attribute Bridge。单人游戏使用集成服务器的配置。

## 两种模式

| 模式 | 来源属性 | 接收属性 |
| --- | --- | --- |
| 替换 | 来源修饰符不再作用于来源属性自身。 | 一个目标接收其他成员按倍率转换的修饰符，同时保留自身修饰符。 |
| 合成 | 每个成员保留自身修饰符。 | 每个成员同时接收其他所有成员按倍率转换的修饰符。 |

**基础值始终保留在各自属性中。** 替换不会彻底关闭来源属性的基础行为。倍率缩放的是向外输出的修饰符数值，不是属性最终值。

## 快速开始

1. 从 [Releases](https://github.com/hp3081925122/Attribute-Bridge/releases) 下载 JAR。
2. 放入客户端和服务端的 `mods` 文件夹，使用 Minecraft 1.20.1 Forge 和 Java 17。
3. 启动服务端或进入一次单人世界，生成配置目录。
4. 按[[配置教程|Configuration-zh-CN]]添加规则。默认规则为空。
5. 编辑后使用管理员权限执行 `/attributebridge reload`。

```text
config/attribute_bridge/
├── replace.json
└── combine.json
```

模式由文件名决定，组内不要填写 `mode`。

## 文档导航

- [[配置教程|Configuration-zh-CN]]：两种模式的完整配置与倍率示例。
- [[字段参考|Reference-zh-CN]]：默认值、UUID 去重、同步和旧配置迁移。
- [[命令与排错|Troubleshooting-zh-CN]]：检查实际修饰符及处理常见问题。
- [[English documentation|Home]]

## 项目链接

[源码](https://github.com/hp3081925122/Attribute-Bridge) · [下载](https://github.com/hp3081925122/Attribute-Bridge/releases) · [反馈问题](https://github.com/hp3081925122/Attribute-Bridge/issues)
