# video-prompt-skills

三个视频提示词 Skill：把大白话视频想法，编译成工作室级、可直接执行的视频制作提示词。

| Skill | 定位 | 适用场景 | 触发关键词 |
|---|---|---|---|
| [`video-prompt-architect`](./video-prompt-architect/) | 基础底座（Base） | 通用视频制作提示词，未定路线时打底 | 基础视频提示词、通用视频提示词 |
| [`muse-video-prompt`](./muse-video-prompt/) | Muse 分段生成专用 | Muse 视频单镜 ≤10 秒分段生成 + 后期拼接 | muse视频提示词、Muse 提示词 |
| [`standard-video-prompt`](./standard-video-prompt/) | 常规 AI 视频 / 商业片实操 | 常规 AI 视频、商业 TVC 品牌大片、爆款二创 | 常规视频提示词、商业视频提示词、TVC提示词 |

## 三个 Skill 怎么分工

```
video-prompt-architect（基础底座）
├── 通用视频制作提示词架构师
├── 输出：工作室级结构化 XML 提示词（<prompt> 框架）
│   目标 / 角色 / 原则 / 工作流 / 看帧验收 / 失败兜底 / 自治边界
├── 内置 5 条视频工程核心原则
│   看帧验收、规范与资产先行、审美留给人、循环硬止损、清晰自治边界
└── 适合：通用动效、代码视频（Remotion / After Effects / Lottie）、未定路线时打底
        │
        ├─── muse-video-prompt（延伸 1：Muse 分段）
        │    ├── 专用于 Muse 视频分段生成（单镜 ≤10 秒）+ 后期拼接
        │    ├── 5–8 秒拆镜、双模式防漂移（motion_first / full_visual）
        │    ├── 参考图不重述、首尾帧桥接抽帧、分批独立出片契约
        │    └── FFmpeg 统一重编码拼接命令
        │
        └─── standard-video-prompt（延伸 2：常规实操）
             ├── 专用于常规 AI 视频、商业 TVC 品牌大片与爆款二创
             ├── 三层分工省分 SOP：拆片 + 4K 静帧锁 70% 质感 + 精选短动态 + Remotion/FFmpeg 合片
             ├── 角色三表一致性锁死（FACE-01 / BODY-01 / HAIR-01）
             ├── 控音咒语白薅原生音效
             └── 三道独立盲审闸门
```

**路由规则**：需求明确落入 Muse 分段或常规商业片时，优先用对应延伸 Skill；否则用基础版打底，之后再特化。

## 安装

把对应文件夹复制到 Skill 目录即可在支持的 Agent 中激活：

```bash
# Gemini CLI
cp -r video-prompt-architect ~/.gemini/config/skills/
cp -r muse-video-prompt ~/.gemini/config/skills/
cp -r standard-video-prompt ~/.gemini/config/skills/

# 或 Claude Code / 通用 Agent Skills 目录
cp -r video-prompt-architect ~/.agents/skills/
cp -r muse-video-prompt ~/.agents/skills/
cp -r standard-video-prompt ~/.agents/skills/
```

也可以只装其中一个：基础版单独可用；两个延伸版基于基础版的 XML 工程框架，单独使用时仍包含完整提示词模板。

## 激活方式

在支持 Skills 的 Agent 对话里，直接说出对应关键词即可激活：

- 「基础视频提示词」→ `video-prompt-architect`
- 「muse视频提示词」→ `muse-video-prompt`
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
└── standard-video-prompt/
    └── SKILL.md
```

## 来源与致谢

本仓库不是完全原创：两个延伸 Skill 是在开源项目基础上改写、延伸而成的。

- `muse-video-prompt`：基于 LuoJiangYong/muse-video-skill（MIT © 2026 Jiang Yong Luo），https://github.com/LuoJiangYong/muse-video-skill
- `standard-video-prompt`：参考 zhenbai123/GPT-code-video-skills（MIT），https://github.com/zhenbai123/GPT-code-video-skills；其中反推视频工作流改编自 JuneYaooo/rea-video（Apache-2.0）

完整声明见 `NOTICE.md`。本仓库整体以 MIT 协议发布，见 `LICENSE`。
