# Character Mimic Harness

> **不要靠运气生成同一张脸。**

一套 AI 角色一致性控制管线，让同一个 AI 角色在任意场景下保持像素级面保一致。

![LILITH 角色定妆](assets/lilith-character.png)

---

## 框架总览 · Four Dimensions

| 维度 | 定义 | 一句话 | 验证状态 |
|------|------|--------|---------|
| **Face Anchor** | 面参锚定 — 一张参考图锁定全量特征 | 脸型、纹身、唇钉、甲油、发型全部对齐 | ✅ LILITH |
| **Scene Adapt** | 场景自适应 — 同一张脸进入任意场景 | 光照/角度/氛围可变、脸不变 | ✅ LILITH |
| **Fail Recovery** | 故障回退 — 特征丢失时自动修正 | 纹身消失了？edit 精修补回来 | ✅ LILITH |
| **Pipeline Trace** | 过程可溯 — 每一步都有据可查 | 参考图 → prompt → edit → 精修 → 交付 | ✅ LILITH |

---

## 为什么叫 Harness？

> 别人在做 AI 能跑多快。
> 你做的事是 AI 只能在你划的边界里跑。

Harness 是缰绳。不是限制 AI，是**控制 AI**——让它每一次产出都符合预期。这张缰绳系在四个点上：脸、场景、故障修复、全过程可溯。

---

## 验证案例 · LILITH

**LILITH** 是本框架的标杆验证。同一个 AI 生成的角色，出现在 **9 个不同场景**下——自然光、暗场、夜景闪光、倒置角度——**每一张都是同一张脸**。

<p align="center">
  <img src="cases/lilith-face-consistency/scenes/星巴克-01-站姿咖啡师-v4.png" width="30%" alt="星巴克"/>
  &nbsp;
  <img src="cases/lilith-face-consistency/scenes/运动系列-晨跑-01迎光.png" width="30%" alt="晨跑"/>
  &nbsp;
  <img src="cases/lilith-face-consistency/scenes/微醺系列-微醺莉莉丝-A-前趴撑桌.png" width="30%" alt="微醺酒吧"/>
</p>

| 场景 | 光照 | 面部角度 | 一致性 |
|------|------|---------|--------|
| 星巴克 | 自然光/阴天 | 正面 0° | ✅ |
| 健身房 | 暗场/顶光 | 侧 45° | ✅ |
| 瑜伽 · 轮式 | 室内暖光 | 倒置 180° | ✅ |
| 晨跑 | 户外自然光 | 俯拍 30° | ✅ |
| 户外骑行 | 混合光 | 侧 45° | ✅ |
| 微醺酒吧 | 夜景闪光 | 正面半身 | ✅ |
| 网球 | 户外自然光 | 坐姿侧面 | ✅ |
| 居家 · 抱兔 | 暖光 | 正面跪坐 | ✅ |
| 碎花裙 | 夜景闪光 | 正面全身 | ✅ |

详细验证文档：[cases/lilith-face-consistency/](cases/lilith-face-consistency/)
>
> 想直接上手复现？从 [prompts/START-HERE.md](cases/lilith-face-consistency/prompts/START-HERE.md) 开始。

---

## 仓库结构

```
character-mimic-harness/
├── README.md                        ← 你在这里
├── framework/                       ← 四维框架
│   ├── face-anchor.md               ← 维度一：面参锚定
│   ├── scene-adapt.md               ← 维度二：场景自适应
│   ├── fail-recovery.md             ← 维度三：故障回退
│   └── pipeline-trace.md            ← 维度四：过程可溯
├── methodology/                     ← ⚡ 管线方法论（实战踩坑）
│   ├── pipeline-architecture.md     ← 四条入口 + 面参决策
│   ├── scene-traps-guide.md         ← 10 大场景陷阱及修复
│   └── filter-bypass.md             ← 内容过滤绕过策略
├── cases/lilith-face-consistency/   ← 标杆验证案例
│   ├── README.md                    ← 案例总览
│   ├── pipeline.md                  ← 四步管线文档
│   ├── prompts/                     ← 可复用 prompt 模板
│   ├── scenes/                      ← 9 场景对比图
│   └── results.md                   ← 面保一致性验证结果
└── assets/                          ← 头图/示意图
```

---

## 适用谁

- **AI 解决方案架构师**：需要一套结构化 AI 可控性框架 + 验证案例
- **AI 角色创作者**：需要可复用的面保一致性 pipeline
- **B2B 售前 / 产品经理**：需要「AI 可控性」向客户展示的实物证据

---

## License

MIT

---

## 作者

**songfen** · AI 解决方案架构师 · [@huang-fenzz](https://github.com/huang-fenzz)
