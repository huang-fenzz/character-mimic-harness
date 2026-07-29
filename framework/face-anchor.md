# 维度一 · Face Anchor · 面参锚定

> **一张参考图锁定全量特征。后面所有生成都对齐这张。**

## 定义

Face Anchor 是管线的第一步，也是最重要的一步。用一张高分辨率正面参考图，显式定义角色的全量视觉特征：

- **脸部**：脸型、五官比例、肤色、妆容
- **身体特征**：纹身位置/图案、唇钉、甲油颜色、体型
- **发型**：颜色、长度、分线、质感
- **配饰**：戒指、项链、手表

## 为什么需要这一步

AI生成模型（Midjourney/Stable Diffusion/Flux）在换场景时，默认会随机变化角色的细节特征。同一个角色换一个prompt就"变了一个人"。

Face Anchor 的作用是用**一张参考图作为硬约束**，让模型知道"这是同一个人的所有特征清单"。

## 实现方式

1. 选择/生成一张高分辨率正面角色参考图（画质越高越好）
2. 在 prompt 中显式调用参考图作为 edit 模式的 base image
3. 每次生成时，用 `Keep face EXACTLY the same as reference` 等指令锁定面部
4. 场景/服装/姿势单独控制，不覆盖特征

## LILITH 案例中的效果

LILITH 的面参是坐石墩举杯正面照。从那以后，所有 9 个场景下的 LILITH：
- 纹身位置零偏移
- 唇钉始终存在
- 甲油颜色一致
- 脸型比例不变

> 详细验证数据：[../cases/lilith-face-consistency/results.md](../cases/lilith-face-consistency/results.md)
