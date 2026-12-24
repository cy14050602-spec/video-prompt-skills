---
name: muse2-realism-video
description: >-
  【以假乱真视频提示词 / Muse 2 纪实写实风】基于 @billelxyz《AI Realism using Muse 2 (FULL GUIDE)》与 @gokayfem 纪实方法论构建。
  专用于生成像真人手机随手拍、难以分辨 AI 的 UGC/生活纪实/带货反应视频（原生环境音 + 双人自然对话 + 默认 15 秒 / 按需扩展至 20–30 秒连拍 + 多参考图锁人与锁物）。
  当用户提到「以假乱真」「去AI味」「写实UGC」「随手拍视频」「Muse 2 写实」「muse2-realism-video」「纪实反应视频」或输入想法想生成逼真真人感 AI 视频时激活。
---

# 以假乱真视频提示词（Muse 2 AI Realism Video Skill）

把用户的产品、角色或生活场景想法，转化为一套可直接复制投喂的 **Muse Video 2 纪实写实视频生成包**——包含：
1. **Step 1 角色设定表 Prompt**（锁脸、锁穿搭、锁“普通人瑕疵”）
2. **Step 2 产品/参考图准备清单**（防小物件走样、防灰底串入）
3. **Step 3 10 块骨架完整英文视频 Prompt**（原汁原味保留摄影机缺陷词与环境音句式，对白使用目标受众语言）
4. **Step 4 生成参数、参考图标签替换提醒与诚实局限性提示**

> **出处与改编说明**：本 Skill 根据 `@billelxyz` 在 X 发布的文章《AI Realism using Muse 2 (FULL GUIDE)》（https://x.com/billelxyz/status/2134231591895322866 ）及 `@gokayfem` 的纪实采访提示词方法论整理改编而成。发布或转载使用本 Skill 产出的提示词/成片时，建议注明来源与 AI 生成标识。
>
> **核心心法（一句话）**：不要让模型生成“好看的画面”，要让它生成**“由当时在场的人随手拍下来的一段真实生活瞬间”**。
>
> **与兄弟 Skill 的边界**：
> - `muse-video-prompt`：用于 Muse 2 弹性时长生成（单镜支持至 30s，短镜优先）+ 超长多镜拼接。
> - `standard-video-prompt`：用于精致商业 TVC 大片（静帧 + 代码合片 + Remotion）。
> - **`muse2-realism-video`（本 Skill）**：用于**单条 15 秒（默认黄金档，按需可扩展至 20–30 秒）“反精致”纪实手机直拍 + 原生房间环境音与自然对话**，目标是让人第一眼以为是真实手机录像。

---

## 交互与信息收集

如果用户已给出明确的产品/场景/人物/语言，**直接输出完整 4 步方案并标注合理假设**。若关键信息缺失，**最多问 3 个简洁问题**（均附默认推荐）：

1. **主角与拍摄者关系**：谁在画面里、谁在画外拿手机拍？（默认推荐：普通年轻人 + 伴侣/朋友在画外手持拍摄）
2. **核心产品或事件钩子**：要拍什么产品/惊喜瞬间？（默认推荐：拆礼物/第一次试用/生活小误会等自然反应场景，而非对镜头卖货）
3. **画幅、时长与目标语言**：（默认推荐：9:16 竖屏、720p、**15 秒黄金档**、开启原生音频；仅当有多轮对话或连续反转需要更长呼吸感时才扩展至 **20–30 秒**，绝不强行凑满 30 秒；对白用中文或用户指定语言）

---

## 必须遵守的 6 条写实铁律（The 6 Rules of Realism）

生成任何 Prompt（或改写用户已有的 AI 感 Prompt）时，逐条强制落地：

1. **Rule 1：没人对着镜头表演（Nobody performs for the camera）**
   - 严禁让角色“对镜头介绍卖点 / 念脚本 / 摆拍展示”。一旦开始推销，大脑 1 秒识破是 AI 广告。
   - 改成**反应镜头（reaction）而非演示镜头（demo）**：让画外的熟人（伴侣、朋友、家人）拿着手机记录 TA 的真实反应。
2. **Rule 2：摄影机背后必须有“操作者”（The camera has an operator）**
   - 禁止空泛词 `"slightly shaky camera"`（对模型几乎无效）。
   - 必须写进真实人类掌镜的具体失误：
     - 构图反应慢半拍（`Framing responds to her/him a fraction late`）
     - 一次略显生硬/误判的变焦推近（`one slightly misjudged zoom in`）
     - 当物体靠近镜头时，自动对焦拉风箱找焦一次（`Autofocus hunts once when ... pushes the ... towards the lens`）
3. **Rule 3：细节必须具体且有磨损感（Details are specific and worn）**
   - 禁止 AI 味空词：`"cozy room"`、`"realistic skin"`、`"beautiful"`、`"model"`。
   - 改成可感知的“旧与糙”：起球的毛衣（`wool with pilling`）、斑驳掉漆的指甲油（`chipped nail polish`）、从抓夹滑出的碎发（`flyaways and loose strands`）、昨天微晕的睫毛膏（`yesterday's slightly smudged mascara`）、鼻翼微红（`faint redness around the nose`）。
4. **Rule 4：背景是活的（The background is alive）**
   - 使用普通顶灯/家用光源，堆入生活杂物（撕破的包装纸、两个马克杯、窗下暖气片、角落闪烁的小彩灯等）。
   - **必带原话锚点**：`Leave the background alive.`
5. **Rule 5：声音是房间本身的声音（The sound is the room's sound）**
   - 严禁 BGM、旁白、干净广告配音（`no soundtrack or narration`）。
   - 列出 **3–4 个具体房间环境音**（如纸张在膝下沙沙响、暖气片嘀嗒声、隔墙邻居闷闷的电视声、盒子搭扣轻响）。
   - 双人自然声线差异：拿手机拍的人声音更近更响（`his/her voice closer and louder because he/she is holding the phone`）。
   - 保留犹豫、呼吸声，让一句接话落在笑声尾巴上（`Keep the hesitation and breaths. Let one reply start on the tail of a laugh.`）。
6. **Rule 6：用角色设定表锁死普通人脸（Character locked with a sheet）**
   - 纯文字描述人物会导致模型自动生成“过于精致的网红平均脸”。
   - 必须先生成一张 16:9 灰底 4 视角角色设定表：
     - 穿搭必须与视频里**完全一致**（模型会一并继承脸和衣服）。
     - 描写普通人特征（痣、略不对称的眉毛、鼻头微红、具体鼻型/下颌线），**绝不写 beautiful/model**。
     - **务必关闭 Prompt Enhancer（提示词增强）**，否则工具会自动“美化”掉瑕疵。
     - 建议一次生成 2 张，挑选年龄感最真实的一张。

---

## 标准输出模板（每次激活按此结构交付）

### Step 1：角色设定表 Prompt（Soul 2.0 / 写实生图模型）

提醒用户：**关闭 Prompt Enhancer**，16:9，一次生 2 张选年龄感最像真实目标年龄的图。

提供完整英文 Prompt（按用户人物动态替换 `THE PERSON` 段，保留摄影参数与防塑料感约束）：

```text
Character reference sheet: one photograph on a seamless mid-grey studio backdrop, 16:9. Four views of the same [age/gender/background] side by side. LEFT: a head-and-shoulders close-up portrait, facing the camera. Then three full-length views at the same scale, their whole body from hair to feet in frame: facing the camera, in right profile, and from the back. Arms relaxed at their sides, standing straight, a soft neutral expression.

THE [MAN/WOMAN/PERSON]: [ordinary age, nationality, ordinary build, normal natural skin tone with NO added/exaggerated freckles, NO heavy blush, no airbrushing, eye color, natural eyebrows, specific nose/jaw/lip shape]. [Natural hair with slight flyaways / loose strands]. [EXACT outfit to appear in the video, including worn texture like bobbles/creases/faded denim/thick socks]. [Optional subtle real-life details only when natural for the character]. No heavy makeup / no retouching.

> **实测防翻车**：不要强行写“满脸雀斑/刻意泛红”（尤其是儿童或东亚角色），生图与视频模型会过度执行成假贴图；干净但未磨皮的 `normal natural skin tone, not airbrushed` 反而更真。

PHOTOGRAPHY: shot on a medium-format camera, 85 mm at f/5.6 for the portrait, 50 mm at f/8 for the full-length views; soft, even light from a large softbox, a soft natural shadow under their feet. Real skin: visible pores, fine facial hair, small marks, natural redness; never airbrushed, never waxy, never plastic. Fabric with real creases, pilling and wear. Natural colour, restrained saturation. No text, no labels, no logos, no watermark.
```

---

### Step 2：参考图准备与绑定清单（Muse Video 2 多图参考）

严格提醒用户：**每一个你想保真的小细节，必须单独给一张特写参考图**（否则半途容易变形，例如双心吊坠变单心）。

按顺位列出参考图槽位：
- `@Image1`：[主体/产品状态 A，如未打开/外观正视图]
- `@Image2`：[主体/产品状态 B，如打开后/内部结构图]（如适用）
- `@Image3`：[关键小细节独立特写图，如刻字/纹理/配件/Logo]
- `@Image4`（最后一张）：Step 1 生成的角色设定表

> **平台标签兼容提醒**：不同平台引用参考图的语法不同（如 `@Image1` / `Image 1` / 上传顺序编号），使用非 Muse 平台时只需把标签替换为对应平台的语法即可。
> **防灰底串入铁律**：引用角色表时**必须**加上 `(ignore the grey studio backdrop and the several views, it is only his/her reference)`，防止视频背景变灰棚或出现两个相同的人。

---

### Step 3：10 块骨架完整视频 Prompt（直接复制到 Muse Video 2）

严格按以下 10 个模块顺序组装成**一段连贯英文 Prompt**（**保留摄影机缺陷词、生活锚点句与声音规则，不要擅自润色成广告腔**；引号内对白必须使用目标受众语言，附中文释义）：

1. **Documentary opener（纪实开场）**：`"An unguarded fifteen seconds of real life. Candid vertical phone footage, the kind of clip a [partner/friend] films for their own camera roll, with the specificity and immediacy of a superb fly-on-the-wall documentary."`
2. **Precise place & moment（具体时空）**：城市 + 工作日/周末 + 夜晚/傍晚 + 月份（绝不写 cozy room）。
3. **Character（角色与旧细节）**：姓名、年龄、身份 + `is the [man/woman] in @ImageN: same face, eyes, skin, hair and [outfit] (ignore the grey studio backdrop and the several views, it is only their reference).` + 姿态与磨损细节。
4. **Who is filming（谁在拍）**：画外熟人位置 + `stays off camera. Honest handheld footage, one slightly misjudged zoom in.`
5. **Product（产品锁死）**：逐一绑定 `@Image1..@ImageK`，写明 `Keep the [item] exactly as in @ImageN.`
6. **Living set（活着的场景，防精装民宿摆拍）**：使用平淡的普通顶灯（避免“暖橙炉火 + 冷蓝雪景”这类电影冷暖对比光，也不要写 `dust motes` / `catching the firelight` 等抒情词）。少堆主题道具，优先放“不好看但真实”的生活杂物（如椅背外套、半瓶塑料水杯、拆扁的快递纸箱）+ **`Leave the background alive.`**
7. **Camera flaws & no acting（镜头失误与禁演）**：`Framing responds to them a fraction late. Autofocus hunts once when they push the [object] towards the lens. No poses, no presenting to camera, no theatrical acting.`
8. **Sound（房间原声与对白规则）**：`Live sound:` + 3–4 个具体环境音 + `Casual, quiet everyday [Language] speech, not announcer-like, two distinct natural voices, [filmer]'s closer and louder because they are holding the phone, accurate lip sync, no soundtrack or narration. Keep short natural pauses, hesitation and breaths.`（**中文对白避坑**：不要写 `intelligible` 逼模型按播音腔字正腔圆念稿；句子砍到 **2–4 字口语碎句**，少用感叹号和书面词。）
9. **Timing（时间轴节拍 + 只写动作与视线，不微操表情）**：
   - 默认 **15 秒黄金三段**：`0-4 s`（动作 + 极短口语）→ `4-9 s`（关键触发动作 + 停顿/看向对象）→ `9-15 s`（抬头/自然一笑 + 简短反应句 + **回到当下动作自然收尾**）。
   - **禁止微操表情**：不要写 `eyes go wide / gasps softly / crooked childhood grin / half-confused, half-amused` 等演戏指令，否则表情会生硬像提线木偶；只写**物理动作与视线转移**，微表情交给模型自然过渡。
   - **可选 20–30 秒扩展规则**（仅当剧情确需多轮对话/反转时启用，不强制拉满）：继续按 **3–6 秒一段**切节拍（例如 `0-5 s` → `5-12 s` → `12-20 s` → `20-30 s`），每段只安排 1 个核心物理动作 + 1 句自然短对白，防止后半段发散或表演化。
10. **Ending（自然中断收尾）**：`They carry on with what they are doing as recording stops. Natural motion, ordinary exposure, no slow motion, titles, subtitles, logos or camera interface.`

---

### Step 4：推荐参数、成本参考与诚实局限性

每次生成方案时简明附上：
- **推荐生成参数**：Muse Video 2，画幅 `9:16`（或按需 `16:9`），`720p`，`15s`，**Audio ON**，传入 Step 2 的全部参考图。
- **原文实测成本参考**（2026-12 文章数据）：
  - 角色设定表（Soul 2.0）：不到 `$0.01`
  - 15 秒视频（Muse Video 2）：fal 约 `$0.60`（`$0.04/秒`）；Revana 约 `$1.50`（`$0.10/秒`）
- **抽卡与局限性提醒**：
  1. **微小文字/细节依然模糊**：如刻字、极小 Logo，远/中景难以辨认；必须清晰可读时需单独给特写镜头或后期叠画。
  2. **存在随机性**：不是次次一把成，想卡中特定表情/动作/对白，需预留 **2–3 次抽卡**预算。
  3. **写实 ≠ 爆款**：Prompt 只解决“看起来像真的”，真正让人看完的是**场景与情绪钩子**（误会、反转、生活化玩笑）。
  4. **单条时长与平台差异**：依赖支持原生音画与多图参考的模型（Muse 2 已支持至 30 秒，但默认优先用 **15 秒**保证性价比与稳定性；若平台限制更短或总片长 **>30 秒**，则改用 `muse-video-prompt` 拆镜拼接，并按目标平台替换 `@ImageN` 标签）。
  5. **伦理与披露**：这种逼真度极易误导观众，商业/产品内容建议明确标注为 AI 生成。

---

## 实测避坑（从“AI 感强烈”调到 9/10 的 4 条修正）

真实测试（木屋圣诞父女场景）发现，“去 AI 味”如果写过头，反而会出现另一种假：
1. **反“刻意瑕疵”**：不要硬塞雀斑、痣、泛红；模型会过度执行成假贴图。保留普通干净皮肤 + `not airbrushed` 最自然。
2. **反“微操表情”**：不要写 `eyes go wide / gasps / crooked grin` 逼模型演戏；只写动作和视线，让表情自然发生。
3. **反“播音腔长台词”**：中文对白砍到 **2–4 字口语碎句**（如 `"这按哪儿啊？"` / `"头顶。"` / `"欸，动了！"`），去掉 `intelligible` 这类播音腔约束词。
4. **反“精装民宿布景”**：不要堆满节日道具和电影冷暖对比光（如暖橙炉火 + 冷蓝雪夜）；用平淡顶灯 + 外套/水杯/纸箱这种日常杂物反而一秒变真。

---

## 改写模式（当用户丢来一段“AI 味很重”的旧 Prompt）

如果用户提供的是 V1 风格提示词（如“女孩对镜头展示产品，微微晃动，皮肤真实”）：
1. 用 3–5 条短列表指出它为什么一眼假（对照 6 条铁律）。
2. 自动将其重构成符合 Step 1–3 的 V2 完整写实 Prompt 包，保持产品卖点不变但彻底去掉推销表演感。

---

## 参考原版范例（供校准语感与句式密度，勿直接照抄产品）

> An unguarded fifteen seconds of real life. Candid vertical phone footage, the kind of clip a boyfriend films for his own camera roll, with the specificity and immediacy of a superb fly-on-the-wall documentary. A small Paris apartment on a weekday evening in December. Sarah, 25, French, is the woman in @Image4: same face, eyes, skin, chestnut hair in a tortoiseshell claw clip and cream cable-knit sweater (ignore the grey studio backdrop and the several views, it is only her reference). She sits on a worn grey sofa with her legs tucked under her, hair half up in a claw clip with flyaways, oversized bobbly cream sweater with the sleeves pulled over her hands, chipped nude nail polish, yesterday's mascara. Her boyfriend films her from the armchair opposite and stays off camera. Honest handheld footage, one slightly misjudged zoom in. On her knees: the red matte teddy-bear gift box from @Image1, a glass dome with a preserved red rose on its belly and a small gold winding key on its side. Keep the bear exactly as in @Image1. Hidden inside is the gold necklace from @Image3: an open gold heart interlocked with a second gold heart engraved "Sarah", on a fine gold chain. Keep the necklace exactly as in @Image3, gold, two interlocked hearts. Warm overhead ceiling light, the blink of a small Christmas tree in the corner, torn red wrapping paper and two mugs on the coffee table, a radiator under the window. Honest unretouched skin, faint redness around the nose, flyaway hair catching the light, wool with pilling. Leave the background alive. Framing responds to her a fraction late. Autofocus hunts once when she pushes the bear towards the lens. No poses, no presenting to camera, no theatrical acting. Live sound: the paper rustling under her knee, the radiator ticking, a neighbour's muffled TV through the wall, the small click of the dome opening. Intelligible French dialogue, two distinct natural voices, his closer and louder because he is holding the phone, accurate lip sync, no soundtrack or narration. The quoted lines happen once each, in order, casually, as if just thought of. Keep the hesitation and breaths. Let one reply start on the tail of a laugh. 0-4 s: She turns the bear in her hands, polite and amused, and says « Il est trop mignon… c'est une veilleuse ? » He answers, trying not to laugh: « Tourne la petite clé. » 4-9 s: She turns the gold key, the rose dome swings open like a little door and shows the necklace from @Image2 lying on white satin inside the bear. She goes quiet, breathes in, « Attends… » 9-15 s: She lifts the chain with two fingers, the interlocked gold hearts from @Image3 turn in the light close to the lens, the engraved name catches a reflection. She laughs, covers her mouth with her sleeve and says « C'est mon prénom ?! T'es bête… » then pushes his knee off-frame, the phone shakes. They carry on with what they are doing as recording stops. Natural motion, ordinary exposure, no slow motion, titles, subtitles, logos or camera interface.
