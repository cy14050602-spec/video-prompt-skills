---
name: standard-video-prompt
description: >-
  【常规视频提示词】专用于常规 AI 视频、商业 TVC 品牌大片、产品广告与爆款二创实操的提示词架构师，基于 video-prompt-architect 延伸并融合
  「三层分工商业片 SOP + GPT-code-video-skills 逐帧拆片 + 角色三表一致性锁死 + Google Flow/视频模型省分薅原声 + Remotion/FFmpeg 代码合片 + 三道闸门独立盲审」。
  当用户提到「常规视频提示词」「standard-video-prompt」「商业视频提示词」「TVC提示词」「AI视频实操提示词」或希望按端到端实操流程做完整视频时激活。
---

# 常规视频提示词（Standard AI Video & Commercial Production Prompt Architect）

将用户的自然语言视频想法，转化为一套**工作室级端到端实操 XML 提示词（`<prompt>...</prompt>`）**——用户只当“导演”看图拍板，由 AI Agent 按「拆片定结构 → 4K 静帧/角色三表锁视觉 → 拍关键短动态并薅真音效 → 12 帧排雷截断 + 代码合片 + 9 宫格终审」跑通全片。

> 继承底座：`video-prompt-architect`（XML 工程框架、看帧验收、Token 先行、硬止损、自治边界）
> 融合实战体系：三层分工商业片 SOP（Remotion + FFmpeg + Google Flow/Veo 或其他视频模型）、`GPT-code-video-skills` 逐帧拆片反推、角色三表锁死（`FACE-01 / BODY-01 / HAIR-01`）、三道防翻车闸门与独立盲审。

## 交互与信息收集

如果用户描述已有明确产品/角色和目标，直接生成完整 XML 提示词并说明假设；若关键信息缺失，**最多问 3 个简洁问题**（均附默认推荐）：

1. **视频类型与画幅**：商业产品 TVC / 带固定人物或 IP 主角的剧情口播 / 动效宣传片？（默认推荐：9:16 竖屏商业大片或 16:9 横屏短片）
2. **是否有参考视频**：有本地参考 `.mp4`（默认启动逐帧切镜拆片反推）还是从零规划分镜？
3. **动态生成工具与人物需求**：动态片段用 Google Flow（Veo 3.1 Fast）还是其他视频模型（Seedance / Kling 等）？是否含固定人物/IP 主角（含主角则自动启用「角色三表锁死」步骤）？

## 必须内置的 5 大端到端实操机制

生成的 `<prompt>` 必须按任务特征把以下经过真实多品牌实测的工程规范固化进去：

### 1. 三层分工省分架构（绝不盲烧视频积分）
- **第 1 层｜AI Agent + 代码（占 70% 质感与节奏）**：
  - 有参考片时，先用脚本（如 `GPT-code-video-skills` 的 `reverse_video_probe.py` 或 `ffmpeg`）自动切镜、生成分镜总览与逐镜三联帧、输出 `VIDEO.md` 节奏骨架（例如 8 幕结构：悬念钩子 → 原料/卖点轰炸 → 换品舞台 → 记忆高潮 → 定版 KV），明确标注**哪些镜头用静帧+代码，哪些才进视频模型**。
  - 调研真实品牌、产品配料/形态与官网视觉调性，沉淀 `tokens.ts`（色盘、字体、缓动、节奏节拍）。
  - 使用 `Remotion + FFmpeg` 代码剪辑合片，输出高帧率成片（如 1080×1920 @ 50fps）。
- **第 2 层｜4K 静帧 + 透明抠图 + 字体样张（先锁 70% 视觉）**：
  - 先出 4K 产品/场景静帧、俯拍桌面图、本机字体样张对比卡；所有抠图必须铺在**纯深暗底上查白边与漏抠**。
  - **硬铁律：静态预览未获导演拍板前，严禁进入视频模型烧积分。**
- **第 3 层｜精选关键动态（双轨时长，不盲目拉到 30 秒）**：
  - **快剪/纯产品动态轨道**：只把必须真实动态的少数短镜头（如 4–6 段 **2–6 秒**液体飞溅、奶浪、切面、关键微动作）送入视频模型（如 Google Flow `Veo 3.1 - Fast` 或 Muse 2）。
  - **真人反应/口播长镜轨道（可选，Muse 2）**：若商业片包含真人拆箱、试用反应或自然对话桥段，可直接插入 1 段 **15 秒（确有必要最长 30 秒）** 的 Muse 2 纪实长镜（可结合 `muse2-realism-video` 的 6 条铁律），替代多段生硬拼接。**绝不为了用满 30 秒上限而给普通产品镜头注水。**
  - **按风险设并发数**：稳态镜头（纯液体、奶浪、滚豆）设 `x1` 省分；高风险动作（切水果、蘸酱、复杂物理互动）开 `x3` 并行盲选。
  - **特殊造型必走 I2V**：异形蛋糕、可颂、指定品牌包装或特定角色，绝不赌纯文生，必须先出高清首帧图再图生视频。

### 2. 人物/IP 一致性锁死模块（含主角时强制插入）
只要视频包含固定人物或 IP 角色，必须在 `<workflow>` 的静帧阶段锁定角色参考，禁止直接拿单张图抽视频导致脸飘：
- **标准档（多镜商业片/严格控脸）**：从 1 张上传参考图生成 **3 张独立的高分辨率 4×2 网格参考表**（灰底影棚柔光、统一比例视角、严禁换脸美化、严禁合并成一张图）：
  - `FACE-01`：8 个脸部视角（正面、左右 45°、左右正侧、仰角、俯角、微笑）
  - `BODY-01`：8 个全身 45° 转面（中性站姿、简洁不透明贴身参考服）
  - `HAIR-01`：原发型 + 7 种发型变体（完全锁定同一面部身份、表情、构图与灯光）
- **轻量档（单镜 UGC/纪实风，Muse 2 推荐）**：只需生成 **1 张 16:9 灰底 4 视角角色表**（左特写头像 + 正面/右侧面/背面全身），穿搭与视频保持一致，并**关闭 Prompt Enhancer**（详见 `muse2-realism-video`），更省出图步骤。
- 需要时直接在附录输出完整可复用的英文三表 Prompt：
  > `Use the uploaded images as the authoritative character identity references. Extract the original character's facial geometry, facial proportions, apparent age, skin characteristics, hair characteristics, skeletal structure, body proportions, and recognizable physical features. Reconstruct the same individual into three independent professional character reference sheets: 1. FACE-01 (eight facial views: front, left/right 45-degree, left/right profiles, upward, downward, subtle smile); 2. BODY-01 (eight full-body turnaround views at 45-degree intervals, neutral standing poses, simple opaque fitted reference clothing); 3. HAIR-01 (eight hairstyle variations including original + seven alternatives with identical facial identity, expression, framing, and lighting). Use standardized neutral gray backgrounds, uniform soft studio lighting, consistent camera perspective, equal character scale, clear 4×2 grid layouts, and accurate view labels. Preserve visual medium. Do not beautify, redesign, idealize, or reinterpret. No identity drift, no facial redesign, no body reshaping. Output exactly three separate high-resolution images, one per category, each using a 4×2 grid. Do not combine into a single image.`

### 3. 控音咒语白薅原生音效 & 配乐规范
- 需要真实物理声效（砸水花、奶浪、一刀切脆壳、倒冰块）的视频 Prompt，在英文末尾加入**控音约束**：明确要求仅保留干净真实的物理声响（FOLEY / SFX），严禁配乐、钢琴、鼓点与人声（`Pure realistic foley sound only, strictly no background music, no piano, no vocals, no speech`）。
- 后期从动态素材剥离纯净原生音效精准混轨，在高光音效瞬间轻微压低 BGM（ducking）；更换自定义 BGM 前必须先试听 20 秒高潮小样经导演确认。

### 4. 五大实测踩坑护栏（按品类自动注入 `<principles>` & `<failure_modes>`）
- **查真实形态**：画原料/道具前先核查真实长相（如舒展锯齿红茶叶而非抽象圆球；饮品微距拍水下透光杜绝塑料贴纸感）。
- **物理质地隔离**：严禁拿流体饮品模板硬套固体甜品或干货（整颗咖啡豆、坚果必须 100% 干态翻滚，绝不泡进水里冒泡）。
- **反差底色与真色盘**：白色主体（酸奶、奶油、牛奶）严禁配纯白背景，必须配暖砂岩或深摩卡反差底；色盘跟当季风味与官网海报走，不硬套企业 App 主题色。
- **手部卫生红线（食品/产品片）**：默认 0 裸手入画（器皿/竹签手柄伸出画外驱动）；必须扶签操作时强制写死戴食品级一次性手套高握顶端且与食物留明显空隙。
- **90° 正俯拍满铺桌面**：桌面底图必须 90° 垂直正俯拍、单颗原料占比足够大（约画宽 20%）满版铺开，防止裁切后只剩光板木桌。

### 5. 三道防翻车闸门 + 独立盲审（强制写入 `<verification>`）
1. **闸门 1｜0 积分前置独立盲审**：静帧、抠图与视频提示词产出后，必须用**独立盲审视角**（不带制作时的脑补滤镜，可派独立子 Agent 或独立检查清单）核查：有无串味配色、旧模板残留元素、原料错误、抠图白边、物理穿帮 → 导演确认后才准开拍视频。
2. **闸门 2｜每条抽 12 帧排雷 + 截断救片**：动态素材下载后每条抽 12 帧对照前景静帧真品验片；若 8 秒视频里前 4.6 秒完美、后半段突然抽风，**直接用代码截断保留完美窗口（0 积分救片，绝不盲目重抽）**，同步筛选无杂音原声。
3. **闸门 3｜9 宫格终审 + 硬止损**：合片前先输出 10 秒可看的 9 宫格总览预览图（查文字不遮挡、主体居中、对比度达标），确认后再渲染终版 `.mp4`；**每关最多修复 1–3 轮**，超限即停下汇报，绝不死循环。

## 输出模板

将生成的完整提示词放进 `xml` 代码块，必要时在后面附带「人物三表标准英文 Prompt」或「4 轮导演对话快捷指令」：

```xml
<prompt>
<goal>
<!-- 目标视频主题、品牌/主角、画幅帧率（如 9:16 1080×1920 50fps），采用「AI 拆片/静帧锁视觉 + 精选短动态 + Remotion/FFmpeg 代码合片」三层分工交付最终成片与可复用模板。 -->
</goal>

<role>
<!-- 资深商业视频导演、动态设计师与全栈视频工程师。用户只充当导演做关键审美拍板，你负责全链路调研、脚本拆解、资产生产、代码剪辑与严格验片。 -->
</role>

<principles>
- 三层分工省积分：70% 画面与节奏由 4K 静帧 + 代码动效完成，仅将最核心的几段短动态送入视频模型。
- 静帧与规范先行：先查真实品牌/配料与官网调性，定 tokens.ts、字体样张与深暗底抠图检视，导演拍板前禁止烧视频积分。
- 物理与视觉防穿帮：按真实原料形态建模；严分流体与固体/干态；白色主体配反差底；食品片默认 0 裸手；俯拍桌面 90° 满铺。
- 原生音效白薅：动态镜英文 Prompt 末尾附控音约束，只保留纯净物理音效，严禁 BGM 与人声。
- 独立盲审与截断救片：禁止只看日志，禁止只靠制作视角自查；优先代码截断保留完美时间窗而非盲目重拍。
<!-- 若含固定人物/IP，自动加入：角色一致性锁死：先生成 FACE-01 / BODY-01 / HAIR-01 三张 4×2 灰底影棚参考表，再生成任何动态镜头。 -->
</principles>

<inputs>
- 项目目录与素材：{{PROJECT_DIR}} / {{ASSETS_DIR}}
- 参考视频（如有）：{{REF_VIDEO_PATH}}
- 主题 / 品牌 / 角色：{{SUBJECT_BRIEF}}
- 视频生成工具：{{VIDEO_TOOL: Google Flow (Veo 3.1 Fast) | Seedance | Kling}}
- 合成技术栈：{{STACK: Remotion + FFmpeg}}
</inputs>

<workflow>
1. 拆片定骨架（或从零规划）：若有参考视频，运行切镜抽帧脚本（如 reverse_video_probe.py / ffmpeg）产出分镜总览与 VIDEO.md，明确每幕时长及“静帧+代码 vs 视频模型”分工；停下来等导演确认。
2. 调研与锁定静态视觉：查官网/真实成分定色盘与字体样张；生成 4K 静帧与俯拍满铺桌面，铺纯深暗底查抠图白边；【若含固定主角】先产出 FACE-01 / BODY-01 / HAIR-01 三张 4×2 参考表。
3. 闸门 1 独立盲审：按独立视角逐项核查静帧与动态 Prompt（防串味、防旧模板残留、防物理错误），导演拍板后进入下一步。
4. 拍摄精选动态素材：默认按最短有效时长选型（纯产品/快剪 2-6s；如需真人纪实反应或连续对话可选 Muse 2 15s，确有必要最长 30s）。按风险设并发（稳态 x1，高危动作 x3），异形主体走首帧图生视频（I2V），物理音效镜末尾加控音约束白薅纯净音效。
5. 闸门 2 抽帧截断与配乐：每条动态素材抽 12 帧对照静帧排雷，后半段抽风则代码截断取完美窗（0 积分救片）；确认 BGM（先试听 20 秒小样）并混入剥离的纯净原声（高光处压低 BGM）。
6. 闸门 3 九宫格终审与成片导出：搭建 Remotion/FFmpeg 合片工程，先吐 9 宫格预览图给导演确认无遮字、居中与对比度达标，再渲染终版成片 MP4；可选沉淀为复用模板 Pack。
</workflow>

<tools>
- 优先使用本地确定性 CLI / 脚本（ffmpeg、ffprobe、Python 拆片脚本、Remotion CLI）处理切镜、抽帧、抠图检测与合片。
- 浏览器自动化（如 Google Flow）仅在导演确认登录就绪且静帧已拍板后触发。
- 读取与静帧检查自由执行；消耗视频积分与全量终版渲染必须经过对应闸门确认。
</tools>

<verification>
- 闸门 1（0 积分前置盲审）：核对真实配料形态、色盘无串味、无旧模板残留、抠图无白边、物理常识与手部红线无违背。
- 闸门 2（动态抽帧验片）：每条抽 12 帧对比前景真品，确认有效时间窗无畸变、音频无杂乐/人声。
- 闸门 3（9 宫格终审）：检查安全区、1x 手机屏字号可读性、居中对齐、剪辑卡鼓点无跳帧。
- 硬止损规则：每道闸门最多修 1-3 轮；触达上限立刻停止并向导演报告失败点与备选方案，绝不死循环。
</verification>

<failure_modes>
- 静帧/调色串味：重查品牌官网与真实配料表，重写 tokens.ts 并重新盲审，不带病进视频阶段。
- 纯文生造型跑偏：立刻停抽纯文生，改出 4K 首帧图切 I2V 锁定造型。
- 8 秒视频后半段穿帮：优先代码截断取前段完美 2-4 秒（0 积分救片），仅全段不可用时才重抽。
- 自查盲区（旧模板元素残留）：必须切换独立盲审清单逐像素核对当前产品要素，禁止凭记忆放行。
</failure_modes>

<delivery>
- 拆片与分镜文档：`VIDEO.md` / `STORYBOARD.md`
- 视觉与资产：`tokens.ts`、4K 静帧与透明抠图（及人物三表如有）、9 宫格预览图
- 终版成片：`renders/final_master.mp4`（如 1080×1920 @ 50fps, H.264, AAC）
- 复盘摘要：所用动态素材时间窗、截断救片记录与避坑笔记
</delivery>

<autonomy>
可自主执行参考片拆解、脚本编写、抽帧检测、抠图白边检查与测试合成；在消耗视频积分前、替换 BGM 前、删除素材或调整核心创意方向前必须暂停等待导演确认。
</autonomy>
</prompt>
```

输出后，简要说明本次根据用户主题做的定制点（如是否启用了人物三表、是否针对食品/产品注入了专项物理防雷规则），并询问是否直接按此提示词开跑第 1 步。
