# MotionForge 视频制作平台 修订方案 v3

日期：2026-12-11

本版在原方案（含目的）、第一份源码审查、第二份 React + FastAPI 方案的基础上，合并了源码核对结果和以下已确定的决策：本机使用、PostgreSQL、只做 9:16 竖版、MCP / Skills / RAG 一并纳入、不分阶段而是边调试边一次性完成、知识库面向"任何题材"的长期积累。

---

## 一、目标与定位

**定位：以 MotionForge 的场景契约和渲染内核为执行层，新建一个本机运行的、AI 辅助的交互式 2D/3D 视频制作平台，并配套一个持续积累的多模态知识库与素材库。**

- AI 可以从 Brief 自主创作，也可以接收用户或外部 AI 提供的剧本和分镜。
- 支持 1 分钟内的短视频自动模式，以及几分钟到 15 分钟以上的长视频交互模式。
- 2D、3D、图片、已有视频自由混合。
- 前端编辑和 AI 对话修改的是同一份结构化数据，而不是 MP4 或代码。
- 知识库不是为某个项目服务，而是为"制作任何题材的视频"长期积累：资料既是**事实来源**，也是**画面素材**。

核心原则不变：AI 负责辅助和执行，用户掌握内容、画面和最终输出的控制权。

---

## 二、已确定的关键决策

| 决策 | 结论 |
|---|---|
| 部署形态 | 本机单用户，Docker Compose 运行 PostgreSQL 等服务，无需登录和权限系统 |
| 数据库 | PostgreSQL 16 + pgvector（向量）+ 中文分词插件（pg_jieba 或 zhparser） |
| 文件存储 | 本地磁盘，按内容哈希存放原件、代理文件、场景目录和渲染产物 |
| 画幅 | 只做 9:16。设计坐标系固定 1080×1920，720×1280 等输出靠整体缩放 |
| 前后端 | React 前端 + FastAPI 后端 + Node 渲染 Worker |
| 预览 | iframe 加载场景，前端执行 `tl.seek(t)` 并派发 `hf-seek` 事件 |
| 渲染 | 改写仓库自带 `render.mjs`，不依赖 `npx hyperframes render` |
| 场景可编辑性 | 模板参数（schema 驱动）+ 所有场景通用的变换层；自由代码场景深度修改走 AI |
| Agent | 后端状态机管流程；Agent 只是工具调用者 |
| MCP | 统一工具层同时供前端、内部 Agent、外部 MCP 客户端（Claude Code / Claude Desktop）使用 |
| Skills | 改写 MotionForge 原有 skills：流程进状态机，知识进提示词，操作改为调用工具 |
| RAG | 一开始就做完整的多模态知识库，不放到后期 |
| 开发方式 | 先打通最小全链路，再所有层一起加厚，每轮跑完整测试项目 |
| 不使用 | Remotion（商用许可限制） |

---

## 三、总体架构

```
┌─ React 前端 ───────────────────────────────────────────────┐
│ 项目 │ 资料库 │ 剧本 │ 分镜 │ 场景编辑 │ 时间轴 │ 预览 │ 渲染  │
├─────────────── REST + SSE ─────────────────────────────────┤
│ FastAPI 后端                                                │
│  Workflow   阶段状态机 / 审批门 / 短视频与长视频两种模式        │
│  Tool Layer 统一工具定义（JSON Schema）→ 前端 / Agent / MCP    │
│  Agent      LLM 调用工具；Skills 作为分阶段提示词              │
│  Knowledge  资料导入 / 解析 / 切分 / 向量 / 混合检索 / 出处     │
│  Project    工程 / 剧本 / 分镜 / 镜头 / 版本 / 锁定             │
│  Jobs       统一任务队列：导入任务 + 渲染任务 + QA 任务          │
├─ MCP Server（薄转接层，调用同一个 Tool Layer）───────────────┤
├─ Scene Engine（复用 MotionForge）──────────────────────────┤
│  #root / .clip / __timelines 契约 + hf-seek                 │
│  mf-runtime.js  mf-three.js  base.css  16 模板 + 新增模板     │
├─ Render Worker（Node）─────────────────────────────────────┤
│  Playwright → seek + 派发 hf-seek → PNG → ffmpeg            │
├─ 本机模型服务（可替换为 API）──────────────────────────────┤
│  bge-m3 向量  bge-reranker  Whisper 转写  视觉模型描述图片  OCR │
└───────────────────────────────────────────────────────────┘
          PostgreSQL + pgvector            本地文件存储
```

分工：MotionForge 负责"HTML/GSAP/three.js → 确定性视频帧"，新平台负责"人和 AI 怎样一起创作、管理资料和这些帧"。

---

## 四、场景与可编辑性

### 4.1 源码核对结论

- 16 个模板都有 `params.json`，含 `type / default / description / enum`；`new-scene.sh --params` 内置校验（拒绝未知键、检查 enum）。
- **参数几乎全是内容参数**（文字、数值、颜色、时间），约 200 个参数里基本没有位置、大小、摄像机。`globe-arcs-3d` 的 13 个参数里没有地球大小或位置。
- **25 个数组/对象参数全部没有 `items` / `properties`**，结构只写在 description 里。
- 参数在页面加载时由 `MF.params()` 读取，改参数需重新加载场景。

### 4.2 三层编辑模型

| 层 | 作用 | 适用 | 实现 |
|---|---|---|---|
| 模板参数层 | 内容：文字、数值、颜色、数据数组 | 模板场景 | params JSON，由 schema 自动生成面板 |
| 通用变换层 | 版面：主体位置、缩放、透明度、文字区位置；3D 摄像机预设 | **所有场景** | 场景外层容器的 CSS transform；3D 场景约定统一的 camera 预设参数 |
| 代码层 | 结构性改动 | 自由场景 | AI 改代码 → 生成新版本 → 预览对比 → 用户确认 |

"把地球缩小 20% 放左边"由通用变换层实现；"把城市改成北京和莫斯科"由模板参数层实现；"把 3D 场景改成 2D 图表"是换模板或改代码。

### 4.3 必做的 Schema 升级

- 把 16 个模板的 `params.json` 升级为标准 JSON Schema（补全 `items`、`properties`、`minimum/maximum`、`format`，如颜色、素材引用）。
- 增加 UI 提示字段（控件类型、分组、单位），让面板自动生成可用。
- 新增模板必须附完整 schema，校验器从 `new-scene.sh` 移到后端统一执行。

### 4.4 预览

- iframe 加载场景，按 1080×1920 渲染、CSS 缩放显示。
- 拖动时间轴：前端 `tl.seek(t)` + 派发 `hf-seek`（带 `waitUntil`），实时。
- 修改参数：防抖 → 重新加载 iframe → 跳回当前时间点。3D 场景重新加载有几百毫秒到数秒开销，需显示加载状态。
- 变换层修改不需要重新加载，直接改 CSS。

### 4.5 模板库扩充

16 个模板撑不起"任何题材"。这是长期工作：信息图表、时间线、地图（2D/3D）、对比、引用、人物介绍、流程、图片展示（Ken Burns）、视频画中画、字幕条等。Agent 生成的自由场景被反复使用时，提升为新模板。

---

## 五、知识库与素材库（多模态 RAG）

### 5.1 设计原则

- **全局库，不属于某个项目。** 资料长期积累，用集合、标签、主题组织，项目只引用。
- **资料有双重身份：知识 + 素材。** 一张图片既能被检索出"它说明了什么"，也能被直接放进镜头；一段视频既能提供转写文字里的事实，也能按时间码截取片段当画面。
- **每一条事实、每一个素材都可追溯到原件和位置**（页码、时间码、网址、截取时间）。
- **时间敏感。** 每份资料记录发布日期和导入日期，检索可按时间过滤，避免用旧信息讲新事。
- **默认本机处理，可切换 API。** 资料不出本机；需要更强能力时按任务切换到外部 API。

### 5.2 各类资料的处理管线

| 类型 | 解析 | 产出的可检索单元 | 同时作为素材 |
|---|---|---|---|
| PDF | 文本抽取；扫描件 OCR；表格和图片单独抽出 | 按标题和段落切分的文本块（带页码） | 抽出的图片、图表进素材库 |
| 网页 | 抓取后提取正文，保存快照和抓取时间 | 正文文本块 + 页面中的图片 | 图片、截图 |
| 图片 | OCR 识别文字；视觉模型生成描述；图像向量 | 描述文本 + 图像向量 + OCR 文字 | 直接作为图片素材 |
| 视频 | ffmpeg 抽音频 → Whisper 转写（带词级时间戳）；镜头切换检测 → 关键帧 → 视觉描述 | 按时间段的转写文本块 + 关键帧描述 + 图像向量 | 按时间码截取片段，生成代理文件 |
| 音频 | Whisper 转写 | 时间段文本块 | 音效、旁白、背景音乐 |
| Word / 文本 | 结构化抽取 | 文本块 | — |

所有导入都走统一任务队列，可暂停、恢复、重试，显示进度。原件按内容哈希去重。

### 5.3 检索

- **混合检索**：pgvector 语义检索 + PostgreSQL 中文全文检索（pg_jieba / zhparser）并行，合并后用 bge-reranker 重排。
- **跨模态**：文字查图片和视频片段（文本向量对图像描述；可选图像向量模型做以文搜图）。
- **过滤条件**：集合、标签、资料类型、语言、发布日期范围、来源可信度、版权状态。
- **返回结果带出处**：原件、页码或时间码、片段原文。

### 5.4 与制作流程的连接

- 写剧本时：按章节主题检索资料，AI 生成的每个事实和数字关联到资料片段，前端可点开原文核对。
- 做分镜时：按画面描述检索图片和视频片段，直接推荐为镜头素材。
- QA 时：检查每个数据镜头是否有出处、出处是否过期。
- `stat-counter` 等模板本来要求"每个数字都有真实来源"，出处字段直接从这里填。

### 5.5 版权与署名

每个素材记录来源、许可类型、署名要求、可否商用。渲染输出时自动生成素材署名清单。OpenStreetMap 等需要署名的数据单独标注。

### 5.6 模型选择（默认本机）

| 用途 | 默认本机模型 | 可选 API |
|---|---|---|
| 文本向量 | bge-m3（中英多语言） | 外部 embedding API |
| 重排 | bge-reranker-v2-m3 | — |
| 语音转写 | faster-whisper large-v3 | 外部转写 API |
| 图片描述 | 本机视觉语言模型 | Claude 等多模态 API |
| OCR | PaddleOCR | — |

模型通过统一接口调用，后续替换不影响数据结构（更换向量模型时需要重建向量，预留重建任务）。

---

## 六、Agent、MCP 与 Skills

### 6.1 工作流状态机

把 MotionForge `motion-director/SKILL.md` 的 15 步流程和 G1–G7 审批门重建为后端状态机：

- 阶段：Brief → 资料检索 → 剧本 → 分镜 → 语音与时间 → 场景制作 → 预览编辑 → 渲染与 QA → 交付。
- 每个阶段的状态、输入输出、审批结果存数据库，不依赖对话记忆。
- 短视频模式：自动推进，只在关键门停下；长视频模式：逐章节、逐镜头确认。1 分钟只是默认分流，用户可切换。

### 6.2 统一工具层

一份工具定义（JSON Schema 输入输出），三个调用方：前端、内部 Agent、MCP 客户端。所有校验（schema、锁定、版本快照）都在后端执行。

工具分组示例：

- 资料：`ingest_source`、`search_knowledge`、`get_source_excerpt`、`search_assets`
- 剧本：`create_script`、`import_script`、`update_chapter`、`lock_chapter`
- 分镜：`import_storyboard`、`create_shot`、`reorder_shots`、`set_shot_duration`
- 场景：`set_template`、`update_shot_params`、`update_shot_transform`、`attach_asset`、`edit_scene_code`
- 音频：`generate_voiceover`、`align_captions`
- 渲染与 QA：`render_shot`、`render_project`、`run_qa`、`get_job_status`

### 6.3 MCP

MCP Server 只是调用同一工具层的薄转接层。本机运行时，在 Claude Code 或 Claude Desktop 里就能直接查资料、改镜头、发起渲染，所有改动进入同一个工程并留下版本。

### 6.4 Skills

| MotionForge 原内容 | 新位置 |
|---|---|
| 流程步骤、审批门 | 后端状态机 |
| 写 Hook、选模板、风格规范、QA 标准等专业知识 | 分阶段系统提示词，同时保留为 skill 文件 |
| "写 direction.json / 建场景目录"等操作指令 | 全部改写为调用工具 |

内部 Agent 和通过 MCP 接入的外部 Agent 使用同一份 skills，只维护一处，避免两套事实来源。

---

## 七、语音、字幕与时间轴

这是上一版方案遗漏最多的部分。长视频的时间轴以旁白为骨架。

- 旁白来源：TTS、用户录音、导入音频。
- 词级时间戳：复用 `word_timings.py` 思路，用 Whisper 对齐，得到每个词的起止时间。
- 镜头时长默认由对应旁白段落决定，可手动覆盖。
- 字幕由旁白文本 + 时间戳自动生成，可编辑，`word-captions` 模板作为字幕渲染层。
- 轨道：镜头、场景、图片、视频、旁白、字幕、背景音乐、音效。
- 音频 QA：复用 `loudness.sh` 做响度标准化，检查音画同步。

---

## 八、渲染与合成

### 8.1 改写 render.mjs

源码现状：只调用 `tl.seek()` 不派发 `hf-seek`（3D 冻结）；JPEG q95 截图 + x264 二次有损；失败时删除临时目录、进度全丢。

改写要点：

- seek 时派发 `hf-seek` 并等待 `waitUntil`。
- 高质量档用 PNG 截图；预览档可保留 JPEG。
- 按镜头切分任务，长镜头再按 5–10 秒分段；Worker 复用页面，避免每段重新加载 3D。
- 缓存键：`hash(场景文件 + params + 变换层 + 素材哈希 + fps + 分辨率 + 质量档)`。
- 每段完成即落盘并写入数据库，失败只重跑失败段；支持暂停、恢复、重新打开工程后继续。
- 进度通过 SSE 推送前端。
- 渲染并行数可设置；用户在编辑时可自动降低并行，避免和预览抢 CPU。

### 8.2 不同类型镜头的渲染策略

| 镜头类型 | 方式 |
|---|---|
| 2D / 3D 场景 | Playwright 逐帧截图 |
| 纯图片 | ffmpeg 直接生成（缩放、平移动画），不走浏览器 |
| 视频素材 | **不放进 HTML**（契约禁止 wall-time `<video>`），ffmpeg 直接截取、转码 |
| 视频 + 文字叠加 | HTML 文字层单独渲染为透明视频，ffmpeg overlay |

### 8.3 合成

- 各段统一编码参数后拼接。
- 镜头之间有转场（淡化、推移）时，只对重叠区间重新编码，其余部分直接拼接。
- 混入旁白、背景音乐、音效，响度标准化，输出 MP4，同时导出字幕文件、封面和素材署名清单。

### 8.4 输出参数

比例固定 9:16；分辨率 480p / 720p / 1080p；帧率 10 / 15 / 24 / 30 / 60；质量档预览 / 标准 / 高质量。镜头可单独设置帧率（静态 2D 可低，3D 运动用 24）。

---

## 九、数据模型（核心表）

**工程与创作**

```
projects          id, name, mode(auto|interactive), render_spec JSONB, workflow_state
briefs            id, project_id, content JSONB
scripts           id, project_id, version, source(ai|manual|import), status, created_at
chapters          id, script_id, order, title, narration, locked, status
storyboard_shots  id, chapter_id, order, visual_description, visual_type, camera,
                  animation, captions, duration_hint
shots             id, storyboard_shot_id, template_id, params JSONB, transform JSONB,
                  scene_path, scene_hash, duration, fps, status, locked
shot_versions     id, shot_id, version, params, transform, scene_hash, note, created_at
workflow_events   id, project_id, stage, action, actor(user|agent|mcp), payload, created_at
```

**音频与时间轴**

```
audio_tracks      id, project_id, kind(voice|music|sfx), asset_id, start, gain
narration_segments id, chapter_id, audio_asset_id, text, start, end, word_timings JSONB
captions          id, project_id, start, end, text, style JSONB
timeline_items    id, project_id, track, ref_type, ref_id, start, duration, transition JSONB
```

**知识库与素材库**

```
collections       id, name, description, tags
sources           id, kind(pdf|web|image|video|audio|doc), uri, file_hash, title,
                  published_at, imported_at, language, reliability, license, attribution
source_chunks     id, source_id, kind(text|transcript|image_caption|ocr|keyframe),
                  content, page, t_start, t_end, embedding vector, tsv tsvector, meta JSONB
assets            id, source_id, kind, path, proxy_path, hash, width, height, duration,
                  license, attribution, meta JSONB
asset_clips       id, asset_id, t_start, t_end, description, embedding vector
citations         id, ref_type(chapter|shot|caption), ref_id, chunk_id, note
shot_assets       shot_id, asset_id, clip_id, track, start, duration, transform JSONB
```

**任务与渲染**

```
jobs              id, kind(ingest|render|qa|embed_rebuild), spec JSONB, status, progress, error
render_chunks     id, job_id, shot_id, index, cache_key, status, path
qa_results        id, project_id, shot_id, check, severity, detail JSONB, resolved
```

---

## 十、开发方式：先打通全链路，再整体加厚

不按模块逐个做完，而是先让每一层都有能跑的最小版本，然后所有层一起加厚。每天都能跑完整流程，边跑边调。

### 10.1 第一步：最小全链路

1. Docker Compose 起 PostgreSQL + pgvector + 中文分词。
2. 导入 1 份 PDF、1 个网页、几张图片、1 段视频 → 解析、转写、向量化。
3. 检索资料，AI 写出 2 个章节的剧本，每个事实带出处。
4. 生成 3 个镜头：`stat-counter`、`globe-arcs-3d`、1 张图片；外加 1 段视频素材片段。
5. 前端改参数和变换层，iframe 实时预览。
6. TTS 生成旁白，对齐字幕。
7. 渲染（验证 3D 不冻结、测单帧耗时），合成 MP4。
8. 在 Claude Code 里通过 MCP 修改一个镜头，重新渲染只更新这一段。

这一步同时完成原 M0 的三项技术验证。

### 10.2 之后：整体加厚

每一轮都用同一个测试项目（15 分钟国际局势分析视频，720×1280，15 FPS）跑完整流程，同时推进：

- 资料管线：格式覆盖、OCR、视频镜头检测、去重、批量导入。
- 编辑：16 个模板的 schema 升级、变换层、剧本编辑器、外部剧本和分镜导入、版本与锁定。
- 渲染：缓存、断点续渲、转场、多档质量。
- 时间轴：多轨道、音频轨、响度。
- 模板库：持续扩充。
- QA：文字溢出、出处检查、音画同步、Contact Sheet。

### 10.3 验收标准

- 资料库可导入 PDF、网页、图片、视频，检索能返回带出处的文本和可用的视频片段。
- 可用 AI 生成剧本，也可粘贴外部 AI 剧本替换；可编辑、锁定、确认。
- 可导入或生成分镜。
- 可混合 2D、3D、图片、视频素材。
- 前端可改参数和版面；AI 对话和 MCP 修改的是同一份数据。
- 修改一个镜头只重渲受影响的部分；可暂停、恢复。
- 完成 15 分钟 MP4，附字幕文件和素材署名清单。

---

## 十一、风险、待验证项与许可

### 11.1 待实测

- 720×1280 @ 15 FPS 下 2D、3D 单帧耗时；15 分钟总耗时（粗估 40–90 分钟，未验证）。
- 整体缩放输出 720 时，3D 的 GPU 工作量是否真的减少。
- 3D 模板动画按 30 FPS 调校，15 FPS 下的观感。
- 浏览器预览（有 GPU）与无头渲染（可能是软件渲染）的画面一致性，用抽帧比对检查。
- 本机模型（bge-m3、Whisper、视觉模型）同时运行时的内存和速度，与渲染争用资源的情况。

### 11.2 主要风险

- **工作量**：需要新建的代码量以数万行计，模板库需要长期扩充。一人开发时工期要按较长周期估计。
- **资料增长**：向量索引使用 HNSW，百万级文本块可用；更换向量模型需要全部重建，需预留任务。
- **视频素材存储**：原件 + 代理文件占用大量磁盘，需要存储管理和清理策略。
- **事实时效**：国际局势类内容依赖资料日期，检索默认优先较新的资料，并在 QA 中提示过期出处。

### 11.3 许可

| 组件 | 许可 | 说明 |
|---|---|---|
| MotionForge | MIT | fork 后自主维护，上游提交很少，不依赖上游 |
| HyperFrames 契约 | Apache-2.0 | 只用契约设计，不依赖其 CLI 渲染 |
| GSAP | 免费可商用，非 OSI 许可 | 通过 npm 安装 |
| Remotion | 大公司需商业授权 | 不使用 |
| Natural Earth | 公有领域 | — |
| OpenStreetMap | ODbL | 必须署名 |
| bge-m3 / bge-reranker | MIT | 本机可用 |
| Whisper | MIT | — |
| 导入的资料和素材 | 各自不同 | 逐条记录许可与署名，输出时生成清单 |
