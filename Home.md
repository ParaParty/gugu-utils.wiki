# 欢迎查看 GuGu Utils 的Wiki

### 旧版文档

*文档更新中，以前版本的功能看这里*

[Zenscript格式](https://github.com/ParaParty/gugu-utils/wiki/Modular-Machienary-Addon-CraftTweaker)
[JSON格式](https://github.com/ParaParty/gugu-utils/wiki/Modular-Machienary-Addon-JSON)

### 注意事项

部分输入/输出支持两种模式：PerTick和普通输入

PerTick输入会在合成阶段每tick均检测消耗并会在合成失败的时候进度归0 *这是模块化机械原版的特性*

因为部分实现的原因，本mod里面所有消耗材料的PerTick输入输出在JSON格式下均需要额外指定time字段

该字段值为合成表处理的时间，用于在计算在JEI中显示的总消耗量

而使用ZenScript格式不需要指定此字段因为已经在代码内计算过了

同时，模组对模块化机械设定添加了一些参数 请参阅 [模块化机械改进](https://github.com/ParaParty/gugu-utils/wiki/ModularMachinery-Support)

### 支持的模组列表（WIP）

- [Thaumcraft 支持](https://github.com/ParaParty/gugu-utils/wiki/Thaumcraft-Support)
- [PneumaticCraft 支持](https://github.com/ParaParty/gugu-utils/wiki/PneumaticCraft-Support)
- [Botania 支持](https://github.com/ParaParty/gugu-utils/wiki/Botania-Support)
- [Nature's Aura 支持](https://github.com/ParaParty/gugu-utils/wiki/NaturesAura-Support)
- [Astral Sorcery 支持](https://github.com/ParaParty/gugu-utils/wiki/AstralSorcery-Support)
- [Embers 支持](https://github.com/ParaParty/gugu-utils/wiki/Embers-Support)
- [原版的一些增强](https://github.com/ParaParty/gugu-utils/wiki/Vanilla-Support)



