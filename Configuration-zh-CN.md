[[English|Configuration]] | [[简体中文|Configuration-zh-CN]]

# 配置教程

编辑 `config/attribute_bridge/` 中的文件。这是服务端规则，客户端自动接收。两份文件的根节点均为 JSON 对象，包含 `schema_version: 1` 和 `groups` 数组。

## 替换示例

下面把攻击力修饰符的 50% 转给护甲。这是跨玩法数值的演示，整合包应根据实际属性含义选择倍率。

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

使用上述示例时，**`combine.json`** 保持为空规则：

```json
{
  "schema_version": 1,
  "groups": []
}
```

攻击力的 `+10` 修饰符会给护甲贡献 `+5`，不再增加攻击力。护甲自身修饰符保持原值。没有其他修改时，玩家基础攻击力仍为 `1`。

`target` 必须也写进 `attributes`。替换模式中，目标自身的倍率不参与计算，因为自身修饰符不会向自身再输出一份。

## 合成示例

要用同一组属性尝试下面的合成模式，先将 `replace.json` 改成上面的空规则，再填写：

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

合成组不要填写 `target`。

假设攻击力原生有 `+10` 修饰符，护甲原生有 `+4` 修饰符：

| 接收属性 | 参与原版运算与范围限制之前的修饰符贡献 |
| --- | --- |
| 攻击力 | 自身 `+10`，加护甲的 `+4 × 2`，合计 `+18` |
| 护甲 | 自身 `+4`，加攻击力的 `+10 × 0.5`，合计 `+9` |

之后双方分别按自身基础值及原版规则计算，所以最终值不一定相等。

## 倍率含义

- 键为属性的注册 ID，数值为它**向外输出**修饰符的倍率。
- `1` 为原值；`0.5` 为一半；`2` 为两倍；`0` 为不向外输出。
- 倍率须为有限、非负数，不能填写负数或 `"50%"` 这样的字符串。
- 自身修饰符不乘自身倍率。
- 三种原版运算类型保持原样：`ADDITION`、`MULTIPLY_BASE`、`MULTIPLY_TOTAL`。
- `+20%` 的修饰符乘 `0.5` 后为 `+10%`，缩放的是加成数值，不是整个乘数或属性最终值。
- 每个接收方只读取其他成员的原生修饰符，桥接结果不会再次反馈到组内。
- 合成组超过两个成员时，每个来源向其他每个成员输出同一份按倍率缩放的贡献。

## 两份文件共同遵守的规则

一个属性在两个文件成功加载的启用组中只能出现一次。已加载组的名称也须唯一。多个来源汇入一个目标时，应放进同一个替换组。

旧的属性数组写法仍可读取，等价于所有成员倍率都是 `1`。新配置建议使用对象写法。

编辑后执行 `/attributebridge reload`。任一文件无效或规则冲突都会使整次重载失败，保留之前生效的规则。升级 JAR 后，正在运行的旧客户端或服务端需要重启。

继续阅读：[[字段参考|Reference-zh-CN]] · [[命令与排错|Troubleshooting-zh-CN]]
