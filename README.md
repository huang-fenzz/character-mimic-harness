# Character Mimic Harness

> **不要靠运气生成同一张脸。**

一套 AI 角色一致性控制管线，让同一个 AI 角色在任意场景下保持像素级面保一致。

> ⚠️ **这是 prompt 工程方法论仓库，不是代码库。** LILITH 面参原图不在此仓库中——你可以上传自己的真人照或通过 AI 生成一张角色形象照作为参考图。想看 LILITH 怎么做 → [验证案例](#验证案例--lilith)

![LILITH 角色定妆](assets/lilith-character.png)

---

## 🚀 快速开始

### 大多数人：3 分钟跑出第一张图

→ **[QUICKSTART.md](QUICKSTART.md)** — 填表 → copy-paste 到 Midjourney / Stable Diffusion。

不需要装 Hermes Agent，不需要读框架文档。含常见翻车修复。

### 直接用 prompt 模板（不用任何 agent）

→ **[GENERIC-TEMPLATE.md](cases/lilith-face-consistency/prompts/GENERIC-TEMPLATE.md)** — 填 `{{变量}}` → 贴到 Midjourney / Stable Diffusion

### Hermes Agent 用户：三步跑起来

1. **配置生图 API Key**：接入你自己的图片生成 API key（如 Midjourney、Stable Diffusion、NanoBanana、Image2 等）
2. **加载技能**：将 `skills/` 目录下的文件复制到你的 Hermes skills 目录：
   ```bash
   cp skills/character-mimic.skill.md ~/.hermes/profiles/<your-profile>/skills/creative/
   cp skills/character-mimic-edit.skill.md ~/.hermes/profiles/<your-profile>/skills/creative/
   ```
3. **设置参考图**：编辑 `character-mimic.skill.md`，把 `{{REFERENCE_IMAGE}}` 替换为你的角色正面定妆照路径

然后对 Hermes 说：**「帮我用参考图生成一个角色在咖啡馆的场景」**

---

## 框架总览

| 维度 | 定义 | 验证状态 |
|------|------|---------|
| **Face Anchor** | 面参锚定 — 一张参考图锁定全量特征 | ✅ LILITH |
| **Scene Adapt** | 场景自适应 — 光照/角度/氛围可变，脸不变 | ✅ LILITH |
| **Fail Recovery** | 故障回退 — 特征丢失时自动修正 | ✅ LILITH |
| **Pipeline Trace** | 过程可溯 — 每一步有据可查 | ✅ LILITH |

## 验证案例 · LILITH

**LILITH** 是本框架的标杆验证。同一个 AI 角色出现在 **9 个不同场景**下——自然光、暗场、夜景闪光、倒置角度——**每一张都是同一张脸**。

<p align="center">
  <img src="cases/lilith-face-consistency/scenes/星巴克-01-站姿咖啡师-v4.png" width="30%"/>
  &nbsp;
  <img src="cases/lilith-face-consistency/scenes/运动系列-晨跑-01迎光.png" width="30%"/>
  &nbsp;
  <img src="cases/lilith-face-consistency/scenes/微醺系列-微醺莉莉丝-A-前趴撑桌.png" width="30%"/>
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

> 详细文档：[cases/lilith-face-consistency/](cases/lilith-face-consistency/)

---

## 仓库结构

```
character-mimic-harness/
├── README.md                        ← 你在这里
├── QUICKSTART.md                    ← 💨 3 分钟跑出第一张图
├── skills/                          ← 🔧 Hermes Agent 可执行技能
│   ├── character-mimic.skill.md     ← 主技能（路由 + 面参决策）
│   └── character-mimic-edit.skill.md ← 编辑技能（场景陷阱 + 过滤绕过）
├── framework/                       ← 四维框架文档
├── methodology/                     ← 管线方法论 + 场景陷阱 + 过滤绕过
├── cases/lilith-face-consistency/   ← 标杆验证案例
│   ├── pipeline.md                  ← 四步管线文档
│   ├── results.md                   ← 9 场景验证结果
│   ├── prompts/                     ← 可直接 copy-paste 的 prompt 模板
│   └── scenes/                      ← 30 张场景对比图
└── assets/                          ← 头图
```

## License

MIT

## 作者

**songfen** · AI 解决方案架构师 · [@huang-fenzz](https://github.com/huang-fenzz)
