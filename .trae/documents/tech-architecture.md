# 海外社媒代运营自动化工作台 · 技术架构文档

## 1. 架构设计

### 1.1 架构总览

本产品为**纯前端单文件应用**，采用"CDN 引入 + 原生 ES6 模块 + IndexedDB 存储"的极简架构，无需后端服务器，双击 HTML 文件即可运行。

```mermaid
flowchart TD
    "用户浏览器" -->|"双击打开"| "index.html"
    "index.html" --> CDN
    subgraph CDN
        Tailwind["Tailwind CSS (CDN)"]
        Lucide["Lucide Icons (CDN)"]
        SheetJS["SheetJS xlsx.js (CDN)"]
        Compressor["Compressor.js (CDN)"]
        Marked["Marked.js (CDN)"]
        Mermaid["Mermaid.js (CDN)"]
    end
    "index.html" --> LocalStorage
    subgraph "本地存储"
        LS["LocalStorage：设置/配置"]
        IDB["IndexedDB：素材/文案/线索/图片"]
    end
    "index.html" -->|"用户请求"| "AI 模型 API"
    subgraph "AI 模型 API"
        DS["DeepSeek (默认)"]
        Doubao["豆包"]
        Qianwen["通义千问"]
        GPT["GPT-4"]
    end
    "index.html" -->|"用户导出"| "本地文件系统"
    "本地文件系统" --> JSON["JSON 数据备份"]
    "本地文件系统" --> XLSX["Excel 线索表"]
    "本地文件系统" --> ZIP["图片处理 ZIP 包"]
```

### 1.2 页面架构

```mermaid
flowchart LR
    "Layout 布局层" --> "Sidebar 侧边导航"
    "Layout 布局层" --> "Topbar 顶栏（语言/主题切换）"
    "Layout 布局层" --> "Content 内容区"
    "Content 内容区" --> "Dashboard"
    "Content 内容区" --> "Materials 素材库"
    "Content 内容区" --> "Copywriting AI 文案"
    "Content 内容区" --> "ImageProcess 图片处理"
    "Content 内容区" --> "Leads 线索管理"
    "Content 内容区" --> "Settings 设置中心"
```

---

## 2. 技术选型

| 维度 | 选择 | 版本 | 原因 |
|------|------|------|------|
| 形态 | 单 HTML 文件 | - | 双击即用、零安装、跨平台 |
| CSS 框架 | Tailwind CSS（Play CDN） | 3.x | 无需构建、开箱即用 |
| 图标 | Lucide | latest | 风格统一、免费开源 |
| Excel 处理 | SheetJS (xlsx.js) | 0.18+ | 纯前端生成 Excel |
| 图片压缩 | Compressor.js | 1.x | 浏览器端图片压缩裁剪 |
| Markdown 渲染 | Marked.js | 12.x | 渲染 AI 返回的 Markdown |
| Mermaid 渲染 | Mermaid.js | 11.x | 独立 CDN 引入，手动扫描渲染 |
| 加密 | Web Crypto API (AES-GCM) | 原生 | 保护 API Key 本地存储 |
| 存储 | LocalStorage + IndexedDB | 原生 | 分层存储，容量充足 |
| 状态管理 | 原生 Proxy 响应式 | 原生 | 无需 Vue/React，轻量 |
| 路由 | Hash 路由（手写） | 原生 | 简单可靠 |

---

## 3. Mermaid 渲染方案（修复说明）

### 3.1 问题根因

Marked.js 默认把 ` ```mermaid ` 代码块当普通 `<pre><code>` 渲染，不会自动触发 Mermaid。

### 3.2 修复方案

1. 页面加载后引入 Mermaid CDN
2. Marked 渲染配置中，检测到 `mermaid` 语言的代码块时，输出为 `<div class="mermaid">` 而非 `<pre><code>`
3. 页面 ready 后调用 `mermaid.run({ querySelector: '.mermaid' })` 扫描并渲染

```javascript
// Mermaid 集成伪代码
const renderer = new marked.Renderer();
renderer.code = (code, lang) => {
  if (lang === 'mermaid') {
    return `<div class="mermaid">${code}</div>`;
  }
  return `<pre><code>${code}</code></pre>`;
};
marked.setOptions({ renderer });
// 页面渲染完成后
mermaid.run({ querySelector: '.mermaid' });
```

---

## 4. 路由定义

| Hash 路由 | 对应页面 |
|-----------|---------|
| `#/` | Dashboard 首页 |
| `#/materials` | 素材库 |
| `#/materials/import` | 网页导入助手 |
| `#/copywriting` | AI 文案生成 |
| `#/copywriting/history` | 文案历史 |
| `#/image-process` | 图片处理 |
| `#/leads` | 线索管理 |
| `#/leads/report` | 月度报告 |
| `#/settings` | 设置中心 |
| `#/settings/api` | API 配置 |
| `#/settings/theme` | 主题设置 |
| `#/settings/data` | 数据管理 |
| `#/guide` | 新手引导 |

---

## 5. 数据模型

### 5.1 存储分层设计

| 数据类型 | 存储位置 | 容量 | 说明 |
|---------|---------|------|------|
| 设置项（API Key/主题/语言） | **LocalStorage** | 5MB | 频繁读写的轻量配置 |
| 文本素材 + 元数据 | **IndexedDB** | 数百 MB | 结构化数据，支持索引查询 |
| 线索数据 | **IndexedDB** | 数十 MB | 结构化数据，支持筛选 |
| 图片文件（Blob） | **IndexedDB** | 数百 MB | Blob 存储，按项目/分片 |
| 文案历史 | **IndexedDB** | 数十 MB | 长期保留 |
| 视频文件 | **仅本地文件导出** | 不限 | 视频过大（数百 MB），浏览器不适合 |
| 备份 | JSON 文件导出 | 不限 | 用户自选保存位置 |

### 5.2 ER 数据模型

```mermaid
erDiagram
    MATERIALS ||--o{ TAGS : "拥有"
    MATERIALS ||--o{ COPYWRITING : "引用"
    LEADS ||--o{ TAGS : "拥有"

    MATERIALS {
        string id PK
        string title
        string content
        string type "text/image/link"
        string sourceUrl
        string[] tags
        string platform "linkedin/facebook/instagram/x/all"
        string createdAt
        string updatedAt
    }

    TAGS {
        string id PK
        string name
        string color
        string parentId
    }

    COPYWRITING {
        string id PK
        string materialId FK
        string platform
        string content
        string model
        string createdAt
    }

    LEADS {
        string id PK
        string name
        string handle
        string platform
        string followers
        string industry
        string region
        string email
        string status
        string[] tags
        string createdAt
    }

    SETTINGS {
        string apiKey
        string model
        string theme
        string language
        boolean firstTimeGuideDone
    }
```

---

## 6. 平台预设尺寸（已更新）

| 平台 | 尺寸名 | 宽×高（px） | 用途 |
|------|--------|------------|------|
| LinkedIn | Feed 帖文 | 1200 × 627 | 动态配图 |
| Facebook | Feed 帖文 | 1200 × 630 | 动态配图 |
| Instagram | 方形帖 | 1080 × 1080 | Feed 常规 |
| Instagram | 竖版帖 | 1080 × 1350 | Feed 竖版 |
| **Instagram** | **Reels** | **1080 × 1920** | **Reels 短视频** |
| **Instagram** | **Story 封面** | **1080 × 1920** | **Story 竖版** |
| X (Twitter) | Feed 帖文 | 1600 × 900 | 动态配图 |
| **通用** | **视频封面（横版）** | **1920 × 1080** | **YouTube/通用视频封面** |
| **通用** | **视频封面（竖版）** | **1080 × 1920** | **Reels/Shorts 视频封面** |

> 已移除：LinkedIn 公司封面、Facebook 封面照、X 封面

---

## 7. 设计规范（简化版）

### 7.1 单主题设计（商务蓝）

```css
:root {
  --color-primary: #2563EB;
  --color-primary-hover: #1D4ED8;
  --color-bg: #F8FAFC;
  --color-bg-card: #FFFFFF;
  --color-text: #1F2937;
  --color-text-secondary: #6B7280;
  --color-border: #E5E7EB;
  --color-accent: #3B82F6;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.08);
  --shadow-lg: 0 8px 24px rgba(0,0,0,0.1);
}

/* 深色模式可选 */
[data-mode="dark"] {
  --color-bg: #0F172A;
  --color-bg-card: #1E293B;
  --color-text: #F1F5F9;
  --color-text-secondary: #94A3B8;
  --color-border: #334155;
}
```

### 7.2 字体

- 英文：Inter + 标题 Playfair Display
- 中文：Noto Sans SC

---

## 8. 性能优化策略

| 策略 | 实现 |
|------|------|
| CDN 预加载 | `<link rel="preload">` 预加载核心 CDN 资源 |
| 懒加载图片 | IntersectionObserver 视口加载 |
| 数据分片 | IndexedDB 按"项目/月份"分桶 |
| 索引优化 | 素材按标签/平台/日期建复合索引 |
| 分页加载 | 列表默认 50 条/页，虚拟滚动 |
| 图片缩略图 | 入库时生成 300px 缩略图 |
| 启动加速 | 启动仅加载最近项目前 50 条 |
| 容量预警 | IndexedDB 超 80% 容量时提示归档 |

---

## 9. 安全策略

| 策略 | 实现 |
|------|------|
| API Key 加密 | Web Crypto API AES-GCM 加密 |
| XSS 防护 | 所有用户输入经 HTML escape |
| 内容隔离 | 使用 textContent，不拼 innerHTML |
| 权限最小化 | 本地运行，无主动外发请求 |
