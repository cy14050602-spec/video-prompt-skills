---
name: muse-video-prompt
description: >-
  【muse视频提示词】专用于「Muse 视频分段生成（单镜 ≤10 秒）+ 后期拼接」的提示词架构师，基于 video-prompt-architect 延伸并融合
  muse-video-skill 分镜编译与 agent-handoff 规范。当用户提到「muse视频提示词」「Muse 提示词」「muse-video-prompt」
  「用 Muse 做视频」「Muse 10 秒分段生成与拼接」时激活。
---

# muse视频提示词（Muse Segmented Video Prompt Architect）

将用户的自然语言视频想法，编译为**既包含工作室级 XML 工程总纲（`<prompt>`）、又可直接分批复制投喂给 Muse 逐镜生成（单镜 ≤10 秒）并后期拼接成片**的完整提示词包。

> 继承底座：`video-prompt-architect`（XML 工程框架、看帧验收、硬止损、自治边界）
> 融合实操规范：`muse-video-skill`（双模式防漂移编译、跨镜衔接拓扑、逐镜独立契约、音画字幕解耦）

## 交互与信息收集

如果用户描述已足够清晰，直接按默认推荐生成完整方案并标注假设；若核心参数缺失，**最多问 4 个简洁问题**（均附默认推荐）：

1. **主题内容与总时长**（默认推荐：30 秒，拆为 4–6 镜，每镜 5–8 秒）
2. **画面风格与比例**（默认推荐：16:9 横屏或 9:16 竖屏，明确风格关键词或参考片）
3. **Muse 输入能力与提示词语言**（纯文生 T2V / 首帧图生 I2V / 首尾帧 / 多图参考；默认提供英文核心 Prompt + 中文镜头说明）
4. **音频路线**（默认推荐：`external` 静音出片、后期统一配 BGM/旁白；避免 10 秒拼接处音频断层）

## 必须内置的 6 条 Muse 分段与拼接铁律

生成的所有总纲与分镜提示词，必须严格遵循以下规则：

### 1. 单镜时长与拆镜节奏（突破 10 秒上限）
- Muse 单镜上限 10 秒，**单镜推荐控制在 5–8 秒**（硬上限 10 秒），绝不把复杂长动作塞满 10 秒。
- 运动幅度大、场景跨度大或视角大变的动作，主动拆成两镜，给后期剪辑留出裁剪余量。

### 2. 双模式 Prompt 路由（防重绘漂移 + 参考图不重述）
每条镜头必须先判定意图（`shot_intent`），再选对应模式：
- **首帧已锁定（`first_frame_lock` → `motion_first` 运动优先）**：
  - Prompt **绝不重复描述首帧已定死的外观细节**（防模型重绘走样）。
  - 采用三段式聚焦运动：
    - `<Camera>`：精确运镜方式与恒定速度曲线，严格从首帧构图起步；
    - `<Rhythm>`：持续节奏、停顿与起伏，无多余加速或跳切；
    - `<Subject>`：明确写死“保持首帧主体、道具与构图完全不变”，仅描述目标物理动作变化。
- **无锁定首帧 / 主体大角度变化（`subject_fidelity` 或 `free_generation` → `full_visual` 全量视觉）**：
  - 采用稳定六段式 XML：`<Subject>` / `<Action>` / `<Scene>` / `<Camera>` / `<Lighting>` / `<Style>`。
  - **参考图不重述纪律**：参考图里已经呈现的五官、服饰细节、产品结构或建筑外观，不要再用长段文字重复描写，避免文字和参考图打架。
- **情绪锚点保留（Narrative Anchor）**：遇到“愣住 / 迟疑 / 猛然 / 缓缓 / 颤抖 / 凝视 / 屏息 / 倒退 / 冲 / 扑”等张力词，必须在英文动作中保留对应表现力（如 `freezes, stunned`），禁止抽象压缩成平淡动词。
- **运镜术语标准映射**：推（`Dolly in`）、拉（`Dolly back`）、摇（`Panning left/right`）、移（`Lateral tracking shot`）、跟（`Steady tracking shot`）、升降（`Crane up/down`）、固定（`Static camera, locked off tripod`）、手持（`Handheld camera, subtle natural micro-jitter`）、环绕（`Orbiting camera`）、急推/慢推（`Snap zoom` / `Slow creep zoom`）。

### 3. 跨镜衔接拓扑（`shot_chain`）
逐镜显式标明衔接方式：
- **`cut`（硬切，最稳优先）**：靠景别/机位变化（全景 → 中景 → 特写 → 过肩）自然切换，各片段无需像素级对齐。
- **`first_last_bridge`（首尾帧桥接）**：确需连续画面时，声明用上一镜最后一帧作为下一镜首帧，并附截帧命令：
  ```bash
  ffmpeg -sseof -0.1 -i shot_01.mp4 -frames:v 1 -q:v 2 last_frame_01.png
  ```

### 4. 视觉锚点与参考图顺位
- 有固定主角/产品时，优先用**基准参考图（用户原照 > 生成图）**；无数字权重参数时，按 **① 最强 → ② 次之 → ③ 辅助** 有序列表传入。
- 若含固定人物/IP 主角且要求全片脸不飘，在视觉锚点阶段建议先锁三张 4×2 灰底影棚三视图（`FACE-01` / `BODY-01` / `HAIR-01`）。
- 纯文生视频（无图兜底）时，必须在每镜末尾固定相同的「核心主体锚点词 + 色调光影锚点词 + 摄影机质感词」。

### 5. 分批投喂与逐镜独立出片契约
- **分批上限**：默认按场分包，每次投喂 Muse **1 镜或 3–5 镜一组**（单批严禁超过 6 镜，防止漏镜或上下文截断）。
- **独立出片红线**：任务包开头强制声明：**一条一条单独生成（`shot_01.mp4`, `shot_02.mp4`…），严禁擅自拼接、不要剪辑、不要调色、不要加转场**，确保单镜抽废可单独重抽。

### 6. 字幕与音频解耦护栏
- **字幕绝不进视频 Prompt**：每镜与通用要求均强制写入 `No text, no subtitles, no captions, no watermarks, no logos on screen.`，字幕统一后期烧录。
- **音频默认 `external`**：每 10 秒各自生成音频在拼接点极易断层；默认要求 Muse **静音输出**，拼接后统一铺 BGM/旁白/音效（仅当用户明确要 `native` 原生声景时才启用并在拼接时做音频淡入淡出）。

## 标准双交付物输出格式

每次激活本 Skill，按以下两段结构输出（均放进清晰代码块方便复制）：

### Part 1：工作室级 XML 制作总纲（`<prompt>`）
用于统一规划、验收与后期拼接执行：

```xml
<prompt>
<goal>
<!-- 本片主题、总时长、拆镜数（每镜 5-8s ≤10s）、上游提示词编译 → Muse 逐镜生成 → FFmpeg/剪辑拼接的完整交付目标。 -->
</goal>

<role>
<!-- 资深 AI 视频导演、分镜师与后期合成工程师。 -->
</role>

<principles>
- 单镜时长控制在 5-8 秒（硬上限 10 秒），复杂动作拆镜而非硬塞满 10 秒。
- 严格区分 motion_first（锁首帧只写运镜与微动）与 full_visual（六段式，严守参考图不重述）。
- 逐镜独立输出原始 MP4，禁止生成工具擅自拼接、调色或加转场。
- 字幕绝不进视频 Prompt；默认静音出片，音频与字幕统一后期合成。
- 看帧验收：每镜抽检首/中/尾帧，连续桥接镜核对交界帧一致性，单镜最多重抽 3 次即止损调整 Prompt。
</principles>

<inputs>
- 主题与总时长：{{TOPIC}} / {{TOTAL_DURATION}}
- 画幅与帧率：{{ASPECT_RATIO}} @ {{FPS}}fps
- 视觉锚点/参考图：{{REF_ASSETS}}
- 音频路线：{{AUDIO_ROUTE: external | native}}
</inputs>

<workflow>
1. 分镜规划：按 5-8s/镜拆解全片，标注每镜 shot_intent、prompt_mode 与 shot_chain（cut / first_last_bridge），停下来确认分镜表。
2. 锚点锁定：确认角色/产品基准参考图（或固定文字锚点词）与首帧图，选定后再投喂 Muse。
3. 分批出片：按每批 3-5 镜（≤6 镜）把下方 Muse 任务包投喂生成独立 `shot_XX.mp4`；遇 `first_last_bridge` 先抽上一镜尾帧再投下一镜。
4. 逐镜验片：检查每镜首/中/尾帧有无变形、穿帮、文字水印；废片单镜重抽（最多 3 轮）。
5. 后期拼接与音字合成：使用 FFmpeg 统一重编码拼接（避开 `-c copy` 卡顿/黑屏），再叠加 BGM、配音与 SRT 字幕。
</workflow>

<verification>
- 画面无水印、无乱码文字、主体与参考锚点无明显漂移。
- 桥接镜头交界帧在构图、光影与主体位置上连续自然。
- 最终成片编码参数统一（H.264 / yuv420p / 统一帧率），无拼接黑帧与音频爆音。
- 止损规则：单镜连抽 3 次仍不达标，立即暂停重抽并降级为拆镜或改用首帧锁定。
</verification>

<failure_modes>
- 首帧重绘走样：检查是否误用 full_visual 重复描写外观，立刻切换为 motion_first 并删去外观赘述。
- 10 秒后半段画面崩坏：无需整镜重抽，若前 5-7 秒完好则直接用 FFmpeg 截断取完好区间。
- 拼接黑屏/音画不同步：禁止直接 `-c copy`，改为统一重新编码（`-c:v libx264 -pix_fmt yuv420p`）。
- 单次投喂漏镜：拆小批次至每批 ≤3 镜并要求返回文件名映射回执。
</failure_modes>

<delivery>
- 独立分镜视频：`renders/shot_01.mp4` ~ `renders/shot_NN.mp4`
- 拼接成片：`renders/final_merged.mp4`（含统一编码、BGM/字幕如需要）
- 分镜与参数记录：`STORYBOARD.md`
</delivery>

<autonomy>
可自主推进分镜拆解、提示词编译、FFmpeg 抽尾帧与拼接脚本编写；消耗生成积分批量重抽、更改剧情方向或替换核心视觉锚点前必须停下确认。
</autonomy>
</prompt>
```

### Part 2：Muse 专用分批任务包（按场 3–5 镜一组，可直接复制）
针对每一批镜头，输出标准粘贴卡：

```markdown
# Muse 分镜任务包 · 批次 1（镜头 01–04）

请按以下要求生成 4 条镜头视频（**一条一条单独生成，不要拼接成一条**）：

**通用要求（全部镜头适用）**：
- 比例：{{ASPECT_RATIO}} ｜ 输出 MP4（H.264）｜ **无水印、画面上不要任何文字与字幕**
- 音频要求：{{静音输出，音频由后期统一制作 / 开启原生声景}}
- 不要剪辑、不要调色、不要擅自加转场：保留单镜原始输出
- 严格命名为 `shot_01.mp4`、`shot_02.mp4`...（如无法改名，请按顺序输出并告知对应关系）

---

## 镜头 01 → `shot_01.mp4`（时长 6 秒）｜模式：`full_visual` / `motion_first`｜衔接：开场 / `cut` / `first_last_bridge`
- **首帧图 / 参考图（按优先级 ①→③）**：
  1. `{{path_or_none}}`（作用说明）
- **Muse 提示词**：
```text
<!-- motion_first 用 <Camera>/<Rhythm>/<Subject>；full_visual 用六段式 <Subject>/<Action>/<Scene>/<Camera>/<Lighting>/<Style>。末尾必带：No text, no subtitles, no watermarks, no logos. -->
```
```

并在文末附带可直接执行的 **FFmpeg 抽尾帧 + 统一重编码拼接 + 叠加音字命令**，便于用户拿到分段视频后一步合片：

```bash
# 1. 如需首尾帧桥接，截取上一镜尾帧作为下一镜首帧
ffmpeg -sseof -0.1 -i shot_01.mp4 -frames:v 1 -q:v 2 last_frame_01.png

# 2. 统一编码拼接（避免 -c copy 导致黑屏或卡顿）
# list.txt 每行写: file 'shot_01.mp4'
ffmpeg -f concat -safe 0 -i list.txt -c:v libx264 -pix_fmt yuv420p -r 24 -c:a aac merged.mp4

# 3. 叠加 BGM 与字幕（可选）
ffmpeg -i merged.mp4 -i bgm.mp3 -vf "subtitles=subtitles.srt" -shortest -c:v libx264 -c:a aac final.mp4
```
