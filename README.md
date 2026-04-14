# Content Studio

社交媒体内容全链路 AI Skill —— 从视频采集、处理到公众号创作与发布，一句话搞定。

兼容 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 和 [OpenClaw](https://github.com/anthropics/openclaw) 的 skill 格式。

## 它能做什么

Content Studio 整合了三个核心能力，覆盖内容运营的完整链路：

```
社交媒体 URL
  → Module 1: 内容采集（下载视频/图文/元数据）
  → Module 2: 视频处理（AI去字幕、去水印、视频翻译）
  → Module 3: 内容创作（公众号选题 → 写作 → SEO → 配图 → 排版推送）
```

### 三大模块

| 模块 | 来源 | 能力 |
|------|------|------|
| **内容采集** | xiazai | 支持 Bilibili、YouTube、TikTok、抖音、小红书、快手、X/Twitter |
| **视频处理** | qushuiying | AI 去硬字幕、AI 视频翻译配音、本地 ffmpeg 去水印 |
| **内容创作** | wewrite | 热点抓取、选题、框架、写作、SEO、AI 配图、微信排版推送 |

---

## 核心能力一览

### Module 1: 内容采集
- 支持 7 大主流社交平台 URL 解析
- 自动提取视频、标题、描述、标签、封面图

### Module 2: 视频处理
- **AI 去字幕**：OCR 检测 + AI Inpainting，去除硬字幕
- **视频翻译**：AI 声音克隆 + 唇形同步 + 字幕翻译
- **本地去水印**：ffmpeg delogo，支持多平台预设区域

### Module 3: 内容创作（WeWrite）
- 热点抓取：微博 + 头条 + 百度实时热搜
- SEO 评分：百度 + 360 搜索量化评分
- 选题生成：10 选题 × 多维度评分 + 历史去重
- 素材采集：WebSearch 真实数据/引述/案例
- 框架生成：7 套写作骨架（痛点/故事/清单/对比/热点解读/纯观点/复盘）
- 内容增强：角度发现 / 密度强化 / 细节锚定 / 真实体感
- 文章写作：真实信息锚定 + 风格注入 + 编辑锚点
- SEO 优化：标题策略 / 摘要 / 关键词 / 标签
- 视觉 AI：封面 3 创意 + 内文 3-6 配图
- 排版发布：16+ 主题 + 微信兼容修复 + 暗黑模式
- 范文风格库：从你的文章提取风格指纹，写作时注入
- 风格飞轮：学习你的修改，越用越像你

---

## 快速开始

### 1. 下载一个视频
```
下载这个视频：https://www.bilibili.com/video/BV1xx...
```

### 2. 去除视频字幕
```
把这个视频的字幕去掉：/path/to/video.mp4
```

### 3. 写公众号文章
```
写一篇公众号文章
```

### 4. 完整链路
```
下载这个视频，然后写篇公众号文章分析一下
```

---

## 写作人格

像选排版主题一样选写作风格。在 `style.yaml` 里一行配置：

```yaml
writing_persona: "midnight-friend"
```

| 人格 | 适合 | 风格特点 |
|------|------|---------|
| `midnight-friend` | 个人号/自媒体 | 极度口语化、高自我怀疑、每段第一人称 |
| `warm-editor` | 生活/文化/情感 | 温暖叙事、故事嵌套数据、柔和情绪弧 |
| `industry-observer` | 行业媒体/分析 | 中性分析、数据先行、稳中带刺 |

---

## 安装依赖

首次使用前，确保 Python 依赖已安装：

```bash
pip install -r requirements.txt
```

### Windows
- 额外需要安装 ffmpeg 并加入 PATH（视频处理模块使用）
- 下载地址：https://ffmpeg.org/download.html

### macOS
```bash
brew install ffmpeg
pip install -r requirements.txt
```

### Linux
```bash
sudo apt install ffmpeg
pip install -r requirements.txt
```

---

## 配置说明

### 首次使用 WeWrite 内容创作模块

运行后会引导你创建 `config.yaml` 和 `style.yaml`：

- `config.yaml`：微信公众号 AppID/Secret、图片生成 API Key
- `style.yaml`：你的公众号名称、领域、语气、排版主题等

如果不想立即推送到微信，可以跳过配置，直接生成本地 markdown 和 HTML 预览。

### 目录结构

```
content-studio/
├── SKILL.md              # Skill 定义（路由 + 工作流）
├── README.md             # 本文件
├── requirements.txt      # Python 依赖
├── config.example.yaml   # 配置模板
├── style.example.yaml    # 风格模板
├── output/               # 生成的文章
├── references/           # 写作参考文档
│   ├── frameworks.md
│   ├── writing-guide.md
│   ├── content-enhance.md
│   ├── visual-prompts.md
│   └── ...
├── personas/             # 写作人格定义
├── scripts/              # 辅助脚本
│   ├── fetch_hotspots.py
│   ├── seo_keywords.py
│   ├── humanness_score.py
│   ├── extract_exemplar.py
│   └── ...
└── toolkit/              # 排版发布工具
    └── cli.py
```

---

## 更新日志

本 skill 由以下三个 skill 合并而成：
- **xiazai**（社交媒体内容采集）
- **qushuiying**（AI 去字幕/去水印）
- **wewrite**（公众号内容全流程创作）

合并后统一了内容创作的全链路工作流，避免在多个 skill 之间切换。
