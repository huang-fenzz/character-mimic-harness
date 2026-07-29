# 通用模板 · Generic Character Template

> **注意**：如果你要生成的角色**不是** LILITH，从这里开始。
> 以下模板使用 `{{变量}}` 占位符，替换为你自己角色的特征即可。

## 第一步：面参 prompt（中文版）

```text
保持与参考图完全一致的面部特征：

脸部：
- {{脸型描述}}，{{下颌特征}}，{{肤色描述}}（{{色调}}）
- {{妆容描述}}

特征：
- {{纹身描述（如无则删除此行）}}
- {{穿孔描述（如无则删除此行）}}
- {{甲色描述}}

发型：
- {{发型描述}}，{{发色}}，{{分线方式}}

体型：
- {{体型描述}}

禁止：改变脸型、肤色、纹身位置、发型、妆容风格
```

## 第二步：面参 prompt（English version）

```text
Keep face EXACTLY the same as the reference image:

Face structure:
- {{face shape}} with {{jawline type}}, {{skin tone}} undertone {{fair/tan}}
- {{makeup style}}

Distinctive features:
- {{tattoo description — remove if none}}
- {{piercing description — remove if none}}
- {{nail description}}

Hair:
- {{hair style}}, {{hair color}}, {{parting}}

Body type:
- {{body type}}

DO NOT: alter face shape, skin tone, tattoo placement, hairstyle, or makeup style
```

## 第三步：场景生成模板

```text
[面参 prompt — 从这里复制上面的面参 prompt，不改动]

场景：
- 地点：{{地点}}
- 光照：{{光照}}
- 角度：{{角度}}
- 氛围：{{氛围}}
- 服装：{{服装}}
- 道具：{{道具}}

技术参数：
- {{画幅}}
- 真实感摄影风格
- 禁止：改变面部特征、纹身/穿孔位置、发型
```

## 第四步：故障修复模板

```text
保持与原始生成图完全一致，只修复以下 1 处细节：

修复目标：
- {{问题}}
- {{期望}}

禁止：
- 改变脸型、五官、肤色、发型
- 改变场景氛围、光照、构图
```

---

## 填表指南

### 脸型参考

| 中文 | English |
|------|---------|
| 鹅蛋脸 | Oval face |
| 瓜子脸 | Heart-shaped face |
| 圆脸 | Round face |
| 方脸 | Square jaw |
| 长脸 | Long face |

### 肤色参考

| 中文 | English |
|------|---------|
| 自然亚洲肤色偏冷白 | Cool-toned fair Asian skin |
| 暖调小麦色 | Warm olive-toned skin |
| 白皙粉调 | Fair skin with pink undertone |
| 冷白皮 | Pale cool-toned skin |

### 体型参考

| 中文 | English |
|------|---------|
| 纤细，B-cup | Slim build, B-cup |
| 标准，C-cup | Average build, C-cup |
| 运动型 | Athletic build |
| 丰满 | Curvy build |

---

> 看完模板不知道怎么填？回到 [LILITH 版 face-anchor.md](face-anchor.md) 看一个完整填写好的例子。
