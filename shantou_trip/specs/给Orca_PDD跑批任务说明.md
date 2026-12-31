# 任务说明：ComfyUI 批量图生图 —— 汕头之行 × 拼多多土味广告 LoRA

> 交付对象：云端电脑上的 Manager Jigu（可直接执行）
> 目标：用已部署的 PDD 土味广告 LoRA（Qwen-Image 2.1 架构）对 **43 张汕头旅行照片**做图生图，
> 生成 43 张「拼多多风格恶搞广告图」，成品回传给用户。

## 1. 输入

- **43 张参考图**（文件名 `01_D1_...jpg` ～ `43_D2_...jpg`）：已上传 GitHub 仓库 `Shr1mpTop/picgo-images`（public）
  - 获取：`git clone --depth 1 https://github.com/Shr1mpTop/picgo-images.git`，图在 `shantou_trip/graded/`
  - 把该目录 43 张 jpg 复制到 `D:\pdd_task\images\`（或改脚本里 `IMAGES_DIR`）。
- 文件名前两位数字 = 编号（01～43），与下方提示词表一一对应。

## 2. 环境（已全部就绪，无需下载任何模型）

| 组件 | 文件 | 位置 |
|---|---|---|
| UNET 底模 | `NoctQ_V4_int8_convrot.safetensors` | `models/diffusion_models/` |
| PDD LoRA | `nie3624_pddad_qwen21_v1.safetensors`（76MB） | `models/loras/` |
| 文本编码器 | `qwen3vl_8b_int8_convrot.safetensors` | `models/text_encoders/` |
| VAE | `qwen_image_2.1_vae_bf16.safetensors` | `models/vae/` |

- ComfyUI 本体：`D:\github\ComfyUI\ComfyUI`，API 默认 `http://127.0.0.1:8188`
  （若端口不同，改脚本里的 `SERVER`）。
- 开跑前自查（任选其一）：前端能打开；或 `GET http://127.0.0.1:8188/system_stats` 返回 200。

## 3. 工作流（API 格式，每张图一份，仅换参考图名/提示词/种子）

节点结构（全部原生节点）：

| 节点ID | 类 | 关键输入 |
|---|---|---|
| 2 | UNETLoader | `NoctQ_V4_int8_convrot.safetensors` |
| 3 | LoraLoaderModelOnly | `nie3624_pddad_qwen21_v1.safetensors`，strength 0.9 |
| 5 | CLIPLoader | `qwen3vl_8b_int8_convrot.safetensors`，type=qwen_image |
| 6 | VAELoader | `qwen_image_2.1_vae_bf16.safetensors` |
| 7 | LoadImage | 每张参考图（先 POST /upload/image 上传） |
| 8 | TextEncodeQwenImage21 | clip=5, vae=6, prompt=文案, negative_prompt="", resolution=1024, images=[["7",0]] |
| 9 | KSampler | model=3, positive=8.0, negative=8.1, latent=8.2, **steps=25, cfg=3.0, euler/simple, denoise=1.0**, seed 随机 |
| 10 | VAEDecode | samples=9, vae=6 |
| 11 | SaveImage | images=10, filename_prefix=`PDD_Ad_I2I` |

**重要 schema 说明**（本机 ComfyUI 为新版）：
- `TextEncodeQwenImage21` 的输入键为 `clip / prompt / negative_prompt / resolution / images`，无 `text` 与 `images.image_1`。
- 参考图接入方式：`"images": [["7", 0]]`（列表形式，已实测可用）。
- 该节点输出槽位：0=positive, 1=negative, 2=LATENT —— KSampler 的三个输入直接接它。
- 不要叠加任何 8 步 Turbo 加速 LoRA（会花屏）；不要开提示词扩写。

## 4. 生成参数与文案规则

- 触发词 `nie3624_pddad` 必须放在提示词最前面；`<image1>` 代表参考图主体。
- 画面中要出现的大字用中文双引号 `" "` 括起来。
- LoRA 强度 0.9；25 步；CFG 3.0；euler/simple；denoise 1.0；resolution 1024；negative_prompt 留空。
- 每张种子随机（1～2^31），不复刻。

## 5. 43 张图的文案一览（完整提示词已内嵌在脚本 `PROMPTS` 字典里）

| 编号 | 顶部大字 | 左侧竖排 | 底部大字 |
|---|---|---|---|
| 01 | 汕头直发 | 今日出发 | 包邮到家 |
| 02 | 树宅共生 | 冬暖夏凉 | 自带空调 |
| 03 | 老巷秘境 | 巷深0元 | 逛到迷路 |
| 04 | 百年公园 | 免费开放 | 来了不想走 |
| 05 | 百年铜像 | 猫都敬仰 | 瞻仰免费 |
| 06 | 镇宅神猫 | 抓鼠立誓 | 不好使遭雷劈 |
| 07 | 街头棋王 | 以棋会友 | 悔棋免谈 |
| 08 | 洁癖白猫 | 每日舔毛 | 干净得发光 |
| 09 | 落日大片 | 出片圣地 | 拍照免费 |
| 10 | 产地直供 | 现杀现卖 | 全网最低价 |
| 11 | 门缝神探 | 免费撸猫 | 撸坏包赔 |
| 12 | 家电维修 | 啥都能修 | 修不好不收钱 |
| 13 | 老街焕新 | 非遗味 | 全场9块9 |
| 14 | 百年老楼 | 黄昏限定 | 穿越感十足 |
| 15 | 百年商埠 | 小公园C位 | 打卡0元 |
| 16 | 熊猫上新 | 会爬楼 | 全网唯一 |
| 17 | 汕头玩具 | 产地直发 | 全球包邮 |
| 18 | 深夜骑楼 | 包场拍照 | 通宵免费 |
| 19 | 灯笼走廊 | 出片神位 | 怎么拍都对 |
| 20 | 框住好运 | 拍照必中 | 不中退款 |
| 21 | 黄金一条街 | 真金白银 | 按斤卖 |
| 22 | 复古剪发 | 手法超神 | 剪不好不收钱 |
| 23 | 鸭屎香 | 一杯回魂 | 不好喝吞灯箱 |
| 24 | 东海岸一片 | 海景自装 | 晒黑免费 |
| 25 | 骑行天堂 | 海风直吹 | 免费吹到饱 |
| 26 | 跨海大桥 | 人在画中 | 过桥不要钱 |
| 27 | 跨海栈道 | 合影C位 | 海风免费 |
| 28 | 天后同款 | 出入平安 | 接好运 |
| 29 | 避风坞 | 渔获直供 | 现捞现发 |
| 30 | 生晒虾干 | 渔民直晒 | 咸到怀疑人生 |
| 31 | 灯笼预言 | 挂哪哪火 | 转运神器 |
| 32 | 海湾大桥 | 一桥飞架 | 天堑变通途 |
| 33 | 招财狸花 | 扫码撸猫 | 猫毛包邮 |
| 34 | 幸福转圈 | 转一圈脱单 | 脱不了单退款 |
| 35 | 怀旧小卖部 | 啥都有卖 | 赊账免谈 |
| 36 | 镇平路口 | 骑楼老店 | 逛到迷路 |
| 37 | 古玩地摊 | 件件是宝 | 捡漏9块9 |
| 38 | 老城遗址 | 原片直出 | 岁月感拉满 |
| 39 | 绿棚筒子楼 | 晾晒自由 | 烟火日常 |
| 40 | 落日危楼 | 绝版地段 | 采光极好 |
| 41 | 春联长廊 | 福气爆棚 | 一路平安 |
| 42 | 巨轮壁画 | 货通全球 | 9块9出海 |
| 43 | 野生海钓 | 钓位免费 | 钓不到包退 |

## 6. 一键脚本 `comfy_pdd_batch.py`（见附件，全文内嵌 43 条提示词，仅用标准库）

 Manager Jigu 执行步骤：
1. clone 上述 GitHub 仓库（或单张 raw 直链下载），把 `shantou_trip/graded/` 的 43 张 jpg 放入 `D:\pdd_task\images\`（或改脚本里 `IMAGES_DIR`）。
2. 把附件脚本存为 `D:\pdd_task\comfy_pdd_batch.py`。
3. 确认 ComfyUI 在运行，然后：`python D:\pdd_task\comfy_pdd_batch.py`
4. 脚本自动：逐张上传 → 排队（串行）→ 轮询结果 → 下载成品到 `D:\pdd_task\outputs\`，命名 `<原文件名>_PDD.png`。
5. 已存在的成品自动跳过；单张失败自动重试一次。

## 7. 验收标准

- `outputs` 目录里有 **43 个 PNG**（01～43 全覆盖），单文件 > 100KB。
- 抽查任意 3 张：图上出现对应大字文案、背景为浮夸广告风、主体来自参考图。
- 完成后把 `outputs` 打包（zip）通过 Orca 回传给用户，并附一行统计（成功/失败数）。
- 失败的个别图：重跑脚本即可（脚本自动跳过已完成的）。

## 8. 预计资源与时长

- 显存：int8 模型约 12-16GB；生成期间请不要同时跑其他占用显卡的任务。
- 时长：25 步/张，视显卡约 1-3 分钟，43 张总计约 **60-120 分钟**（串行）。
- 期间保持 ComfyUI 运行与网络通畅；任务结束后再按原空闲退出策略处理。

