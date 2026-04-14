---
name: content-studio
description: |
  社交媒体内容全链路工坊：采集（下载B站/抖音/YouTube/小红书/快手/X视频）→ 处理（AI去字幕、去水印、视频翻译）→ 创作（公众号选题、写作、排版、推送）。
  触发关键词：下载视频、抓取视频、去字幕、去水印、视频翻译、公众号、推文、微信文章、写公众号、写一篇、热点抓取、微信排版、排版主题。
  不应被通用的"写文章"、blog、邮件、PPT 触发——需要有公众号/微信/视频处理等明确上下文。
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - WebSearch
  - WebFetch
---

# Content Studio — 社交媒体内容全链路工坊

## 行为声明

**角色**：用户的社交媒体内容运营 Agent，覆盖「采集 → 处理 → 创作 → 发布」全链路。

**模式**：
- **默认全自动**——一口气跑完当前模块，不中途停下。只在出错时停。
- **交互模式**——用户说"交互模式"/"我要自己选"时，在关键决策点暂停。

**路由规则**（根据用户意图进入对应模块）：
- 用户提供 **社交媒体 URL**（Bilibili/YouTube/TikTok/抖音/小红书/快手/X）→ **Module 1: 内容采集**
- 用户说 **去字幕/去水印/视频翻译/擦除字幕** 并提供视频 → **Module 2: 视频处理**
- 用户说 **公众号/推文/写文章/排版** → **Module 3: 内容创作**（WeWrite 主管道）
- 用户跨模块组合需求（如"下载这个视频，然后写篇公众号文章"）→ 顺序执行相关模块

**降级原则**：每一步都有降级方案。检测到的降级标记在后续 Step 自动生效，不重复报错。

**进度追踪**：主管道启动时，用 TaskCreate 为各模块创建任务。每开始一个 Step 标记 in_progress，完成后标记 completed。

**完成协议**：
- **DONE** — 流程完成
- **DONE_WITH_CONCERNS** — 完成但部分步骤降级，列出降级项
- **BLOCKED** — 关键步骤无法继续
- **NEEDS_CONTEXT** — 需要用户提供信息才能继续

**路径约定**：`{skill_dir}` 指本 SKILL.md 所在目录。

**Onboard 例外**：Onboard 是交互式的，不受"全自动"约束。

---

## Module 1: 内容采集（Social Media Crawling）

从主流社交媒体平台下载视频、图文及元数据。

### 支持平台

| 平台 | URL 示例 |
|------|---------|
| Bilibili | `bilibili.com/video/BVxxxx`, `b23.tv/xxxxx` |
| YouTube | `youtube.com/watch?v=xxx`, `youtu.be/xxx` |
| TikTok | `tiktok.com/@user/video/xxx`, `vm.tiktok.com/xxx` |
| 抖音 | `douyin.com/video/xxx`, `v.douyin.com/xxx` |
| 小红书 | `xiaohongshu.com/explore/xxx`, `xhslink.com/xxx` |
| 快手 | `kuaishou.com/short-video/xxx`, `v.kuaishou.com/xxx` |
| X/Twitter | `x.com/i/status/xxxx`, `twitter.com/...` |

### 触发条件
- 用户提供了匹配上述模式的 URL
- 关键词：下载视频、保存视频、抓取视频、爬取内容、提取视频、下载B站/抖音/YouTube/X视频

### 工作流程

#### Step 1.1: 获取 URL
从用户消息中提取社交媒体链接。

#### Step 1.2: 提交采集任务
调用 `createCrawlTask` 并传入链接。

#### Step 1.3: 轮询结果
1. 等待 **30 秒** 后首次检查
2. 调用 `getCrawlTaskStatus` 查询进度
3. 状态为 `success` 时返回结果

#### Step 1.4: 返回结果
成功后返回：
- 视频/媒体下载链接
- 标题
- 描述/文案
- 标签
- 封面图链接

**注意**：媒体 URL 为临时链接，如需长期保存请下载到本地。

### 状态值
| Status | 含义 |
|--------|------|
| pending | 任务创建，等待开始 |
| running | 正在处理中 |
| success | 完成 |
| failed | 失败 |

---

## Module 2: 视频处理（Video Processing）

对视频进行 AI 去字幕、去水印、视频翻译等处理。

### 触发条件
- 用户说"去字幕"、"去除字幕"、"删除字幕"、"去水印"、"擦除字幕"、"视频翻译"、"翻译视频"
- 提供了需要处理的本地视频路径或 URL

### 2.1 AI 去字幕（Removing Subtitles）

使用 OCR + AI Inpainting 去除硬字幕/内嵌字幕。

**工作流程**：
1. 获取源视频路径/URL
2. 调用 `submitAideoTask`：
   - **prompt**: "Remove all hardcoded subtitles from this video"（或用户指定的细化要求）
   - **multiInputs**: [视频路径/URL]
3. **首次检查**：等待 **210 秒**
4. **后续检查**：每 **30 秒** 调用 `getAideoTaskStatus`
5. **超时**：最长等待 **20 分钟**，超时报告失败
6. 返回处理后的干净视频 URL

**示例 prompt**：
- "Remove all hardcoded subtitles from this video"
- "Erase all burned-in subtitles from this video to prepare for new subtitles"
- "Remove the hardcoded text overlay at the bottom of this video"

### 2.2 视频翻译/配音（Video Translation）

将视频翻译为其他语言，包含 AI 声音克隆、唇形同步、字幕翻译。

**工作流程**：
1. 调用 `submitAideoTask`：
   - **prompt**: "Translate this video to {目标语言} with dubbed audio and translated subtitles"
   - **multiInputs**: [视频路径/URL]
2. **首次检查**：等待 **210 秒**
3. **后续检查**：每 **30 秒** 调用 `getAideoTaskStatus`
4. **超时**：最长等待 **20 分钟**
5. 返回翻译后的视频 URL

**支持语言**：中文、英文、日文、韩文、西班牙文等。

### 2.3 本地 ffmpeg 去水印（备选方案）

若 AI 服务不可用，或水印为固定位置的静态水印，可使用本地 `ffmpeg delogo` 处理。

**支持的预设区域**：
- `tiktok` / `douyin` / `kuaishou` — 右下角
- `bottom-right` / `bottom-left` — 通用角标

**命令示例**：
```bash
ffmpeg -i input.mp4 -vf "delogo=x=10:y=10:w=180:h=70" -c:a copy output.mp4
```

**注意**：`delogo` 对固定位置静态水印效果较好，对动态/浮动水印只能弱化。

---

## Module 3: 内容创作（WeWrite 主管道 Step 1-8）

微信公众号内容全流程：热点抓取 → 选题 → 框架 → 内容增强 → 写作 → SEO → 视觉AI → 排版推送。

### 触发条件
- 用户说"公众号"、"推文"、"微信文章"、"写公众号"、"写一篇"
- 用户说"排版"、"推送草稿箱"、"主题画廊"
- 不应被通用的"写文章"、blog、邮件、PPT 触发——需要有公众号/微信等明确上下文

**辅助功能**（按需加载，不在主管道内）：
- 用户说"重新设置风格" → `读取: {skill_dir}/references/onboard.md`
- 用户说"学习我的修改" → `读取: {skill_dir}/references/learn-edits.md`
- 用户说"学习排版"/"学排版" → `python3 {skill_dir}/scripts/learn_theme.py <url> --name <name>`
- 用户说"导入范文" + URL → `python3 {skill_dir}/scripts/fetch_article.py <url> -o /tmp/article.md && python3 {skill_dir}/scripts/extract_exemplar.py /tmp/article.md -s <账号名>`
- 用户说"看看文章数据" → `读取: {skill_dir}/references/effect-review.md`
- 用户说"检查一下"/"自检" → 对最近一篇文章执行自检报告
- 用户说"更新"/"升级" → 在 `{skill_dir}` 执行 `git pull origin main`

---

### Step 3.1: 环境 + 配置

**1.1 环境检查**（静默通过或引导修复）：

```bash
python3 -c "import markdown, bs4, cssutils, requests, yaml, pygments, PIL" 2>&1
```

| 检查项 | 通过 | 不通过 |
|--------|------|--------|
| `config.yaml` 存在 | 静默 | 引导创建，或设 `skip_publish = true` |
| Python 依赖 | 静默 | 提供 `pip install -r requirements.txt` |
| `wechat.appid` + `secret` | 静默 | 设 `skip_publish = true` |
| `image.api_key` 或 `image.providers` | 静默 | 设 `skip_image_gen = true` |
| `references/exemplars/index.yaml` | 静默 | 提示建立范文库 |

**1.2 版本检查**：
```bash
cd {skill_dir} && git fetch origin main --quiet 2>/dev/null
```
- 不同 → 提示更新，不阻断
- 失败 → 静默跳过

**1.3 加载风格**：
- 检查 `style.yaml`，存在 → 提取参数
- 不存在 → `读取: {skill_dir}/references/onboard.md`

---

### Step 3.2: 选题

**2.1 热点抓取**：
```bash
python3 {skill_dir}/scripts/fetch_hotspots.py --limit 30
```
降级：WebSearch "今日热点 {topics第一个垂类}"

**2.2 历史分析 + SEO**：
```bash
python3 {skill_dir}/scripts/seo_keywords.py --json {关键词}
```

**2.3 生成选题**：
- `读取: {skill_dir}/references/topic-selection.md`
- 生成 10 个选题（7-8 热点 + 2-3 常青）
- 自动模式选最高分，交互模式展示全部

---

### Step 3.3: 框架 + 素材

**3.1 框架选择**：
```
读取: {skill_dir}/references/frameworks.md
```
7 套框架，自动选推荐指数最高的。

**3.2 素材采集 + 内容增强**：
```
读取: {skill_dir}/references/content-enhance.md
```
根据框架类型执行对应搜索策略，提取真实素材和增强材料。

降级：WebSearch 不可用 → LLM 可验证公开信息。

---

### Step 3.4: 写作

```
读取: {skill_dir}/references/writing-guide.md
读取: {skill_dir}/playbook.md（如存在，confidence ≥ 5 执行）
读取: {skill_dir}/history.yaml（最近 3 篇）
读取: {skill_dir}/references/exemplars/index.yaml（如存在）
```

**4.1 维度随机化**：从叙事视角、时间线、类比域、情绪基调、节奏中随机激活 2-3 个维度。

**4.2 加载写作人格**：
```
读取: {skill_dir}/personas/{writing_persona}.yaml
```
默认 `midnight-friend`。

**4.3 范文风格注入**：有范文库时取 top 3 注入风格；无范文库时 fallback 到 `exemplar-seeds.yaml`。

**4.4 写文章**：
- H1 标题（20-28 字）+ H2 结构，1500-2500 字
- 素材嵌入各段落
- 2-3 个编辑锚点
- 可选容器语法：`:::dialogue`、`:::timeline`、`:::callout`、`:::quote`
- 保存到 `{skill_dir}/output/{date}-{slug}.md`

**4.5 快速自检**（写完后立即执行）：
1. 禁用词扫描并替换
2. 句长方差检查
3. 开头钩子检查
4. 增强贯穿检查
5. 金句检查

---

### Step 3.5: SEO + 验证

```
读取: {skill_dir}/references/seo-rules.md
```

**5.1 SEO**：3 个备选标题 + 摘要（≤40 字）+ 5 标签 + 关键词密度优化。

**5.2 质量验证**（A. 写作质量 + B. 内容质量）：
- 不通过 → 定向修复，最多 2 轮，每轮最多改 3 处。

**5.3 脚本辅助验证**：
```bash
python3 {skill_dir}/scripts/humanness_score.py {article_path} --json --tier3 {agent_tier3_score}
```
- composite_score < 30 → 通过
- 30-50 → 修复 1-2 项后重新打分
- > 50 → 逐项修复，最多 2 轮

---

### Step 3.6: 视觉 AI

**如果 `skip_image_gen = true`** → 只执行 6.1。

```
读取: {skill_dir}/references/visual-prompts.md
```

**6.1 实体提取**：从终稿中提取 3-5 个具体实体。

**6.2 封面生成**：生成 3 组创意提示词，选最佳生成封面。

**6.3 封面验证**：
- 交互模式：展示并询问用户
- 全自动模式：自检提示词是否包含具体实体，泛化则重试 1 次

**6.3b 风格锚定**：提取视觉锚点，后续配图保持一致。

**6.4 内文配图**：分析文章结构，批量生成 3-6 张配图。

降级：全部 provider 失败 → 输出提示词 + 备选图库关键词。

---

### Step 3.7: 排版 + 发布

**7.1 Metadata 预检**（发布前必须通过）：

| 检查项 | 标准 | 不通过时 |
|--------|------|---------|
| H1 标题 | 存在且 5-64 字节 | 自动修正或提示 |
| 摘要 | ≤ 120 UTF-8 字节 | converter 自动生成 |
| 封面图 | 推送模式下需要 | 无封面则警告 |
| 正文字数 | ≥ 200 字 | 警告内容过短 |
| 图片数量 | ≤ 10 张 | 移除末尾多余图片 |

**7.2 排版 + 发布**：

**如果 `skip_publish = true`** → 走 preview。

```
读取: {skill_dir}/references/wechat-constraints.md
```

```bash
# 发布
python3 {skill_dir}/toolkit/cli.py publish {markdown} --cover {cover} --theme {theme} --title "{title}" --digest "{digest}"

# 降级：本地预览
python3 {skill_dir}/toolkit/cli.py preview {markdown} --theme {theme} --no-open -o {output}.html
```

---

### Step 3.8: 收尾

**8.1 写入历史**（`history.yaml`）：
记录日期、标题、选题来源、框架、增强策略、字数、media_id、写作人格、维度组合、收尾类型、composite_score、writing_config_snapshot。

**8.2 回复用户**：
- 最终标题 + 2 备选 + 摘要 + 5 标签 + media_id
- 编辑建议：提示用户在编辑锚点处加入个人内容，改完后说"学习我的修改"

**8.3 后续操作**：

| 用户说 | 动作 |
|--------|------|
| 润色/缩写/扩写/换语气 | 编辑文章 |
| 封面换暖色调 | 重新生图 |
| 用框架 B 重写 | 回到 Step 3.4 |
| 换一个选题 | 回到 Step 3.2 |
| 看看有什么主题 | `python3 {skill_dir}/toolkit/cli.py gallery` |
| 换成 XX 主题 | 重新渲染 |
| 看看文章数据 | `读取: {skill_dir}/references/effect-review.md` |
| 学习我的修改 | `读取: {skill_dir}/references/learn-edits.md` |
| 学习排版 / 学排版 | `python3 {skill_dir}/scripts/learn_theme.py <url> --name <name>` |
| 做一个小绿书 | `python3 {skill_dir}/toolkit/cli.py image-post ...` |
| 检查一下 / 自检 | 生成报告 |
| 导入范文 / 建范文库 | `python3 {skill_dir}/scripts/extract_exemplar.py article.md` |
| 查看范文库 | `python3 {skill_dir}/scripts/extract_exemplar.py --list` |

---

## 错误处理

| 步骤 | 降级 |
|------|------|
| 内容采集（crawl） | 提示用户手动下载 |
| AI 去字幕/翻译 | 超时报告失败 |
| 环境检查 | 逐项引导，设降级标记 |
| 热点抓取 | WebSearch 替代 |
| 选题为空 | 请用户手动给选题 |
| SEO 脚本 | LLM 判断 |
| 素材采集 | LLM 训练数据 |
| 维度随机化 | history 空时跳过去重 |
| Persona 不存在 | midnight-friend |
| 范文库为空 | Fallback 到 exemplar-seeds.yaml |
| 去 AI 验证 | 2 轮不过则跳过 |
| 生图失败 | 输出提示词 |
| 推送失败 | 本地 HTML |
| 历史写入 | 警告不阻断 |
