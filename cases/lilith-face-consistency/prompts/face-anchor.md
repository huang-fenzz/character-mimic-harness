# 面参锚定 · Prompt 模板

> **这是 LILITH 专用版。** 如果你要生成自己的角色，去 [GENERIC-TEMPLATE.md](GENERIC-TEMPLATE.md) 填表。

> **用途**：锁定角色的全量视觉特征，后续所有生成都对齐这张参考图。

## 第一步：拍摄/选择参考图

选择一张正面、高分辨率、光线均匀的角色参考图。参考图需清晰展示：

- 脸型、五官比例
- 纹身位置和图案
- 唇钉/耳钉位置
- 甲油颜色
- 发型/发色
- 体型特征

## 第二步：提取特征清单

以 LILITH 为例：

```
LILITH 面参特征清单：
- 脸型：鹅蛋脸，下颌线柔和
- 肤色：自然亚洲肤色，冷调偏白
- 纹身：左臂内侧一行文字纹身、背部脊柱线纹身
- 唇钉：下唇正中，银色小环
- 甲油：黑/深色系
- 发型：长直黑发，中分
- 体型：纤细，B-cup
- 妆容：淡妆，自然眉形，裸色唇
```

## 第三步：面参 prompt（中文）

```text
保持与参考图完全一致的面部特征：

脸部：
- 鹅蛋脸，下颌线柔和，自然亚洲肤色（冷调偏白）
- 淡妆、自然眉形、裸色唇

特征：
- 左臂内侧文字纹身完整可见
- 下唇正中银色唇钉
- 指甲为黑色甲油

发型：
- 长直黑发，中分，质感自然

体型：
- 纤细身形，B-cup

禁止：改变脸型、肤色、纹身位置、发型、妆容风格
```

## 第四步：面参 prompt（English version）

```text
Keep face EXACTLY the same as the reference image:

Face structure:
- Oval face with soft jawline, natural Asian skin tone (cool undertone, fair)
- Light natural makeup, straight brows, nude lips

Distinctive features:
- Text tattoo on inner left forearm — keep visible
- Silver lip ring centered under bottom lip
- Black nail polish

Hair:
- Long straight black hair, center part, natural texture

Body type:
- Slim build, B-cup

DO NOT: alter face shape, skin tone, tattoo placement, hairstyle, or makeup style
```

## 使用方式

1. 将参考图上传到你的 AI 画图工具（Midjourney/Stable Diffusion/DALL·E）
2. 将上述 prompt 拼接在场景描述 prompt 的**前面**
3. 使用 edit / img2img 模式，以参考图为 base image
4. 每次生成后，对照特征清单逐项检查

## 常见问题

**Q: 纹身一直在掉怎么办？**
A: 在 prompt 里把纹身放在最高优先级。英文用 `MUST have` 替代 `keep visible`。

**Q: 换了场景后脸型还是变了？**
A: 尝试降低角度差（< 30°），或者换一张接近目标角度的参考图做 edit 的 base image。
