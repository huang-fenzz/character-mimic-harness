# LILITH · AI 角色面保一致性 · 标杆案例

> 验证 [Character Mimic Harness](../../README.md) 框架在真实项目中的效果。

## 概述

LILITH 是一个 AI 生成的角色。她出现在 9 个不同的场景中——从星巴克到瑜伽馆、从晨跑路到微醺酒吧——**每一张都是同一张脸**。

这不是运气。这是一条四步管线，和三个月对 AI 输出一致性的死磕。

---

## 文档

| 文档 | 内容 |
|------|------|
| [prompts/QUICKSTART.md](prompts/QUICKSTART.md) | **💨 3 分钟跑出第一张图（Midjourney / SD）** |
| [prompts/START-HERE.md](prompts/START-HERE.md) | 5 步上手指南（概念 + 完整流程） |
| [prompts/GENERIC-TEMPLATE.md](prompts/GENERIC-TEMPLATE.md) | 通用模板（填你自己的角色） |
| [prompts/face-anchor.md](prompts/face-anchor.md) | 面参 prompt（LILITH 版·填表参考） |
| [prompts/scene-generate.md](prompts/scene-generate.md) | 场景生成 prompt（3 个完整示例） |
| [prompts/edit-refine.md](prompts/edit-refine.md) | 精修修复 prompt（含实战案例） |
| [pipeline.md](pipeline.md) | 四步管线详解 |
| [results.md](results.md) | 9 场景面保验证结果 |

---

## 快速验证

打开 [results.md](results.md)，翻到验证结果表。

- 9/9 场景面保一致性通过
- 平均迭代 2.8 次/场景
- 🌶️ 最难场景：瑜伽轮式（倒置 180°，5 次迭代）
- 🟢 最稳定：自然光场景（2 次以内）
