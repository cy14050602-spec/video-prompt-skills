# video-prompt-skills

四个视频提示词 Skill：把大白话视频想法，编译成工作室级、可直接执行的视频制作提示词。

| Skill | 定位 | 适用场景 | 触发关键词 |
|---|---|---|---|
| [`video-prompt-architect`](./video-prompt-architect/) | 基础底座（Base） | 通用视频制作提示词，未定路线时打底 | 基础视频提示词、通用视频提示词 |
| [`muse-video-prompt`](./muse-video-prompt/) | Muse 2 弹性时长与拼接 | 单镜支持至 30 秒（短镜优先 5–8s / 12–15s / 按需 16–30s）+ 跨段后期拼接 | muse视频提示词、Muse 提示词、Muse 30 秒长镜 |
| [`muse2-realism-video`](./muse2-realism-video/) | 以假乱真手机纪实直拍 | UGC 反应、双人自然对话、原生房间环境音（15s 默认 / 按需 20–30s；根据 [X 原文](https://x.com/billelxyz/status/2134231591895322866) 改编） | 以假乱真、去AI味、写实UGC、随手拍视频 |
| [`standard-video-prompt`](./standard-video-prompt/) | 常规 AI 视频 / 商业片实操 | 常规 AI 视频、商业 TVC 品牌大片、爆款二创 | 常规视频提示词、商业视频提示词、TVC提示词 |

## 四个 Skill 怎么分工

```
video-prompt-architect（基础底座）
├── 通用视频制作提示词架构师
├── 输出：工作室级结构化 XML 提示词（<prompt> 框架）
│   目标 / 角色 / 原则 / 工作流 / 看帧验收 / 失败兜底 / 自治边界
├── 内置 6 条视频工程核心原则
│   看帧验收、规范与资产先行、审美留给人、循环硬止损、清晰自治边界、弹性时长
└── 适合：通用动效、代码视频（Remotion / After Effects / Lottie）、未定路线时打底
        │
        ├─── muse-video-prompt（延伸 1：Muse 2 弹性时长与拼接）
        │    ├── 单镜上限放宽至 30 秒，但默认短镜优先（5–8s / 12–15s / 按需 16–30s）
        │    ├── 单镜 ≥12s 必加 3–6s 时间轴锚点，防后半段发散漂移
        │    ├── 双模式防漂移（motion_first / full_visual）、参考图不重述、首尾帧桥接
        │    └── 单镜直出可用原生声景；多镜拼接默认静音 + FFmpeg 统一重编码拼接
        │
        ├─── muse2-realism-video（延伸 2：以假乱真手机纪实直拍）
        │    ├── 6 条写实铁律：没人演给镜头、具体掌镜失误、磨损细节、活背景、房间原声、角色设定表锁脸
        │    ├── 10 块骨架完整英文 Prompt + 目标语言自然对话
        │    ├── 默认 15s 黄金档，确有多轮对话/反转才按需扩展至 20–30s
        │    └── 含角色设定表 Prompt（关 Prompt Enhancer）、参考图清单、成本与局限性说明
        │
        └─── standard-video-prompt（延伸 3：常规实操）
             ├── 专用于常规 AI 视频、商业 TVC 品牌大片与爆款二创
             ├── 三层分工省分 SOP：拆片 + 4K 静帧锁 70% 质感 + 双轨动态（2–6s 短镜 / 可选 15–30s 真人反应）+ Remotion/FFmpeg 合片
             ├── 角色一致性锁死：标准档三表 4×2 网格 / 轻量档单张 16:9 灰底 4 视角
             ├── 控音咒语白薅原生音效
             └── 三道独立盲审闸门
```

**路由规则**：需求明确落入 Muse 2 弹性时长、以假乱真手机纪实或常规商业片时，优先用对应延伸 Skill；否则用基础版打底，之后再特化。

## 安装

把对应文件夹复制到 Skill 目录即可在支持的 Agent 中激活：

```bash
# Gemini CLI
cp -r video-prompt-architect ~/.gemini/config/skills/
cp -r muse-video-prompt ~/.gemini/config/skills/
cp -r muse2-realism-video ~/.gemini/config/skills/
cp -r standard-video-prompt ~/.gemini/config/skills/

# 或 Claude Code / 通用 Agent Skills 目录
cp -r video-prompt-architect ~/.agents/skills/
cp -r muse-video-prompt ~/.agents/skills/
cp -r muse2-realism-video ~/.agents/skills/
cp -r standard-video-prompt ~/.agents/skills/
```

也可以只装其中一个：基础版单独可用；三个延伸版均包含完整独立提示词模板。

## 激活方式

在支持 Skills 的 Agent 对话里，直接说出对应关键词即可激活：

- 「基础视频提示词」→ `video-prompt-architect`
- 「muse视频提示词」→ `muse-video-prompt`
- 「以假乱真」/「写实UGC」→ `muse2-realism-video`
- 「常规视频提示词」→ `standard-video-prompt`

每个 Skill 会先评估信息完整度：信息够了直接生成完整提示词并标注假设；缺关键决策时最多问 3–4 个简洁问题（均附推荐默认值），也可先给默认草案。

## 目录结构

```
video-prompt-skills/
├── README.md
├── LICENSE
├── NOTICE.md
├── video-prompt-architect/
│   └── SKILL.md
├── muse-video-prompt/
│   └── SKILL.md
├── muse2-realism-video/
│   └── SKILL.md
└── standard-video-prompt/
    └── SKILL.md
```

## 来源与致谢

本仓库不是完全原创：延伸 Skill 是在开源项目及公开方法论基础上改写、延伸而成的。

- `muse-video-prompt`：基于 LuoJiangYong/muse-video-skill（MIT © 2026 Jiang Yong Luo），https://github.com/LuoJiangYong/muse-video-skill
- `muse2-realism-video`：基于 @billelxyz《AI Realism using Muse 2 (FULL GUIDE)》（https://x.com/billelxyz/status/2134231591895322866）与 @gokayfem 纪实方法论整理
- `standard-video-prompt`：参考 zhenbai123/GPT-code-video-skills（MIT），https://github.com/zhenbai123/GPT-code-video-skills；其中反推视频工作流改编自 JuneYaooo/rea-video（Apache-2.0）

完整声明见 `NOTICE.md`。本仓库整体以 MIT 协议发布，见 `LICENSE`。

## 更新日志

### 2026-12-24
- **实测优化 `muse2-realism-video`（9/10 验证）**：补入 4 条“去 AI 味防过头”实测避坑——反刻意瑕疵（别硬写雀斑/红晕）、反微操表情（只写动作与视线）、反播音腔长台词（中文砍到 2–4 字口语碎句，去掉 `intelligible`）、反精装民宿布景（平淡顶灯 + 日常杂物）。
- **新增 `muse2-realism-video`**：根据 [@billelxyz《AI Realism using Muse 2 (FULL GUIDE)》](https://x.com/billelxyz/status/2134231591895322866) 及 `@gokayfem` 纪实方法论改编，沉淀 6 条写实铁律、角色设定表 Prompt（关 Prompt Enhancer）、多参考图清单与 10 块骨架英文视频 Prompt，默认 15s 黄金档、按需扩展至 20–30s，并在 `SKILL.md`、`README.md`、`NOTICE.md` 醒目标注 X 原文出处与 AI 发布提示。
- **升级 `muse-video-prompt`**：单镜上限从 10 秒放宽至 30 秒，但改为弹性时长路由（5–8s 短镜 / 12–15s 黄金档 / 16–30s 按需长镜）；单镜 ≥12s 强制加入 3–6s 时间轴锚点；单镜直出允许 `native` 原生声景，多镜拼接仍默认 `external` 静音出片。
- **升级 `standard-video-prompt`**：第 3 层动态素材改为双轨（产品/快剪继续 2–6s，真人反应/对话可选 Muse 2 15–30s 长镜）；角色锁定新增轻量档（单张 16:9 灰底 4 视角角色表）。
- **升级 `video-prompt-architect`**：更新 3 个延伸 Skill 路由（加入 `muse2-realism-video`），新增第 6 条核心原则「弹性时长与最小有效长度」。

### 2026-12-23
- 添加 MIT `LICENSE`、`NOTICE.md` 上游来源声明与 `README.md` 致谢章节。

### 2026-12-16
- 初始发布 `video-prompt-architect`、`muse-video-prompt`、`standard-video-prompt` 三个 Skill。
