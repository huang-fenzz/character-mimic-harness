# 场景陷阱与修复 · Scene Traps & Fixes

> LILITH 项目中踩过的坑——每个场景都有自己的陷阱。

## 陷阱速查表

| # | 陷阱 | 表现 | 修复 |
|---|------|------|------|
| ① | 第一人称 POV 多肢 | 手和脚出现在不应该的位置 | 写「Her own two legs」，紧构图 |
| ② | 人物朝向 | 角色面朝左但 prompt 写右 | 大写方向词，放 prompt 前 1/3 |
| ③ | 短裙→短裤 | AI 自动把 mini skirt 改成 shorts | 写「MINI SKIRT, NOT shorts」 |
| ④ | 自拍视角腿部畸变 | 前腿异常大、后腿异常小 | 切第三视角，显式写构图层级 |
| ⑤ | 面参近距 bias | edit 模式总是拉近镜头，不给你 wide shot | medium-wide (~25% frame) 是 sweet spot |
| ⑥ | 非常规姿势 | 蹲姿前倾低头等姿势 edit 出来比 text 更丑 | 🚫 放弃 edit → text mode 从零 |
| ⑦ | 东亚面部偏欧美 | 默认输出高加索脸 | 必须显式写完整东亚特征 |
| ⑧ | 唇钉被场景吞噬 | 围裙/领口/阴影把唇钉吃掉了 | 唇钉三级加强策略 |
| ⑨ | 墨镜/头盔对面参的影响 | 眼部被遮，面参验证不完整 | 这是合理降级，不修 |
| ⑩ | 暖金光线变黄橙 | warm golden 在模型输出里偏焦糖色 | 改用 creamy milky beige + no golden |

## 重点详解

### 面参近距 bias（陷阱⑤）

用面参做 edit 时，模型会继承面参的「近距」构图习惯。无论 prompt 里怎么写 wide shot，结果仍然是近景。

**判断规则**：
```
目标画幅？
  ├─ Close-up / Medium（人物 >30% frame）
  │   → edit mode + 面参 ✅
  │
  ├─ Medium-wide（人物 ~25% frame）← SWEET SPOT
  │   → text mode + 完整角色 prompt ✅
  │
  └─ Wide shot（人物 <15% frame）
      → text mode + 完整角色 prompt ✅
      → ❌ 两步法会失败（人物太小，edit 无法修脸）
```

### 东亚面部特征（陷阱⑦）

AI 画图工具的默认面部输出是欧美脸。**必须显式、逐项写东亚特征**：

```text
Small oval East Asian face, fair warm-toned skin,
almond-shaped eyes with narrow double eyelids,
slightly uptilted outer eye corners,
small straight nose with narrow bridge,
full lower lip, natural straight eyebrows.
```

❌ 「Asian face」一个词 → 模型会忽略
❌ 「small oval face, delicate features」→ 默认仍输出欧美脸
✅ 必须完整描述并放在 prompt 前 1/3

### 唇钉三级加强（陷阱⑧）

唇钉在编辑模式下被场景吞噬是最高频的修正项。

| 级别 | 适用 | 写法 |
|------|------|------|
| 1 | 近距离、光照好 | `small silver lip ring on lower lip, clearly visible` |
| 2 | 远距、侧脸、水反光 | 中文加强版：「极度重要：下唇银色唇钉必须非常突出」 |
| 3 | 顽固场景（围裙/领口遮挡） | ALL CAPS 结构性声明：`THE LIP RING IS THE MOST CRITICAL DETAIL` |

### 暖金光线陷阱（陷阱⑩）

`warm golden afternoon sunlight` → 输出偏黄橙，不是奶白。

**正确写法**：
```text
Creamy milky beige soft diffused light,
no golden tones, no warm orange hues, no cold white.
```

### 自拍视角「手在后方」构图（陷阱④扩展）

自拍视角中，当用户说「手在后方拿手机」时：
- ❌ 手臂伸向前方 → 第三视角
- ✅ 手臂从脖子后方绕到脑后 → 真自拍

Prompt 必须写：`Her hand reaches from the back of her neck, curves behind her head, holds smartphone BEHIND her helmet`
