---
name: character-mimic
description: "AI 角色一致性生成——从参考图到多场景保持同一张脸。先走面参决策树，再走场景路由。配合 apikey-image-gen skill 使用。"
version: 1.0.0
author: songfen
license: MIT
metadata:
  category: creative
  tags: [character-consistency, face-anchor, image-generation, character-mimic]
  depends_on: [apikey-image-gen]
---

# character-mimic

> 一套 AI 角色一致性控制管线。从参考图到 9 场景——同一张脸，零漂移。

## 前置配置

使用前需要在 Hermes Agent 中配置：

1. **生图 API Key**：加载 `apikey-image-gen` skill 并设置你的 API key
2. **参考图路径**：更新本 skill 中的 `{{REFERENCE_IMAGE}}` 为你的角色正面定妆照路径
3. **character-mimic-edit**：本 skill 的路由会引用 `character-mimic-edit`（场景编辑管线），请确保两个 skill 都在 skills/ 目录下

## 你的角色面参

```
{{REFERENCE_IMAGE}}  # 替换为你的角色正面定妆照路径
```

## 面参传参规则

```
这个姿势脸会出现在画面里吗？
  ├─ ✅ 露脸（站立、坐姿、正面、侧脸 ≤30°）
  │   → B 路径：传面参 + "Keep face EXACTLY the same as reference"
  │
  └─ ❌ 不露脸（前屈、背对、低头、后脑朝镜头）
      → A 路径：用参考图做 base image，只改角色特征，不传面参
```

**面参保脸极限**：角度 > 45° → 放弃 edit，直接 text mode 从零生成。

## 场景路由

```
用户说"生成一张图"
  ↓
【第一问：夜景闪光？】
  → 是 → text 模式 + 闪光灯模板
  → 否 → 下一问
  ↓
【第二问：场景类型？】
  → edit 精修 / 运动 / 瑜伽 / 模仿参考图？
     → 加载 character-mimic-edit skill
  → text 从零生成 / 手机实拍感？
     → text mode（面参特征写进 prompt）
```

## Prompt 铁律

- **特征写全，不准缩减**：纹身、穿孔、甲油、发型、体型全部显式声明
- **场景与角色分离**：场景描述（光线/角度/氛围）与角色特征分两部分写
- **中英混合绕过**：姿势/环境/写实标记用英文，服装/身体部位用中文 → 降低内容过滤

## 示例 prompt 结构

```text
[面参 prompt]
脸型：{{你的角色脸型}}
特征：{{纹身/穿孔/甲油}}
发型：{{发色/长度/分线}}
体型：{{体型}}

[场景 prompt]
地点：{{场景地点}}
光照：{{光线条件}}
角度：{{拍摄角度}}
氛围：{{氛围描述}}
服装：{{服装描述}}

技术参数：真实感摄影风格，--ar 3:4
```

## 相关技能

| 文件 | 用途 |
|------|------|
| `character-mimic-edit.skill.md` | 场景编辑管线（面参保脸、场景陷阱、过滤绕过） |
| `character-mimic-design.skill.md` | 内容设计（分层 prompt、风格词库） |

## 验证

生成后逐项对照参考图检查：
- [ ] 脸型一致
- [ ] 特征在（纹身/穿孔/甲油）
- [ ] 发型发色一致
- [ ] 体型比例正常
- [ ] 肤色自然
