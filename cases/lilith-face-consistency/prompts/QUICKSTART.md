# 3 分钟跑起来 · Quickstart

> 不看概念、不读框架——直接跑出第一张图。

## 你手上有啥？

| 情况 | 去 |
|------|-----|
| 我有参考图，想用 **Midjourney** | → 方案 A |
| 我有参考图，想用 **Stable Diffusion** | → 方案 B |
| 我啥都没有，就想看 LILITH 怎么弄的 | → 方案 C |

---

## 方案 A：Midjourney

### Step 1：上传参考图

把参考图拖进 Discord → 回车发送 → 右键「复制链接」→ 得到 `https://cdn.discordapp.com/...`

### Step 2：写 prompt

打开 [GENERIC-TEMPLATE.md](GENERIC-TEMPLATE.md)，填表 → 复制面参 prompt（中文版或英文版）。

### Step 3：第一次生成

```text
/imagine prompt: [参考图链接] [场景描述] [面参 prompt — 粘贴到这里] --ar 3:4 --style raw
```

**举例**（LILITH 星巴克场景）：

```text
/imagine prompt: https://cdn.discordapp.com/.../ref.png 
A young Asian woman standing behind a Starbucks counter, 
wearing green barista apron over white t-shirt,
natural daylight from window, soft overcast, 
medium shot, eye-level, realistic photography style --ar 3:4 --style raw
```

### Step 4：不完美？修

得到第一张图 → 点 `Vary (Region)` → 选需要修复的区域 → 输入修复指令：

```text
Keep everything same. Fix only: [要修什么]
```

→ 对照 [edit-refine.md](edit-refine.md) 的检查清单逐项打勾。

### Step 5：下一个场景

面参 prompt 不变 → 只改场景描述部分 → 重复 Step 3。

---

## 方案 B：Stable Diffusion (Automatic1111 / ComfyUI)

### Step 1：加载参考图

`img2img` tab → 上传参考图到 source。

### Step 2：写 prompt

```text
面参 prompt（从 GENERIC-TEMPLATE 复制）
场景 prompt（单独写）
Negative: deformed face, different face, missing tattoo, extra limbs, bad anatomy, plastic skin, 3d render, cartoon
```

### Step 3：参数

- Sampling: DPM++ 2M Karras
- Steps: 25-30
- CFG: 6-7
- Denoising: 0.35-0.45（从 0.35 开始，脸崩了就降低）

### Step 4：修图

SD 没有 Midjourney 的 Vary Region → 需要手动 img2img + ControlNet：
1. 打开 img2img → 上传不完美的图
2. ControlNet 挂上原始图（Reference 模式或 Canny）
3. Denoising 降到 0.2-0.3
4. 在 prompt 里只写修复目标

---

## 方案 C：我就看看 LILITH 咋做的

```text
1. 打开 scenes/ 目录看 9 张场景图
2. 打开 results.md 看到每张都通过了面保验证
3. 打开 pipeline.md 理解四步怎么串起来的
4. 打开 face-anchor.md 看 prompt 长啥样
5. 把 GENERIC-TEMPLATE.md 存下来，以后用
```

---

## 常见翻车

| 翻车 | 为什么 | 怎么办 |
|------|--------|--------|
| 第一张就完全不像参考图 | denoising 太高 / ref 权重太低 | MJ: 加 `--iw 2`；SD: denoising 降到 0.25 |
| 脸型对了但纹身没了 | prompt 里纹身优先级不够 | 英文写 `MUST keep tattoo visible`；中文写「纹身必须可见」 |
| 生成 4 张只有 1 张能用 | 正常情况 | MJ 选最好的 vary；SD 跑 4 张 batch |
| 修完纹身脸型又变了 | 修的东西太多 | 一次只修 1-2 个问题 |
