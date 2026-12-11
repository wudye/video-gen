# **MotionForge 改造完整方案**

**目标：将现有短视频 AI 创作工具扩展为支持长视频、2D/3D 混合制作、人工交互编辑和外部剧本导入的视频制作系统。**

## **一、改造目的**

以开源项目 [MotionForge](https://github.com/aykutucesai/motionforge?utm_source=chatgpt.com) 为基础，尽可能保留它原有的 AI 创作 Agent、场景生成能力、HTML/GSAP/Three.js 渲染引擎和视频输出管线。

不重新开发一套视频生成系统，而是在原有能力上增加长视频制作、剧本编辑、外部内容导入、可视化控制、镜头管理和渲染任务管理。

最终形成一个系统：

- 可以由 AI 从 Brief 开始自主创作。
- 可以由用户提供自己的剧本和分镜。
- 可以制作几分钟到 15 分钟甚至更长的视频。
- 可以混合使用 2D、3D、图片和已有视频。
- 可以通过前端直接修改画面、镜头和视频参数。
- 可以根据用户设备性能和输出需求选择质量、速度和渲染方式。

**核心原则：AI 负责辅助创作和执行，用户拥有内容、画面和最终输出的控制权。**

## **二、总体工作流程**

**1. Brief — 视频需求输入**

主题、背景资料、目标受众、时长、风格、内容要求

**2. Hook & Script — 剧本生成与编辑**

AI 生成 / 人工修改 / 外部 AI 剧本导入

**3. Storyboard — 分镜生成与编辑**

AI 生成 / 人工修改 / 外部分镜导入

**4. Voice & Timing — 语音与时间同步**

TTS、用户录音、旁白、字幕、时间轴

**5. Scene Production — 场景制作**

2D / 3D / 图片 / 视频素材 / 动画 / 特效

**6. Preview & Editing — 预览与交互编辑**

前端编辑参数、AI 对话修改、局部预览

**7. Render & QA — 渲染与质量检查**

分镜渲染、缓存、断点恢复、自动 QA

**8. Delivery — 最终视频输出**

MP4、封面、字幕、不同分辨率和质量版本

其中第 2、3、5、6、7 阶段是本次改造的重点。

## **三、具体改造内容**

### **1. Hook & Script：增加剧本编辑与外部导入**

第一个主要改造点

保留 MotionForge 原来的 AI 剧本生成能力，但不再要求用户必须接受它生成的剧本。

增加三种使用方式：

| 方式      | 说明                                 |
| ------- | ---------------------------------- |
| AI 自动生成 | 根据 Brief 生成 Hook 和完整剧本             |
| 人工编辑    | 在前端直接修改 AI 生成的剧本                   |
| 外部剧本导入  | 粘贴或导入 ChatGPT、Gemini、Claude 等生成的剧本 |

需要增加的功能：

- 完整剧本编辑器，支持长文本和章节管理。
- 支持修改、删除、添加章节。
- 支持 AI 对话修改指定段落或章节。
- 支持外部剧本粘贴、文件导入。
- 支持将普通文本解析为内部统一剧本结构。
- 对缺少的信息进行提示，例如章节、旁白、画面说明。
- 支持章节锁定、版本保存和回退。
- 用户确认剧本后进入下一阶段。

这里必须区分两个层次：

**Script：讲什么。** 包括章节、叙事内容、旁白、文字和数据。

**Storyboard：怎么呈现。** 包括镜头、画面、构图、素材、动画和时长。

不要把剧本和分镜混为一体。

另外，外部 AI 已经完成详细分镜时，也应该允许用户直接导入，跳过系统再次生成分镜的环节。

### **2. 长视频支持：扩展原有工作流**

不需要把短视频和长视频设计成两套系统。

原有 Brief、Hook & Script、Voice & Timing 等流程都可以保留。根据用户设置的视频时长和内容复杂度，生成不同规模的剧本和制作任务。

建议支持：

- 短视频：沿用原有模式。
- 中长视频：增加章节规划和长剧本生成。
- 15 分钟及以上：支持多章节、多镜头和长时间轴。
- 允许用户自行设置目标时长，不设定只能生成几十秒视频的产品限制。

长视频制作需要增加：

1. 章节级剧本管理。
2. 多镜头独立管理。
3. 长时间轴。
4. 镜头级生成、修改和渲染。
5. 任务状态保存和断点恢复。
6. 已完成镜头缓存，避免重复渲染。

重点不是让 AI 一次性生成 15 分钟完整视频，而是让它生成和管理一个由多个镜头组成的视频工程。

### **3. Storyboard：分镜生成与管理**

分镜可以由 MotionForge 生成，也可以来自外部 AI。

每个镜头需要有独立的结构化描述：

| 参数   | 内容                 |
| ---- | ------------------ |
| 镜头编号 | Shot ID            |
| 所属章节 | Chapter            |
| 镜头时长 | Duration           |
| 画面描述 | Visual Description |
| 视觉类型 | 2D / 3D / 图片 / 视频  |
| 摄像机  | Camera             |
| 动画   | Animation          |
| 素材   | Asset References   |
| 旁白   | Voice-over         |
| 字幕   | Captions           |

支持用户调整镜头顺序、时长、画面内容和素材。

分镜确认后再进入场景制作。

### **4. 2D / 3D 混合场景制作**

核心渲染能力保留

保留 MotionForge 原来的 HyperFrames、HTML、GSAP、Three.js 技术路线。

但需要明确：**不是所有镜头都必须变成 3D。**

[Green Minimalist Data Report Infographic- MiriCanvas](https://images.openai.com/static-rsc-4/iSuAV3VKjWqG4fzxiM1ASMd7yulRUZeMMxdxFyik2AMQg5aOwWhiGb2MjkjoZcC2xAtaK8F56664r1KlJREpcgcywV0hWVf6TABecLvi9tMiTjWN7FoI-VNOeoA0ZkYPjk6x9FJPzwfKBbzflX7LIPhaudbAnvVsPDXDctaUFCI?purpose=inline)

**2D 场景**

HTML、CSS、GSAP、SVG、图表、文字动画、信息图表。

[Mastering Network Diagnostics: Unlocking the Power of Traceroute and Tracepath for Troubleshooting | by Jerome Decinco | Medium](https://images.openai.com/static-rsc-4/9CsqpAiOVBhpQJJ10a7LCmvdZhg-wsD8xYQNuD-IzCNU0QJ0mWOSnwtZDxmshTMW08dYvKZE6Va0UfBC8ik46wI9_P1YU8J-RYa9UqnC03zGQDCrBfyXMkrqpCthf_Zug78t5ZtqbAmpwKuvo5N3rpvxpK3ZyrgCgI26X0By3N0?purpose=inline)

**3D 场景**

Three.js、地图、地球、模型、空间动画、摄像机运动。

[Pushing Toward APUSH: Online Resources to Help Prepare Students for the AP U.S. History Exam](https://images.openai.com/static-rsc-4/2bWLeK0DgdK_438Dn6L8LJvRq8RzEkuxoWMmxWQCucbCqlTIbNa7uBYKjpZQsiFO-VvWswZw5ELhmEBHYwq9PINleecrfqkNb0eJBJNQ6iGMBRYfUVzpGFSFlKWKHc1M_YThPehRR5GndqASk2Tfb3FkAoW-TF2HZ6x3JSWL77M?purpose=inline)

**图片场景**

照片、截图、地图、图表、文件和已有图片素材。

[Top Down Footage Of Cars Passing Through Road Intersection In Urban Borough. Hig by 21Aerials - Stock Video | Motion Array](https://images.openai.com/static-rsc-4/mFTB7C47T5Arvm1EDphYifjQjO8AzkLAKFqOtb2aitNPV4xmwac2Q6NgWvDUQ5dNHKLGotTtWWk0omZ_RjhHtpQ5XmXHE14Hvriv6pKht6CECXMWsCafcP1LRmOgPyjbl1OptxYOG8k-ffooL-BBkGdbkM8DM5XlLUDLk_j_Ico?purpose=inline)

**视频场景**

已有视频、实拍素材、录屏和外部视频片段。

例如一段 15 分钟视频，可以由 3D 地球动画、2D 数据图表、图片展示、实拍视频和文字演示组成。

具体比例由分镜决定，而不是固定比例。

### **5. 图片和视频素材的自由插入**

增加统一的素材管理和镜头素材编辑能力。

支持：

- 在任意镜头插入图片。
- 在任意时间点插入已有视频。
- 替换 AI 生成的图片或视频。
- 调整素材位置、大小、裁切和显示时间。
- 设置淡入淡出、移动、缩放等动画。
- 添加地图、截图、图表、音效和背景音乐。
- 支持同一个素材在不同镜头中重复使用。

不应限制素材必须在视频生成前准备好，制作过程中也可以随时插入或替换。

### **6. 前端可视化编辑与 AI 对话**

这是第二个重要的用户交互改造点。

不能只让 AI 生成代码，然后用户只能接受结果。

前端应当能够查看和修改当前镜头的主要参数：

| 类型  | 可编辑内容            |
| --- | ---------------- |
| 场景  | 场景模板、2D/3D 类型、背景 |
| 物体  | 位置、大小、颜色、旋转      |
| 摄像机 | 位置、角度、视野、运动      |
| 动画  | 起止时间、速度、方向、效果    |
| 素材  | 图片、视频、模型、替换      |
| 文字  | 内容、字体、颜色、位置、大小   |
| 时间  | 镜头时长、素材时长、转场     |
| 输出  | 分辨率、帧率、质量        |

同时提供 AI 对话修改功能。

例如：

- 把这个地球缩小 20%。
- 将地图移动到画面右侧。
- 把当前 3D 场景改成 2D 信息图表。
- 在这个镜头中加入一张历史照片。
- 将动画速度降低一半。
- 把这段旁白对应的字幕放在底部。

前端修改的是结构化场景参数，AI 修改的也是同一套参数，而不是直接修改最终 MP4 文件。

### **7. 时间轴、多轨道与局部渲染**

长视频需要一个统一的时间轴管理界面。

建议包含：

- 镜头轨道。
- 2D/3D 场景轨道。
- 图片素材轨道。
- 视频素材轨道。
- 旁白和音频轨道。
- 字幕轨道。
- 背景音乐和音效轨道。

每个镜头可以单独预览、修改和渲染。

修改一个镜头时，只重新渲染受影响的部分，其他已完成内容直接使用缓存。

支持暂停、恢复、失败重试和项目重新打开后继续制作。

### **8. 视频输出参数完全可选**

视频质量、生成时间和设备性能应由用户决定。

建议提供预览和正式输出两种主要模式。

| 参数   | 默认建议     | 用户可调整              |
| ---- | -------- | ------------------ |
| 视频比例 | 9:16     | 16:9、1:1 等         |
| 分辨率  | 720×1280 | 480p、720p、1080p 等  |
| 帧率   | 15 FPS   | 10、15、24、30、60 FPS |
| 编码   | H.264    | 其他可用编码             |
| 容器   | MP4      | 按需选择               |
| 音频   | AAC      | 采样率、码率等            |
| 质量   | 标准       | 快速预览、高质量输出         |

不同镜头也可以有不同的渲染策略。

例如：

- 2D PPT 风格动画可以使用较低帧率。
- 3D 快速运动场景可以使用 24 FPS。
- 静态图片和已有视频可以直接复用，不必重新生成画面。
- 低质量预览满意后，再正式渲染。

**建议默认性能测试基准：15 分钟、720×1280、15 FPS。**

这是规划测试规格，不是已经验证的渲染耗时承诺。需要分别测试 2D、3D、图片和视频素材的实际耗时。

### **9. AI 质量检查与纠错**

保留原有 QA 能力，并扩展到长视频和镜头级检查。

主要包括：

- 文字溢出和字幕安全区域。
- 图片变形、拉伸和裁切错误。
- 物体重叠和元素缺失。
- 镜头与分镜描述不一致。
- 动画跳变和时间同步错误。
- 旁白与字幕不同步。
- 镜头之间风格不一致。
- 音频响度和音画同步。

支持生成预览图、Contact Sheet，并允许用户针对检查结果进行修改。

### **10. 项目管理和版本管理**

增加长视频工程管理：

- 一个项目包含多个章节和镜头。
- 保存剧本、分镜和场景参数。
- 保存素材引用和版本。
- 保存渲染参数和输出记录。
- 镜头可以锁定，避免其他修改影响。
- 支持项目复制、版本比较和回退。
- 保存任务状态，支持断点恢复。

## **四、原仓库保留与改造对照**

以下是基于目前已查阅的 MotionForge README 做出的初步判断，不等于已经逐文件审计源码。

| 模块              | 原仓库基础   | 改造方向         |
| --------------- | ------- | ------------ |
| Brief           | 已有      | 保留           |
| Hook & Script   | 已有      | 增加编辑器、外部剧本导入 |
| Voice & Timing  | 已有      | 扩展长旁白和时间同步   |
| Style & Brand   | 已有      | 保留           |
| Scene Engine    | 已有      | 扩展混合场景和长视频管理 |
| Three.js        | 已有      | 保留           |
| HTML / GSAP     | 已有      | 保留           |
| QA              | 已有      | 扩展长视频 QA     |
| Render / Export | 已有      | 增加局部渲染、缓存和恢复 |
| 多镜头工程管理         | 未确认完整支持 | 重点扩展         |
| 前端剧本编辑器         | 未确认完整支持 | 新增           |
| 外部剧本导入          | 未确认完整支持 | 新增           |
| 可视化场景参数编辑器      | 未确认完整支持 | 新增           |
| 多轨时间轴           | 未确认完整支持 | 新增或扩展        |

## **五、建议的技术架构**

不建议为了这些改造更换 MotionForge 的核心渲染技术。

**Frontend — 用户交互界面**

项目管理 / 剧本编辑器 / 分镜编辑器 / 场景编辑器 / 时间轴 / 预览

**Project & Workflow Management**

项目、章节、镜头、素材、版本、任务状态

**AI Agent & Content Processing**

剧本解析 / 分镜解析 / 场景编排 / AI 对话修改 / QA

**MotionForge Core**

HyperFrames / HTML / GSAP / Three.js / Remotion / Canvas

**Render & Media Pipeline**

Chromium / FFmpeg / GPU / CPU / 缓存 / 局部渲染 / 视频合成

这里最重要的是增加一个统一的内部数据结构，让外部剧本、分镜和前端编辑都能转换成可执行的场景配置。

建议分为：

- Script Schema：剧本结构。
- Storyboard Schema：分镜结构。
- Scene Schema：场景和物体参数。
- Timeline Schema：时间轴和素材轨道。
- Render Spec：输出质量和渲染配置。

这样可以避免不同 AI 平台输出不同格式，导致后续场景制作无法衔接。

## **六、最终目标与验收标准**

改造完成后，至少应该能够完成下面这个实际案例：

**测试项目：15 分钟的国际局势分析视频**

目标时长

**15 分钟**

输出规格

**720×1280 / 15 FPS**

视频格式

**MP4**

**内容构成示例**

5 分钟 3D

5 分钟 2D

5 分钟素材

只是测试示例，不是固定制作比例。

**验收过程**

- 可以使用 MotionForge 生成剧本。
- 可以将 Gemini 等外部 AI 生成的剧本粘贴进来替换。
- 可以编辑、锁定和确认剧本。
- 可以导入或生成分镜。
- 可以混合 2D、3D、图片和已有视频。
- 可以在前端修改镜头参数。
- 可以通过 AI 对话修改画面。
- 可以单独渲染镜头，修改后只重新渲染受影响部分。
- 可以暂停、恢复任务。
- 可以完成 15 分钟 MP4 输出。

## **七、最终定位**

改造后的 MotionForge 不再只是一个通过 AI Agent 编写代码并生成短视频的工具，而是一个：

**AI-assisted Interactive 2D/3D Video Production System**

即 AI 辅助的交互式 2D/3D 视频制作系统。

它的特点是：

1. 保留原有 AI 视频创作能力。
2. 支持短视频和长视频。
3. 支持外部 AI 剧本和分镜。
4. 支持人工编辑和 AI 协同修改。
5. 支持 2D、3D、图片和视频混合制作。
6. 支持镜头级控制、预览、渲染和断点恢复。
7. 支持用户自主选择最终视频质量和输出参数。

**最关键的改造原则：不要重写 MotionForge 已有的创作与渲染能力，而是补上它作为完整视频制作系统所欠缺的用户控制层和长视频工程管理层。**

这就是我建议采用的完整改造方案。实际开始编码前，下一步应对仓库源码逐项核对上述保留与新增边界，尤其是剧本数据结构、场景渲染入口、缓存机制和 FFmpeg 合成流程，避免重复开发已有能力。


