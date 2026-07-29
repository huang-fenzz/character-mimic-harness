# 精修修复 · Prompt 模板

> **这是 LILITH 专用版。** 如果你要生成自己的角色，去 [GENERIC-TEMPLATE.md](GENERIC-TEMPLATE.md) 填表。

> **用途**：场景生成后，对不完美的细节进行针对性修复。不重跑全管线。

## 核心原则

**只修故障点，不重来**。每次 edit 聚焦 1-2 个问题，修完对照面参打勾。

## 修复检查清单

每次生成场景图后逐项核对：

```
□ 脸型一致？         → 参考面参图对比
□ 纹身在且位置正确？   → 对照面参特征清单
□ 唇钉在且位置正确？   → 对照面参特征清单
□ 甲油颜色一致？      → 对照面参特征清单
□ 发型/发色一致？     → 对照面参特征清单
□ 体型比例正常？      → 无扭曲/变形
□ 肤色自然？          → 未受光源漂移影响
```

## 模板：单特征修复

```text
保持与原始生成图完全一致，只修复以下 1 处细节：

修复目标：
- [具体特征，例如：左臂内侧文字纹身未显示]
- [期望状态，例如：恢复为与面参一致的黑色文字纹身，位置在左前臂内侧]

禁止：
- 改变脸型、五官、肤色、发型
- 改变场景氛围、光照、构图
- 引入新的变化
```

## 模板：双特征修复

```text
保持与原始生成图完全一致，只修复以下 2 处细节：

修复 1：
- 问题：
- 期望：

修复 2：
- 问题：
- 期望：

禁止：
- 改变脸型、五官、肤色、发型
- 改变场景氛围、光照、构图
```

## 实战案例：LILITH 健身房纹身修复

**原始生成问题**：左臂纹身完全消失，唇钉位置偏移。

**修复 prompt**：

```text
Keep everything EXACTLY the same as the current image. Fix ONLY these 2 issues:

Fix 1 — Tattoo restoration:
- Left inner forearm text tattoo is missing → Restore the same black text tattoo 
  visible on inner left forearm, matching the reference image placement

Fix 2 — Lip ring correction:
- Silver lip ring drifted too far right → Reposition to center under bottom lip,
  matching reference

DO NOT:
- Change face shape, skin tone, hairstyle, or makeup
- Change gym lighting, mirror reflections, or background
- Alter body proportions or pose
- Remove existing sweat/sheen on skin
```

**结果**：1 次 edit 即修复，面参比对通过。

## 实战案例：LILITH 微醺肤色漂移

**原始生成问题**：夜景闪光灯导致肤色偏黄/偏暖。

**修复 prompt**：

```text
Keep everything exactly the same as current image. Only adjust:

Skin tone: Restore to natural cool-toned Asian skin matching reference.
          Reduce warm/yellow cast from flash while keeping flash intensity.

DO NOT change: facial features, expression, lighting atmosphere, background
```

**结果**：3 次迭代，肤色逐步接近面参标准。

## 修复迭代统计（基于 LILITH 9 场景）

| 问题类型 | 出现频率 | 平均修复次数 |
|---------|---------|------------|
| 纹身消失 | 6/9 | 1.2 |
| 唇钉位置偏移 | 3/9 | 1.0 |
| 肤色漂移 | 3/9 | 2.0 |
| 脸型微偏 | 2/9 | 1.0 |
| 综合通过 | 9/9 | 2.8 |

## 常见错误

❌ **在修复 prompt 里改场景**——修复 prompt 只修角色特征，不要碰场景描述
❌ **一次修太多问题**——每次 edit 最多修 2 个问题，超过 2 个问题考虑重新生成
❌ **不检查就开始下一张**——每张 edit 后必须对照面参打勾确认
