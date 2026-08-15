# 🚀 潮枢拾流 — 全域内容营销的下一代 AI 指挥中心

## 📋 项目简介
<img width="3200" height="1800" alt="layout-collage-1779188775626" src="https://github.com/user-attachments/assets/af62558e-8c98-4838-91e5-b43805f11856" />
**潮枢拾流** 是一款面向社交媒体创作者、MCN 机构及品牌运营方的一站式 AI 驱动智能自媒体运营平台。项目深度集成 Google Gemini 大模型能力，覆盖从 **账号诊断定位 → 竞品雷达扫描 → AI 智能选题 → 爆款脚本/封面生成 → 多端矩阵分发 → 数据复盘追踪 → 私域 CRM 线索沉淀** 的全链路内容营销工作流。
作者 吴小台 demo地址: https://xcnaqgnkamhv.feishu.cn/wiki/NqmiwgncZi0lPPkAhHwccaJanIb
### 🎯 目标用户群体

| 用户画像 | 核心价值 |
|---|---|
| 🧑‍💻 **个人创作者 / 自媒体** | AI 帮你想选题、写脚本，一个人就是一支团队 |
| 🏢 **MCN 机构 / 运营团队** | 管理旗下数十个账号的矩阵发布、审稿及数据复盘 |
| 🎯 **品牌方 / 商家企发** | 公域引流结合私域 CRM，高效转化高净值客户 |

### 💰 订阅定价体系

| 版本 | 价格 | 核心权益 |
|---|---|---|
| 基础版 | ¥29/月 | 每日 10 次 AI 选题 · 5 篇图文/脚本 · 单平台绑定 · 基础数据统计 |
| **专业版 (推荐)** | ¥99/月 | 无限制 AI 选题与创作 · 竞品雷达高级分析 · 5 个矩阵全平台管理 · 100G 云图库 |
| 团队企业版 | ¥499/月 | 专业版全功能 · 无限制账号矩阵授权 · 团队多人协作审批流 · 私域 CRM 生态对接 |

---

## 🛠️ 技术栈

### 前端框架

| 分类 | 技术 | 版本 | 说明 |
|---|---|---|---|
| ⚛️ 前端框架 | **React** | 19.x | 组件化 UI 构建 |
| 📘 开发语言 | **TypeScript** | 5.8.x | 全量静态类型检查 |
| ⚡ 构建工具 | **Vite** | 6.2.x | 极速 HMR 与代码分割 |
| 🎨 样式方案 | **Tailwind CSS** | 4.1.x | 原子化 CSS + 自定义主题 |
| 🧠 AI 引擎 | **Google GenAI SDK** | @google/genai | Gemini 3.1 Pro / Flash 多模型调度 |
| 📦 状态管理 | **Zustand** | 轻量全局 Store，跨页面状态共享 |
| 🧭 路由系统 | **React Router DOM** v7 | 路由懒加载 + 页面级代码分割 |
| ✨ 动画库 | **Motion** (Framer Motion) | 弹簧物理引擎 · 页面切换过渡 · 微交互动效 |
| ✏️ 富文本编辑器 | **Tiptap** (ProseMirror) | Notion 级块状编辑体验 |
| 📊 数据可视化 | **Recharts** | 面积图/柱状图/雷达图/热力图 |
| 🎨 图标库 | **Lucide React** | 轻量优雅的 SVG 图标集 |
| 🔀 CSS 工具 | **clsx** / **tailwind-merge** | 动态类名拼接与冲突解决 |
| 💬 Markdown | **react-markdown** | AI 输出的 Markdown 渲染 |
| 🔄 数据请求 | **SWR** / **Axios** | 数据请求缓存与复用 |

### 后端与工程

| 分类 | 技术 | 说明 |
|---|---|---|
| 🖥️ 开发服务器 | **Express** + **Vite Middleware** | RESTful Mock API + SPA 开发服务 |
| 🏃 运行时 | **tsx** | 免编译直接运行 TypeScript 服务端代码 |
| 🔧 环境变量 | **dotenv** | `.env` 配置管理，安全隔离密钥 |
| 📐 类型检查 | **TypeScript (noEmit)** | 仅做类型校验，不额外编译输出 |


---


## 📁 目录结构

```text
Koclaw/
├── 📄 index.html               # HTML 入口文件（SPA 挂载点）
├── 📄 server.ts                 # Express 开发服务器（Mock API + Vite 中间件）
├── 📄 vite.config.ts            # Vite 构建配置（路径别名 + Tailwind 插件 + HMR 控制）
├── 📄 tsconfig.json             # TypeScript 编译选项（ES2022 + React JSX）
├── 📄 package.json              # 依赖管理与脚本入口
├── 📄 .env.example              # 环境变量模板（GEMINI_API_KEY / APP_URL）
├── 📄 metadata.json             # 项目元信息（名称：易涨粉Pro）
├── 📄 prda.md                   # PRD - 现有功能深度诊断与完善建议
├── 📄 prdj.md                   # PRD - 功能扩展规划
├── 📄 prds.md                   # PRD - 策略文档
├── 📄 prdx.md                   # PRD - 详细需求规格
│
├── 📂 src/                      # 前端源码根目录
│   ├── 📄 main.tsx              # React 应用挂载入口（StrictMode）
│   ├── 📄 App.tsx               # 全局路由配置 + Sidebar 布局 + 导航系统
│   ├── 📄 index.css             # 全局样式（Google Fonts + Tailwind 主题变量）
│   │
│   ├── 📂 store/                # 状态管理层
│   │   └── 📄 useAppStore.ts    # Zustand 全局 Store
│   │                             #   ├── 选题看板 (topics[])
│   │                             #   ├── 账号画像 (accountProfile)
│   │                             #   ├── 创作脚本 (currentScript)
│   │                             #   └── 登录态 (isAuthenticated)
│   │
│   └── 📂 pages/                # 页面视图层（共 16 个独立页面模块）
│       ├── 📄 LandingPage.tsx   # 🌐 营销落地页（Hero + 受众 + 功能展示 + 对比表 + 用户评价 + 定价方案）
│       ├── 📄 Login.tsx         # 🔐 登录/注册（手机号 + 验证码，双栏品牌视觉布局）
│       ├── 📄 Dashboard.tsx     # 📊 首页总览（KPI 卡片 + 词云 + 热力图 + 堆叠柱状图 + 趋势面积图 + 雷达图 + AI 诊断弹窗）
│       ├── 📄 Positioning.tsx   # 🎯 账号定位（AI 生成垂类推荐 + 人设标签 + 差异化打法 + 对标账号）
│       ├── 📄 CompetitorRadar.tsx # 🔍 竞品雷达（对标账号扫描 + 爆款拆解 + 流量密码池 + 一键反杀选题）
│       ├── 📄 Topics.tsx        # 💡 智能选题（全网热点/专属推荐 + 带货转化指数 + Kanban 选题看板）
│       ├── 📄 Creation.tsx      # ✍️ AI 创作室（网感脚本生成 + KOC 语料克隆 + Tiptap 编辑器 + 题词器 + AI 封面）
│       ├── 📄 Publishing.tsx    # 📤 多端发布（素材上传 + 平台选择 + 定时/立即发布 + 任务队列中心 + AI 文案优化）
│       ├── 📄 MatrixManager.tsx # 🔗 矩阵管家（多平台账号绑定 + Token 状态监控 + 批量同步 + 增删管理）
│       ├── 📄 DataTracking.tsx  # 📈 数据复盘（48h 生衰曲线 + 多指标卡片 + 单条深度分析 + 热力图 + AI 周报）
│       ├── 📄 LeadsCRM.tsx      # 👥 私域 CRM（线索追踪表 + 漏斗指标 + 筛选 + AI 生成回复话术）
│       ├── 📄 AssetLibrary.tsx  # ☁️ 资产云图库（合集管理 + 分类筛选 + 搜索 + 文件上传 + 推送至工作台）
│       ├── 📄 Tools.tsx         # 🧰 运营工具箱（6 大 AI 工具详见下方功能模块说明）
│       ├── 📄 Strategy.tsx      # 📋 发布策略（AI 生成最佳发布时段 + 标签组合 + 封面互动建议）
│       ├── 📄 Profile.tsx       # ⚙️ 个人中心（基础设置 + 订阅管理 + 资源用量 + 升级/续费弹窗）
│       └── 📄 ContentHistory.tsx # 📜 历史记录（生成内容归档与检索）
│
└── 📂 dist/                     # 构建产物输出目录（npm run build 后生成）
```

---

## ⚡ 核心功能模块和工作流程

### 🔄 全链路内容营销工作流

```mermaid
flowchart LR
    A["🎯 账号定位<br/>(Positioning)"] --> B["🔍 竞品雷达<br/>(CompetitorRadar)"]
    B --> C["💡 智能选题<br/>(Topics)"]
    C --> D["✍️ AI 创作室<br/>(Creation)"]
    D --> E["📤 多端发布<br/>(Publishing)"]
    E --> F["📈 数据复盘<br/>(DataTracking)"]
    F --> G["👥 私域CRM<br/>(LeadsCRM)"]
    G -.-> A

    style A fill:#10b981,color:#fff
    style B fill:#f43f5e,color:#fff
    style C fill:#f59e0b,color:#fff
    style D fill:#6366f1,color:#fff
    style E fill:#6366f1,color:#fff
    style F fill:#14b8a6,color:#fff
    style G fill:#10b981,color:#fff
```

---

### 1. 📊 首页总览 (Dashboard)

> **文件**：`src/pages/Dashboard.tsx` (443 行 / 24KB)

多维度经营数据看板，一屏掌握全网矩阵表现：

| 子模块 | 功能描述 |
|---|---|
| **KPI 指标卡片** (4 项) | 全网总粉丝 / 内容总曝光 / 整体互动率 / 流失与取关，含环比趋势标签 |
| **受众兴趣图谱** | 词云式标签展示（弹簧动画弹入），可视化粉丝关注热词 |
| **发布活跃热力图** | 7×3 网格热力图，诊断最佳发布时间段（上午/下午/晚上 × 一周七天） |
| **互动漏斗结构** | 堆叠柱状图展示点赞/评论/分享结构比例 |
| **核心指标趋势** | 双 Y 轴面积图（新增粉丝 + 总曝光），支持 7天/30天/本月切换 |
| **账号健康度体检** | 五维雷达图（内容质量/互动表现/更新频率/粉丝粘性/转化变现） |
| **CSV 数据导出** | 一键导出结构化报表文件 |
| **AI 智能诊断弹窗** | 核心优势分析 + 增长瓶颈预警 + 行动优化建议 |

---

### 2. 🎯 账号分析与决策

#### 2.1 账号定位 (Positioning)

> **文件**：`src/pages/Positioning.tsx` (182 行)

- 输入擅长领域 + 目标受众，**AI 自动生成**：
  - 推荐垂类定位名称
  - 三维人设标签建议（如 `#懂吃会算` `#真实试毒` `#情绪价值`）
  - 差异化打法描述（100 字策略文案）
  - Top 3 对标账号推荐（含学习理由）
- 使用 Gemini API `responseSchema` 结构化 JSON 输出，杜绝格式崩坏

#### 2.2 竞品雷达 (CompetitorRadar)

> **文件**：`src/pages/CompetitorRadar.tsx` (279 行)

- 输入对标账号链接或关键词，**AI 深度扫描**：
  - 竞品近期爆款列表（标题 + 播放量 + 标签）
  - 账号特征脸谱（更新频率 + 视频画风）
  - 高频流量密码池（可点击复用标签）
  - AI 像素级模仿建议（评论区需求挖掘 + 反杀策略）
- **一键生成反杀选题**：自动加入 Kanban 看板并跳转创作室

---

### 3. 💡 内容创作流

#### 3.1 智能选题 (Topics)

> **文件**：`src/pages/Topics.tsx` (293 行)

- **双模式选题**：全网热点 / 专属推荐（基于账号定位画像）
- 每条选题包含：
  - 🔥 热度值 (0-100)
  - 📈 流量潜力评级
  - ⚠️ 审核风险提示
  - 📹 推荐内容形式
  - 💰 带货转化指数 (0-100) + 变现建议
- **Kanban 选题看板**：规划中 → 大纲撰写 → 待拍摄/成片 → 已提审/发布（四列拖拽流转）
- 一键「入库」或「去创作」，选题数据通过 Zustand 跨页面流转

#### 3.2 内容创作室 (Creation)

> **文件**：`src/pages/Creation.tsx` (491 行 / 26KB)

**最大、最核心的模块**，包含两大 Tab：

**📝 视频脚本 Tab**：
- 输入选题 + 选择风格（真实种草/干货教学/情绪共鸣/故事口播/搞笑段子）+ 时长
- **KOC 语料克隆 (Voice Clone)**：粘入博主口头禅，AI 深度学习独特网感语气
- **流式生成 (Streaming)**：Gemini Pro + RAG 检索增强，打字机效果逐句呈现
- 输出结构：黄金3秒钩子 → 痛点引入 → 核心干货 → 结尾引导 → 标题推荐 → 热点标签
- **Tiptap 富文本编辑器**：所见即所得，支持加粗/标题/全文编辑
- **题词器模式**：全屏黑底大字滚动，模拟专业提词器录制辅助
- 一键复制脚本到剪贴板

**🖼️ 智能封面 Tab**：
- 输入花字主标题 + 选择视觉流派（极简杂志/复古胶片/高对比网感/实物特写）
- 调用 **Imagen 3.0** 生成 3 张 3:4 竖屏封面，留出花字排版空间
- 每张方案支持单独下载

#### 3.3 多端发布 (Publishing)

> **文件**：`src/pages/Publishing.tsx` (237 行)

- **素材上传区**：拖拽上传视频/图文，支持 MP4/MOV/JPG/PNG (最大 1GB)
- **AI 一键优化网感文案**：Gemini 润色标题和正文，自动添加 emoji + 热门标签
- **目标平台选择**：小红书(已授权) / 抖音(已授权) / B站(Token 过期提示)
- **发布设置**：立即发布 / 定时发布（含 AI 建议最佳发布时间）
- **发布队列中心**：实时任务状态监控（上传中/分发成功/Token 失效），失败任务支持重试

---

### 4. 🔗 矩阵管家 (MatrixManager)

> **文件**：`src/pages/MatrixManager.tsx` (265 行)

- 管理多平台、多切片账号的全矩阵列表
- KPI 统览：矩阵总粉丝量 · 绑定账号数 · 近7日铺量分发数 · 去重率
- **账号操作**：
  - ➕ 添加新账号（抖音/小红书/视频号/B站/快手）
  - 🔄 Token 状态监控（正常连通/濒临过期/授权失效）
  - 🔑 一键重新授权
  - 🗑️ 解除绑定
  - 🔄 批量同步状态
- **快捷入口**：一键前往混合剪辑排期发布

---

### 5. 📈 运营追踪与用户转化

#### 5.1 数据复盘 (DataTracking)

> **文件**：`src/pages/DataTracking.tsx` (339 行)

- **四维指标卡片**：累计播放 / 新增点赞 / 新增评论 / 分享转发（含涨跌趋势）
- **48 小时生衰曲线**：双平台（抖音/小红书）面积图对比，支持 48h/7d/30d 切换
- **单条内容深度分析**：每条爆款的总播放/互动率/完播率
- **全网流量高峰热力图**：7×24 网格 + 4 级颜色梯度（冷淡→爆火），hover 显示具体活跃度
- **AI 一键生成高管级周报**：流量诊断 + 留存痛点 + 下周策略

#### 5.2 私域 CRM (LeadsCRM)

> **文件**：`src/pages/LeadsCRM.tsx` (257 行)

- **KPI 概览**：累计线索总数 / 自动触达成功率 / 资料已读率 / 私域加微转化预估
- **线索管理表**：来源平台 + 互动标签 + 触达状态 + 漏斗转化 + 时间线
- **状态筛选**：全平台线索 / 刚触达 / 高响应 / 已加私域
- **AI 智能回复**：根据用户标签（求资料/求进群/商务合作）自动生成高转化话术
- **一键发送**：模拟发送私信触达

---

### 6. ☁️ 资产库与工具箱

#### 6.1 资产云图库 (AssetLibrary)

> **文件**：`src/pages/AssetLibrary.tsx` (306 行)

- **合集管理**：新建/切换自定义合集文件夹
- **分类筛选**：全部 / 文案脚本 / 智能配图 / 混剪草稿
- **关键词搜索**：实时过滤资产列表
- **文件上传**：拖拽上传自动识别类型（图片/视频/文本），模拟解析入库
- **资产卡片**：缩略图预览 + 版本标签 + 日期/大小 + hover 操作按钮
- **推送至工作台**：脚本类资产一键导入创作室；媒体资产发送至草稿箱

#### 6.2 运营工具箱 (Tools)

> **文件**：`src/pages/Tools.tsx` (911 行 / 53KB → 项目最大单文件)

内置 **6 大 AI 驱动工具**，每个工具均有独立弹窗交互界面：

| 工具名称 | 核心能力 | AI 技术 |
|---|---|---|
| 🎁 **自动化互动引擎 (Auto-DM)** | 设置暗号触发词 → 自动回复评论 + 自动发送私信资料包 | 规则引擎模拟 |
| 🛡️ **一键内容合规检测** | 硬性违禁词库匹配 + AI 语境深度风控 + 图片 OCR 智能抽文检测 | Gemini 多模态 + JSON Schema |
| 🎙️ **AI 语音/数字人克隆** | 上传 5 分钟音频素材 → 克隆声纹 → 打字生成口播成片 | 3 步引导式流程 |
| 💬 **AI 评论区热评预埋** | 输入视频主题 + 选择风格 → 生成 5 条高互动神评论（一键复制） | Gemini + 结构化输出 |
| ✨ **AI 爆款标题生成器** | 输入主题 → 生成 5 个带钩子的高点击率标题 | Gemini + JSON Array |
| 📥 **全网素材去水印解析** | 粘贴链接 → 解析无水印高清视频/图集 | URL 解析模拟 |

---

### 7. ⚙️ 用户中心

#### 7.1 个人中心 & 订阅 (Profile)

> **文件**：`src/pages/Profile.tsx` (263 行)

- **基础设置**：昵称/主攻领域/更新频率/目标受众标签（保存至 Zustand）
- **订阅管理**：
  - 当前订阅状态展示（Pro 尊享版 + 到期日期）
  - 资源用量监控（云图库存储空间 + AI 算力点数）
  - **升级/续费弹窗**：连续包月 ¥199 / 连续包季 ¥499 / 年度尊享版 ¥1,699
- **退出登录**：清除 Zustand 认证态

#### 7.2 登录与注册 (Login)

> **文件**：`src/pages/Login.tsx` (192 行)

- 双栏设计：左侧品牌视觉展示 + 右侧手机号验证码登录
- 登录/注册状态切换
- 登录成功后写入 Zustand `isAuthenticated`，自动跳转 Dashboard

---

### 8. 🌐 营销落地页 (LandingPage)

> **文件**：`src/pages/LandingPage.tsx` (656 行 / 41KB)

精心设计的产品官网首页，包含以下营销区块：

1. **Hero 区域**：动态模糊光球背景 + 3D 透视仪表盘预览 + 浮动数据卡片
2. **目标受众 Bento Grid**：个人创作者 / MCN 机构 / 品牌方（3 列卡片 + hover 上浮动效）
3. **功能展示双栏**：AI 驱动创作 + 全域矩阵分发（交叉图文布局 + 3D 悬浮效果）
4. **竞品对比表格**：传统运营 vs 易涨粉 AI（4 行场景化对比 + 移动端卡片适配）
5. **用户评价轮播**：3 位真实用户证言（五星评价 + 身份标签）
6. **定价方案**：三档订阅（基础/专业/企业）+ 最受欢迎徽章
7. **CTA 底部**：注册引导 + 7 天免费体验 + 隐私条款

---

## ⚙️ 部署指南

### 📌 环境要求

| 依赖 | 最低版本 |
|---|---|
| **Node.js** | >= 18.x |
| **npm** | >= 9.x (或 yarn / pnpm) |
| **Google Gemini API Key** | 可通过 [AI Studio](https://aistudio.google.com/) 免费获取 |

### 🖥️ 本地开发

```bash
# 1. 克隆代码
git clone <repository_url>
cd Koclaw

# 2. 安装依赖
npm install

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env，填入你的 大模型 API Key：
# GEMINI_API_KEY="your_actual_api_key_here"

# 4. 启动开发服务器
npm run dev
# 🚀 应用将运行在 http://localhost:3000
```

### 📦 生产构建

```bash
# 构建静态资源
npm run build

# 预览构建产物
npm run preview
```

构建产物输出至 `dist/` 目录，可部署于以下平台：

| 平台 | 说明 |
|---|---|
| ☁️ **Google Cloud Run** | 与 AI Studio 原生集成 |
| ▲ **Vercel** | 零配置自动部署 |
| 🔺 **Netlify** | 拖拽部署 + 自定义域名 |
| 🖥️ **Nginx** | 自建服务器静态托管 |

### 🔧 可用脚本

| 命令 | 说明 |
|---|---|
| `npm run dev` | 启动 Express + Vite 开发服务器 (端口 3000) |
| `npm run build` | Vite 生产构建 |
| `npm run preview` | 预览打包产物 |
| `npm run lint` | TypeScript 类型检查 (noEmit) |
| `npm run clean` | 清理 dist 目录 |

---

## 📦 API 接口

### 🖧 内置 Mock REST API

Express 服务器 (`server.ts`) 提供以下内置接口：

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/api/dashboard` | 获取首页 KPI 统计数据（粉丝数/曝光量/互动率/健康度） |
| `GET` | `/api/profile` | 获取用户画像（昵称/头像/领域/更新频率） |
| `POST` | `/api/profile` | 更新用户画像 |
| `GET` | `/api/history` | 获取内容创作历史记录 |
| `POST` | `/api/history` | 新增历史记录（自动添加 ID 和时间戳） |

### 🤖 AI 能力接口 (客户端直连 Gemini)

| 模块 | 模型 | 调用方式 | 输出格式 |
|---|---|---|---|
| 账号定位诊断 | `gemini-3.1-pro-preview` | `generateContent` | JSON Schema（推荐垂类+标签+策略+对标） |
| 竞品雷达扫描 | `gemini-3.1-pro-preview` | `generateContent` | JSON（爆款列表+脸谱+标签+反杀建议） |
| 智能选题生成 | `gemini-3.1-pro-preview` | `generateContent` | JSON Array（标题+热度+潜力+风险+商业指数） |
| 爆款脚本创作 | `gemini-3.1-pro-preview` | `generateContentStream` | Markdown（流式打字机输出） |
| 智能封面生成 | `imagen-3.0-generate-002` | `generateImages` | Base64 图片（3张 3:4 竖屏） |
| 发布文案优化 | `gemini-3.1-pro-preview` | `generateContent` | JSON（优化后标题+正文） |
| 内容合规检测 | `gemini-3.1-pro-preview` | `generateContent` | JSON Schema（风险等级+违禁词+语境风险+建议） |
| 图片 OCR 识别 | `gemini-3.1-pro-preview` | `generateContent` | 纯文本（多模态图文输入） |
| 热评预埋生成 | `gemini-3.1-pro-preview` | `generateContent` | JSON Array（评论类型+文案） |
| 爆款标题生成 | `gemini-3.1-pro-preview` | `generateContent` | JSON Array（5个标题字符串） |
| AI 数据周报 | `gemini-3.1-pro-preview` | `generateContent` | 纯文本（流量诊断+痛点+策略） |
| CRM 回复话术 | `gemini-3.1-pro-preview` | `generateContent` | 纯文本（高转化话术） |
| 发布策略建议 | `gemini-3.1-flash-lite-preview` | `generateContent` | JSON（时段+标签+封面+互动建议） |
| 反杀选题生成 | `gemini-3.1-pro-preview` | `generateContent` | 纯文本（标题） |

### 🔌 建议后端扩展接口

如需将项目从前端原型升级为全栈生产应用，建议拦截以下行为并接入自定义后端 API：

```text
POST   /api/auth/login          # 手机号验证码登录鉴权
POST   /api/auth/logout         # 退出登录
GET    /api/profile              # 获取用户完整资料
PUT    /api/profile              # 更新用户设置
POST   /api/ai/generate         # 统一 AI 调用代理（隐藏 API Key）
POST   /api/publish/submit      # 提交发布任务至异步队列
GET    /api/publish/queue       # 查询发布队列状态
POST   /api/crm/leads           # 接收 Webhook 回调线索
GET    /api/crm/leads           # 查询线索列表
POST   /api/assets/upload       # 上传资产至云存储
GET    /api/assets               # 获取资产列表
POST   /api/matrix/accounts     # 添加矩阵账号
DELETE /api/matrix/accounts/:id # 解除账号绑定
POST   /api/matrix/refresh      # 批量刷新 OAuth Token
```

---

## 💡 常见问题 (FAQ)

### ❓ 点击「AI 生成」按钮后没有反应？

**原因**：未配置 Google Gemini API Key。

**解决方案**：
1. 前往 [Google AI Studio](https://aistudio.google.com/) 获取免费 API Key
2. 在项目根目录创建 `.env` 文件（参考 `.env.example`）
3. 填入 `GEMINI_API_KEY="你的实际密钥"`
4. 重启开发服务器 `npm run dev`

> ⚠️ Vite 通过 `process.env.GEMINI_API_KEY` 在构建时注入密钥（见 `vite.config.ts` 的 `define` 配置）。

---

### ❓ 数据刷新后全部丢失了？

本项目当前为**高保真前端原型**，大部分数据存储在 Zustand 内存状态或组件局部 `useState` 中，刷新页面后会重置。

**如需数据持久化**，推荐：
- **快速方案**：接入 Firebase / Supabase 实时数据库
- **企业方案**：搭建 PostgreSQL + Prisma ORM 后端服务

---

### ❓ 可以在移动端使用吗？

✅ 完全支持。项目采用响应式设计：
- **手机端**：折叠侧边栏 + 汉堡菜单 + 自适应卡片布局
- **平板端**：双栏自适应
- **桌面端**：完整三栏布局


---

<p align="center">
  <strong>Powered by 潮枢拾流 | Crafting The Future of Content Marketing.</strong><br/>
  <sub>© 2025 潮枢拾流, Inc. All rights reserved.</sub>
</p>
