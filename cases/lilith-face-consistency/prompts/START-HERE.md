## 没时间看文档？

→ **[QUICKSTART.md](QUICKSTART.md)** — 3 分钟跑出第一张图（含 Midjourney / Stable Diffusion 具体操作）

---

## 你是新角色还是 LILITH？

**→ 如果是你自己的角色**：打开 [GENERIC-TEMPLATE.md](GENERIC-TEMPLATE.md)，填表后用模板。

**→ 如果你想理解 LILITH 是怎么做的**：读下面的 LILITH 专题模板。

**→ 如果你想直接生成 LILITH**：你需要 LILITH 面参图（本仓库不包含面参原图，参考图见 `scenes/` 目录下的对比）。

---

## Step 0：准备

1. **挑选参考图**：一张正面、高分辨率的角色定妆照
2. **安装工具**：Midjourney / Stable Diffusion / Flux（任意支持 edit/img2img 模式的 AI 画图工具；如果你用 API 而非 Web UI，建议 `dashscope` 或 `openai` 的 Images API）
3. **先看** [pipeline-architecture.md](../../../methodology/pipeline-architecture.md) 理解面参 A/B 路径决策（3 分钟）

## Step 1：面参锚定（20 分钟）

→ 用 [GENERIC-TEMPLATE.md](GENERIC-TEMPLATE.md) 填你自己的角色
→ 或参考 LILITH 的完整填写案例：[face-anchor.md](face-anchor.md)

1. 从参考图提取你的角色特征清单
2. 用模板写一面参 prompt（中英文各一版）
3. **这步一旦确定，后续所有生成都用它，不改动**

## Step 2：场景生成（每场景 10-20 分钟）

→ 场景 prompt 模板：[GENERIC-TEMPLATE.md](GENERIC-TEMPLATE.md)（第三步）
→ LILITH 三个完整示例：[scene-generate.md](scene-generate.md)

1. 选一个简单的场景开始（正面、自然光）
2. 面参 prompt + 场景描述拼接
3. 生成→检查→不满意就调整场景描述，**不要动面参部分**

## Step 3：精修修复（每场景 5-15 分钟）

→ 修复模板：[GENERIC-TEMPLATE.md](GENERIC-TEMPLATE.md)（第四步）
→ LILITH 实战案例：[edit-refine.md](edit-refine.md)

1. 对照检查清单逐项打勾
2. 发现问题 → 用修复模板做 edit，**只修故障点**
3. 参考 [scene-traps-guide.md](../../../methodology/scene-traps-guide.md) 处理常见陷阱
4. 遇到 502/400 查 [filter-bypass.md](../../../methodology/filter-bypass.md)

## Step 4：重复 2-3

目标：至少 5 个不同场景。优先覆盖：
- 1 个日常场景（自然光）
- 1 个暗场/侧光场景
- 1 个夜景/闪光场景
- 1 个高角度差场景（30°+）

## Step 5：验证

→ [../results.md](../results.md)

把你的验证结果做成表，记录每个场景的迭代次数和面保通过率。

## 如果你卡住了

| 症状 | 去看 |
|------|------|
| 不知道怎么开始 | GENERIC-TEMPLATE.md — 填表模板 |
| 每张脸都不一样 | face-anchor.md — 面参 prompt 写得不够详细 |
| 换了场景脸就崩 | scene-generate.md — 角度难度对照表 |
| 纹身一直消失 | edit-refine.md — 实战案例：纹身修复 |
| 遇到 502/400 错误 | ../../methodology/filter-bypass.md |
| 效果很「AI」太假 | ../../methodology/scene-traps-guide.md |
