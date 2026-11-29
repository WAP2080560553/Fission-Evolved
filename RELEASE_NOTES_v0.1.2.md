# v0.1.2 — GT 5.09.54.275 / GTNH 2.9.1 兼容修复

## 修复内容

GTNH 2.9.1 使用的 GregTech 5.09.54.275 中，`MultiblockTooltipBuilder` 只保留了：

```java
toolTipFinisher()
toolTipFinisher(String...)
toolTipFinisher(EnumChatFormatting, int)
```

而 Fission Evolved 0.1.1 是针对更新版 GT 编译的，`MTEFissionReactor` / `MTEColossalFissionReactor`
的 `createTooltip()` 调用了并不存在的重载：

```java
toolTipFinisher(EnumChatFormatting, int, String[])
```

结果在 GT 初始化机器 tooltip（`MachineTooltipsLoader.run()`，位于
`GTMod.onPostInitialization()`）时抛出：

```
java.lang.NoSuchMethodError: 'gregtech.api.util.MultiblockTooltipBuilder
gregtech.api.util.MultiblockTooltipBuilder.toolTipFinisher(net.minecraft.util.EnumChatFormatting, int, java.lang.String[])'
```

该异常被 FML 的 Guava EventBus 吞掉并记在 `gregtech` 名下，随后 log4j2 在生成完整堆栈时又因
`Class bytes are null for net.minecraft.item.ItemBlock` 二次崩溃，导致崩溃报告里只剩噪声，
真实原因（本 mod）被完全掩盖——表现为 "Initializing game" 阶段
`POSTINITIALIZATION → AVAILABLE` 转换失败。

## 实现方式

新增 `dshpatch.TooltipFix`，补齐缺失的重载；把 4 个类（基类 + `META-INF/versions/17/` 多版本副本）
里的 `invokevirtual` 调用改写为 `invokestatic dshpatch/TooltipFix.toolTipFinisher(...)`。
额外 tooltip 行通过 `addInfo(String)` 加入后，再调用 GT 真实存在的 `toolTipFinisher(color, tier)`，
显示效果等价，游戏逻辑零改动。

## 版本号

`0.1.1` → `0.1.2`，同步修改：

- `mcmod.info` → `"version"`
- `META-INF/MANIFEST.MF` → `Specification-Version` / `Implementation-Version`
- `com/shenfnx/fissionevolved/Tags.VERSION`

## 验证

- 4 个补丁类 + 兼容层均通过 `javap -p -c` 完整解析，无 `Error:`；
- 兼容层以 `--release 17`（major 61）编译，Java 17 / 21 / 25 均可加载；
- 在 GTNH 2.9.1（GT 5.09.54.275，Java 25）实测可进入主菜单——即原先必然崩溃的
  `MachineTooltipsLoader` tooltip 循环已完整执行。

## 使用

把 `fissionevolved-0.1.2.jar` 放入 `mods/`，删除旧的 `fissionevolved-0.1.1.jar` 即可。
