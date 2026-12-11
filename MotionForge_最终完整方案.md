# MotionForge 本地 AI 交互式视频制作平台 · 最终完整方案（定稿）

日期：2026-12-11
工作目录：`F:\videogen`

---

## 一、目标与核心定位

**定位：以 MotionForge 的场景契约和确定性渲染内核为执行层，构建一套本机运行的、AI 辅助的交互式 2D/3D 视频制作系统，配套轻量化全局知识库与可控素材库。**

- **三档灵活工作模式**：支持 ≤1 分钟自动出片、成熟模板长视频半自动推进、以及几分钟到 15 分钟以上的逐镜全交互制作，且制作中途可随时切换模式。
- **全要素自由混合**：2D 动效、Three.js 3D、静态图片、无声视频片段不仅可作为独立镜头，还能在任意镜头内任意时间点叠加画中画与动画。
- **同源可控**：前端可视化编辑、AI 对话、外部 MCP 客户端（如 Claude Code）读写同一份 PostgreSQL 工程状态。
- **本机轻量算力优先**：砍掉本地重型 VLM 与视频素材自动转写，文本检索用 CPU 轻量多语言模型，把本机物理显卡和内存留给宿主机 Playwright 3D 渲染与 FFmpeg 合成。

---

## 二、最终技术决策总表

| 决策项 | 最终确定方案 |
| :--- | :--- |
| **部署架构** | **PostgreSQL 跑在 Docker Compose；FastAPI + React + Node Render Worker + Playwright + FFmpeg 全部直接跑在宿主机本机**（确保 Chromium 命中物理 GPU，不掉回 SwiftShader 软渲染） |
| **数据库与检索** | PostgreSQL 16 + `pgvector`（固定 **`VECTOR(384)`** 建 HNSW 索引）+ Python `jieba` 两端同源分词 + `'simple'` 全文索引 |
| **本地 AI 模型** | 文本向量：**`intfloat/multilingual-e5-small`**（~470MB CPU，384 维）；配音对齐按需跑 **`faster-whisper small/base`**；**砍掉本地 VLM、视频素材转写和 `bge-reranker`** |
| **工作模式** | **`auto / semi_auto / interactive` 三档门控策略**（1 分钟仅作默认分流，同一项目做到一半可随时热切换） |
| **画幅策略** | 主力默认 **`9:16`**（设计坐标系 `1080×1920`，`720×1280` 等整体缩放）；开放 `9:16 / 16:9 / 1:1` 工程选择，模板声明 **`supported_ratios`** |
| **编辑与叠层** | **四维参数体系**（模板内容 + 通用变换 + 暴露物体/相机/动画/文字接口 + 代码层） + **镜头内多叠层 `shot_assets`** |
| **预览机制** | **双 iframe 乒乓预加载 + React 媒体覆盖层**（单镜精调仅占 2 个 WebGL 上下文）+ **低画质缓存段直放**（整片流畅回放） |
| **渲染与预缓存** | 改写 `render.mjs` 派发 `hf-seek`；**默认标准档用 `JPEG q90`，无损 `PNG` 仅作高质量档开关**；确认镜头自动触发**低优后台预渲染**；分镜可选帧率，合并前 FFmpeg 统一对齐输出帧率；**不使用 Remotion** |
| **缓存体系** | **全局跨项目缓存池 `render_cache`（LRU 磁盘回收 + 4 条保护规则）** + **单次任务明细 `render_chunks`** |

---

## 三、总体架构

```text
┌─ React 前端（本机浏览器）──────────────────────────────────────────────────────┐
│ 项目 │ 资料库(RAG) │ 素材抽屉 │ 剧本编辑器 │ 分镜 │ 8类参数面板 │ 7轨时间轴 │ 预览/QA │
├────────────────────────────── REST + SSE ──────────────────────────────────────┤
│ FastAPI 核心服务（宿主机运行）                                                  │
│  Workflow Engine   三档门控策略状态机（auto / semi_auto / interactive 可热切）    │
│  Tool Layer        唯一工具定义（JSON Schema + 校验 + 锁定 + 版本快照）           │
│  Agent & Skills    LLM 编排 + 热加载 SKILL.md 分阶段规范                        │
│  Knowledge & Asset 文档解析 + e5-small(384维) + jieba + 缩略图/代理 + 畸变校验    │
│  Audio & Timing    TTS/录音 + 按需 Whisper 对齐 + 旁白驱动时长 + 7 轨计算         │
│  Render Scheduler  双路分流 + 确认即低优预热 + 全局缓存池查重 + 断点续传          │
│  QA Engine         DOM 溢出/安全区/畸变/响度纯程序检测 + Contact Sheet 视觉复检  │
├─ MCP Server（薄转接层，复用 Tool Layer）────────────────────────────────────────┤
├─ 本机轻量模型（CPU 按需加载）───────────────────────────────────────────────────┤
│  multilingual-e5-small (384d) │ faster-whisper small/base (按需) │ 可选 OCR     │
├─ Scene Engine & Render Worker（宿主机运行，直连物理 GPU）────────────────────────┤
│  MotionForge 契约 + mf-three 相机接口 + 模板库 │ Playwright (hf-seek) │ FFmpeg  │
└────────────────────────────────────────────────────────────────────────────────┘
         Docker: PostgreSQL 16 (pgvector + simple)        宿主机本地哈希文件存储
```

---

## 四、三档门控工作流与后台预缓存机制

### 1. `auto / semi_auto / interactive` 三档随时可切

工作模式不写死为互不相通的两套管线，而是作为后端状态机的**门控策略（Gate Policy）**，1 分钟仅作默认分流，同一项目制作到一半也可随时热切换：

| 模式 | 默认适用 | 流程与门控行为 | 出片/确认后联动 |
| :--- | :--- | :--- | :--- |
| **`auto`（全自动）** | ≤ 1 分钟短视频（30 秒也可改用交互） | **专属快速路径**：`Brief → Hook & Script → Voice & Timing → Scenes`（AI 内部直接完成分镜映射与场景生成，**跳过人工分镜确认门**）→ 整片一次性渲染 → MP4 | **底层依然落库标准 `chapters / shots / shot_assets`**。出片后用户若提“第 3 秒数字换颜色”或点某镜修改，**直接无缝切入单镜微调，改完只重渲该分段再合成**，无需整片重来 |
| **`semi_auto`（半自动）** | 使用成熟模板的长视频 | AI 一次跑完多章剧本与成熟模板配镜，**仅在关键检查点或用户指定章节停下抽检确认**，大幅减少 15 分钟长片逐镜点击确认成本 | 抽检通过的章节自动触发底层镜头确认与预缓存 |
| **`interactive`（全交互）** | > 1 分钟长视频 | 逐章、逐镜生成、浏览器实时预览、人工/AI 协同修改、逐个确认保存，全部完成后统一渲染与 FFmpeg 合成 | 可在同一个项目里与前两档混用（如前 5 分钟 `auto`、中间重点 3 分钟 `interactive` 精修、结尾 `semi_auto` 收尾） |

### 2. 创作期“确认即静默预渲染”与资源避让

在交互创作过程中，兼顾“不打断浏览器预览”和“缩短最终合成等待时间”：

- **触发时机**：长视频在浏览器中预览完镜头 $N$ 并点击**“确认”**时，后端自动往 `jobs` 队列投递一条 **`priority = low`（`prewarm`）预渲染任务**，趁用户在创作镜头 $N+1$ 的空闲时间，将镜头 $N$ 静默渲染进全局 `render_cache`。
- **资源避让规则**：当检测到前端处于活跃预览播放、拖拽时间轴或刚触发参数重载（如通过前端心跳/交互状态标志）时，**低优预渲染 Worker 自动暂停或限核让路**，绝不与前端 WebGL 预览抢 CPU/GPU 造成卡顿；等所有镜头完成点击“最终输出”时，已确认镜头直接命中 `render_cache`，只需补齐剩余片段及 FFmpeg 转场、混音与封装。

---

## 五、剧本编辑器、8 类可视化编辑与镜头内叠层

### 1. 完整剧本编辑器与分镜管理

- **长文本与章节控制**：支持长文本与章节增删改、重排、AI 对话指定 `chapter_id` 或选中段落局部改写；支持 `chapters.locked` 锁定章节（后端 `Tool Layer` 硬拦截 AI 误改）。
- **单章独立版本回退**：新增 **`chapter_versions`** 表，支持单章保存与回退，避免整本回退误伤已锁定章节。
- **外部剧本导入与缺失提示**：支持粘贴文本及 `.txt / .md / .docx` 上传，两阶段 LLM 解析为 `Script → Chapters → Narration`（自带分镜时一并解析进 `storyboard_shots`）。结构校验结果写入 **`chapters.diagnostics JSONB`**（如 `missing_narration`、`missing_visual_hint`、`no_chapter_heading`），前端亮起黄色提示条，支持一键 AI 补全或人工补充后清除。
- **独立镜头管理**：`chapters` → `storyboard_shots` → `shots` 三级结构，支持分章生成分镜、镜头独立增删重排、独立锁定与 `shot_versions` 回退。

### 2. 前端 8 类参数可视化编辑与 AI 同源控制

在“模板参数 + 通用变换 + 代码层”之上，按 8 类参数补齐源码接口约定（前端滑块/表单与 AI Tool Call 操作同一份 JSON）：

| 参数类别 | 落地实现规则 | 刷新与交互 |
| :--- | :--- | :--- |
| **场景 / 素材 / 时间** | `set_template` 切换模板时**自动保留公共字段**（标题、旁白、数据、时长）；支持 `supported_ratios` | 换模板重载，保留上下文 |
| **物体（位置/大小/颜色/旋转）** | 在 4 个新建万能模板与改造后的旧模板中显式约定 `obj_x, obj_y, obj_scale, obj_rotation, accent_color` 参数组 | 通用外层即时预览或 `onCommit` 重载 |
| **摄像机（位置/角度/视野/运动）** | 在 **`mf-three.js`** 统一暴露标准相机接口：`cam_pos, cam_lookat, fov, cam_motion` | 前端滑块直调视角 |
| **动画（起止/速度/方向/效果）** | 统一暴露 `anim_start, anim_speed, anim_direction, anim_style`（如 AI“速度减半”即改 `anim_speed: 0.5`） | `onCommit` 重载生效 |
| **文字与字幕（内容/字体/颜色/位置/大小）** | 区分“场景内文字参数”与“旁白字幕样式 `captions.style`”（如“字幕放底部”即改镜头或全局 `y_offset / font / size / color`） | 字幕层 CSS 实时生效 |
| **输出参数** | 镜头级 `fps` 与工程级 `render_spec` | 触发对应分段缓存重算 |

- **Schema 升级与万能容器模板**：将 16 个内置模板升级为完整 JSON Schema（补全 `items / properties / minimum / maximum / format` 与 UI 提示字段），校验迁入 Python 后端；优先交付 **4 个万能容器模板**：`media-overlay-card`、`split-comparison`、`infographic-timeline`、`map-callout-3d`。

### 3. 镜头内图片/视频素材自由插入（叠层合成机制）

- **底层场景与素材叠层分离**：每个镜头在主场景之上可挂载多层 `shot_assets`（`track_type = image_overlay | video_overlay`），完整记录：`start_offset, end_offset, x, y, scale, crop(x,y,w,h), opacity, animation(fade_in/out, pan, zoom)`。同一素材可跨镜头重复引用，制作中途随时增删替换。
- **预览与离线统一合成**：
  - **前端预览**：在 iframe 上方叠一层轻量 React/CSS 媒体覆盖层，随播放头时间实时呈现图片/视频片段的裁切、缩放、位移与淡入淡出。
  - **离线渲染**：先由 Playwright 渲出无声 2D/3D 底层并写入全局 `render_cache`（调整右上角插图不破坏底层 3D 缓存），再由 **FFmpeg 用 `overlay + crop + scale + fade` 滤镜按时间码精确叠层**，完全规避 HTML 禁止 `<video>` 的契约限制。

---

## 六、轻量全局知识库（RAG）与可控素材库

- **全局文字资料 RAG（事实来源）**：
  - 支持 PDF（文本+页码，扫描件可选轻量 CPU OCR）、网页快照、Word、Markdown/TXT，支持集合、标签、发布日期与导入日期过滤。
  - **向量模型**：**`intfloat/multilingual-e5-small`**（~470MB CPU，384 维），建表固定 **`VECTOR(384)`** 建 HNSW 索引；入库加 **`"passage: "`** 前缀，查询加 **`"query: "`** 前缀。
  - **两端同源 `jieba` 检索**：入库 `jieba.cut_for_search` + `to_tsvector('simple', ...)`；查询 `jieba.cut`（精确模式）+ `plainto_tsquery('simple', ...)`；通过 **RRF 融合排序** 返回带原件、页码、原文的 `citations`。
- **可控无声素材库（视觉呈现）**：
  - 视频素材入库不跑 Whisper 转写、不跑本地 VLM；仅用 FFmpeg 抽首帧缩略图与轻量预览代理，记录目录、标签、备注、宽高（用于后续畸变检查）及版权署名信息（OpenStreetMap 等自动进入署名清单）。
  - 前端提供**可视化素材抽屉**（目录/标签筛选 + 备注检索 + 缩略图墙 + 视频悬停预览）。预留 `embedding VECTOR` 字段，后续素材破千时再按需加装纯 CPU 可算的 `Chinese-CLIP/SigLIP` 以文搜图。

---

## 七、Agent、统一 Tool Layer、MCP 与 Skills

- **唯一 Tool Layer**：一份 JSON Schema 工具定义同时服务**前端、内部 Agent、薄 MCP Server**（覆盖资料、剧本、分镜、8 类场景参数、叠层素材、音频、模式切换、渲染与预缓存、QA），校验、锁定拦截、版本快照只写一遍。
- **热加载 Skills**：专业创作策略与 QA 标准保留为 `skills/*/SKILL.md`，内部 Agent 与通过 MCP 接入的 Claude Code / Desktop 共用同一份 Skill 规范。

---

## 八、7 轨长时间轴、预览器与语音字幕

### 1. 固定 7 条时间轴轨道

前后端统一按以下 7 轨组织，支持单轨/单片段独立预览、局部重渲与断点续作：
1. **镜头主轨**：镜头时长与转场。
2. **2D/3D 场景轨**：模板/自由场景绑定。
3. **图片素材轨**：独立图片镜头或跨镜头任意时间点插入的图片叠层。
4. **视频素材轨**：独立视频片段或画中画视频叠层。
5. **旁白与音频轨**：TTS / 用户录音波形与起止时间。
6. **字幕轨**：词级/句级时间码块与 `captions.style` 样式。
7. **背景音乐与音效轨**：BGM + SFX 及音量包络（自动 Ducking 避让旁白）。

### 2. 预览与语音同步

- **单镜精调（双 iframe 乒乓预加载 + React 叠层）**：最多同时挂载 2 个 iframe（当前镜头 + 剩余 2–3 秒提前加载好的下个镜头，切换时销毁旧镜释放 WebGL），配 `seekVersion` 防阻塞锁与 **Audio `currentTime` 主时钟**。
- **整片回放**：直接流式播放已生成的低画质缓存段，保证 15 分钟长时间轴拖动流畅。
- **旁白驱动时长与对齐**：默认由音频实测时长驱动 `shot.duration`（可锁定覆盖）；成片旁白确定后按需在 CPU 跑轻量 **`faster-whisper small/base`**（或复用 TTS 时间戳）对齐字幕。

---

## 九、双路分流渲染、全可选输出参数与全局缓存池

### 1. 全可选输出参数与混帧率拼接规则

- **开放参数（`render_spec` 与前端面板）**：
  - 比例：`9:16`（默认）/ `16:9` / `1:1`
  - 分辨率：`480p` / `720p`（默认 `720×1280`）/ `1080p`
  - 帧率：`10` / `15`（默认）/ `24` / `30` / `60 FPS`（支持镜头单独覆盖 `shots.fps`）
  - 编码与容器：`H.264`（默认）/ `H.265 (HEVC)` / `VP9`；`MP4`（默认）/ `MOV`
  - 音频：`AAC` 采样率（`44.1kHz` / `48kHz`）、码率（`128k` / `192k` / `320k`）
  - 质量档：快速预览（`JPEG q85-90`）/ 标准输出（`JPEG q90`）/ 高质量（`PNG` 无损管道）
- **混帧率安全合并**：允许 2D PPT 镜头 `12/15fps`、3D 镜头 `24fps` 分别渲染以节省耗时并缓存；**最终合并为单个 MP4 时，FFmpeg 必须在拼接前统一用 `fps={output_fps}` 滤镜重采样对齐并统一编码参数**，严禁不同帧率直接流拼接。

### 2. 宿主机 Worker、分流管线与防 OOM

- **双路分流**：2D/3D 底层走宿主机 Playwright（`hf-seek` + `waitUntil`）；纯图片（Ken Burns）/ 无声视频走 FFmpeg；HTML 文字/图形叠无声视频时，文字层单独渲透明视频再由 FFmpeg `overlay`；镜头内插图/画中画在 FFmpeg 阶段按 `shot_assets` 叠到无声底层之上。
- **防 OOM 保险丝**：5–10 秒分段渲染；同镜头内复用 Page 提速，但 **Worker 每连续渲染满 30 个分段或单镜头结束，强制销毁并重启 Browser/Page**。

### 3. 全局缓存池 `render_cache` 与 4 条保护规则

将**全局内容寻址缓存池**与**单次任务明细**拆开，支持跨镜头/跨项目复用：
1. **`cache_key` 含代码哈希与分段区间**：`sha256(template_hash + params + transform + assets + spec + start_sec + end_sec)`，修复模板代码后旧缓存自动失效。
2. **幽灵记录校验**：查到 `render_cache` 后校验磁盘文件真实存在且非空，再更新 `last_used`、`hit_count += 1` 标为 `cache_hit`；若文件丢失则清脏记录重渲。
3. **原子入池**：Worker 先写 `tmp/`，完整收尾后原子 `rename` 到 `cache/renders/{前2位}/{cache_key}.mp4` 再 `UPSERT` 入库。
4. **LRU 活跃保护清理**：超过磁盘上限（如 50GB 清理至 40GB）按 `last_used ASC` 淘汰，但**排除 `pending / running` 任务及近期合成引用的 `cache_key`**，且先删文件成功后再删数据库行。

---

## 十、8 项 AI 质量检查与纠错体系（无本地 VLM 方案）

| 检查项 | 落地执行方式 |
| :--- | :--- |
| **1. 文字溢出 / 2. 字幕安全区** | **Playwright DOM 边界脚本**（0 额外模型成本），自动检测文字超出容器或落入底部字幕安全区 |
| **3. 图片变形 / 拉伸 / 裁切错误** | **后端几何比例校验**：比对素材 `naturalWidth/naturalHeight` 与容器 `crop/scale` 目标宽高比，畸变超阈值告警 |
| **4. 动画跳变 / 时间越界** | **时间轴规则校验**：核对素材 `end_offset ≤ shot.duration` 及转场区间合法性 |
| **5. 旁白字幕同步 / 6. 音频响度** | 核对 `captions` 时间差 + **FFmpeg `ebur128`** 响度检测与标准化 |
| **7. 物体重叠与元素缺失 / 8. 分镜一致与风格统一** | 为每个镜头生成首/中/尾抽帧 **Contact Sheet 拼图**：前端 QA 面板供人工快速审片，并支持**按需将少量拼图发给外部多模态大模型 API 复检**（极省费用且免本地 VLM） |

所有问题写入 `qa_results`，附带“跳转镜头参数”或“AI 一键修复”闭环，修完仅重检并局部重渲受影响分段。

---

## 十一、完整 PostgreSQL 数据模型

```sql
-- 1. 工程、剧本与章节级诊断/版本
projects           (id, name, mode, aspect_ratio, render_spec JSONB, workflow_state JSONB, created_at)
                   -- mode: auto | semi_auto | interactive（随时可切换）
briefs             (id, project_id, content JSONB)
scripts            (id, project_id, version, source, status, created_at)
chapters           (id, script_id, order_index, title, narration, locked, status, diagnostics JSONB)
chapter_versions   (id, chapter_id, version, title, narration, note, created_at)
workflow_events    (id, project_id, stage, action, actor, payload JSONB, created_at)

-- 2. 分镜、镜头与版本
storyboard_shots   (id, chapter_id, order_index, visual_description, visual_type,
                    camera, animation, captions, duration_hint)
shots              (id, storyboard_shot_id, render_route, template_id, params JSONB,
                    transform JSONB, scene_path, scene_hash, duration, fps, status, locked)
shot_versions      (id, shot_id, version, params JSONB, transform JSONB, scene_hash, note, created_at)

-- 3. 音频、字幕与 7 轨时间轴
audio_tracks       (id, project_id, kind, asset_id, start_sec, gain, ducking_enabled)
narration_segments (id, chapter_id, shot_id, audio_asset_id, text, start_sec, end_sec, word_timings JSONB)
captions           (id, project_id, start_sec, end_sec, text, style JSONB)
timeline_items     (id, project_id, track, ref_type, ref_id, start_sec, duration_sec, transition JSONB)

-- 4. 全局知识库与无声素材库（含镜头内叠层定位/动画参数）
collections        (id, name, description, tags TEXT[])
sources            (id, kind, uri, file_hash, title, published_at, imported_at,
                    language, reliability, license, attribution)
source_chunks      (id, source_id, kind, content, page, tsv TSVECTOR,
                    embedding VECTOR(384), meta JSONB)
assets             (id, source_id, kind, path, proxy_path, thumb_path, file_hash,
                    width, height, duration, tags TEXT[], note, license, attribution,
                    embedding VECTOR, meta JSONB)
asset_clips        (id, asset_id, t_start, t_end, note, tags TEXT[], embedding VECTOR)
citations          (id, ref_type, ref_id, chunk_id, note)
shot_assets        (id, shot_id, asset_id, clip_id, track_type, start_offset, end_offset,
                    x, y, scale, crop JSONB, opacity, animation JSONB)

-- 5. 任务调度（含预渲染优先级）、全局缓存池与单次执行明细
jobs               (id, project_id, kind, priority, spec JSONB, status, progress, error, created_at)
                   -- kind: ingest | prewarm | render | qa | embed_rebuild; priority: high | normal | low
render_cache       (cache_key TEXT PRIMARY KEY, path TEXT NOT NULL, file_size BIGINT NOT NULL,
                    template_id TEXT, params_hash TEXT, spec JSONB NOT NULL,
                    hit_count INTEGER DEFAULT 1, created_at TIMESTAMPTZ DEFAULT now(),
                    last_used TIMESTAMPTZ DEFAULT now())
render_chunks      (id UUID PRIMARY KEY, job_id UUID REFERENCES jobs(id) ON DELETE CASCADE,
                    shot_id UUID, chunk_index INTEGER NOT NULL, cache_key TEXT NOT NULL,
                    status TEXT NOT NULL, duration_ms INTEGER)
qa_results         (id, project_id, shot_id, check_name, severity, detail JSONB, resolved)
```

---

## 十二、一次性边调试边完成：连续装配顺序

1. **第 0 步：起手宿主机 GPU 与底座冒烟（半天–1 天）**
   - Docker Compose 起 PostgreSQL 16 + `pgvector` 并跑通全部建表 SQL（含 `VECTOR(384)` HNSW 索引）。
   - 宿主机运行最小 Playwright 脚本打印 WebGL `RENDERER`，确认命中物理显卡。
   - 改写最小 `render_chunk.mjs`（`hf-seek` + `JPEG q90`），用 `globe-arcs-3d` 跑通 5 秒 `720×1280 @ 15fps` 测单帧耗时，并扫描 16 个模板排查非 $f(t)$ 帧累加逻辑与 `supported_ratios`。
2. **第 1 步：点亮轻量全链路闭环**
   - 打通 `multilingual-e5-small` + 两端 `jieba` 混合检索、素材抽屉与 `shot_assets` 叠层预览、剧本编辑器（含 `diagnostics` 与 `chapter_versions`）、统一 `Tool Layer` + 薄 `MCP Server`、三档门控状态机（`auto` 快速路径 + 确认后低优 `prewarm` 预渲染与避让）、双 iframe 乒乓预览 + `mf-three.js` 相机参数、TTS + 轻量 Whisper 字幕对齐、分流渲染 + FFmpeg 叠层混音 + `render_cache` 命中。
3. **第 2 步：以“15 分钟国际局势测试项目”驱动整体加厚**
   - 交付 4 个万能容器模板、升级 16 模板 JSON Schema、完善 7 轨时间轴交互、Worker 30 段防 OOM 重启、LRU 活跃保护清理、混帧率 `fps={output_fps}` 合并、8 项 QA 闭环与最终署名清单导出，直接跑出完整 15 分钟合规 MP4。

---

## 十三、整体验收标准

1. **资料与素材**：大量 PDF/网页/文档入库后中英混合检索带出处；图片/无声视频可在可视化抽屉预览并在任意镜头任意时间点叠层插入、裁切、调位与加动画。
2. **剧本、分镜与模式切换**：支持 AI 生成、长文本/章节编辑、外部剧本导入（缺失项高亮提示）、单章独立回退与锁定；`auto / semi_auto / interactive` 随时热切换，`auto` 出片后可无缝转单镜微调。
3. **同源编辑与预览**：8 类前端参数、AI 对话、Claude Code MCP 操作同一状态；单镜双 iframe + 覆盖层流畅预览，整片缓存分段流畅回放。
4. **长渲染、预缓存与 QA**：确认镜头后后台低优静默预渲染且不卡预览；15 分钟 `720×1280 @ 15fps` 混合视频（支持分镜独立帧率）稳定出片无 OOM；局部修改命中全局 `render_cache`，支持暂停/恢复与 LRU 自动回收；8 项 QA 闭环可用，最终输出含字幕与素材署名清单的 MP4。
