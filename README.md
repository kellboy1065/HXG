# 欢迎使用你的秒哒应用代码包
秒哒应用链接
    URL:https://www.miaoda.cn/projects/app-8l4ah7uddr7k

# 个人简历展示网站

## ⚠️ 需要构建生产版本

项目源代码已准备好，但需要先构建生产版本才能部署使用。

**构建步骤：**

1. **安装依赖**（首次运行需要）：
   ```bash
   npm install
   ```

2. **构建生产版本**：
   ```bash
   npm run build
   ```

3. **预览构建结果**：
   ```bash
   npm install -g serve
   serve -s dist -p 3000
   ```

构建完成后，会在项目根目录生成 `dist` 文件夹，里面包含了所有优化后的静态文件，可以直接部署到任何静态网站托管平台。

## 📖 项目介绍

这是一个基于 React + TypeScript + Supabase 构建的现代化个人简历展示网站。

### ✨ 主要功能

- **简历展示**：展示个人信息、工作经历、技能和荣誉
- **示范课程**：展示课程视频和资料，支持在线观看和下载
- **管理后台**：管理员可以编辑简历内容、上传图片、管理课程
- **权限控制**：只有管理员可以登录和编辑，公众可以查看
- **移动端适配**：完美支持手机、平板和桌面端浏览

## ⚠️ 重要说明

**为什么不能直接打开 index.html？**

这是一个现代化的 React 单页应用（SPA），使用 Vite 作为构建工具。源代码需要经过编译和打包才能在浏览器中运行。直接打开 index.html 文件会看到空白页面或错误。

**正确的使用方式：**

1. **开发模式**：安装依赖后运行开发服务器（适合开发和调试）
2. **生产模式**：构建生产版本后部署到服务器（适合正式使用）

## 🚀 快速开始

### 环境要求

在开始之前，请确保您的电脑已安装：

- **Node.js** ≥ 20.0.0
- **npm** ≥ 10.0.0

检查是否已安装：

```bash
node -v   # 应该显示 v20.x.x 或更高版本
npm -v    # 应该显示 10.x.x 或更高版本
```

### 安装 Node.js

#### Windows 系统

1. 访问 [Node.js 官网](https://nodejs.org/)
2. 下载 LTS（长期支持）版本
3. 运行安装程序，按照向导完成安装
4. 打开命令提示符（cmd）或 PowerShell，输入 `node -v` 验证安装

#### macOS 系统

**方法一：使用 Homebrew（推荐）**

```bash
# 安装 Homebrew（如果尚未安装）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 安装 Node.js
brew install node

# 验证安装
node -v
npm -v
```

**方法二：使用官方安装包**

1. 访问 [Node.js 官网](https://nodejs.org/)
2. 下载 macOS 的 .pkg 安装包
3. 打开下载的文件，按照提示完成安装

### 安装项目依赖

1. **下载并解压代码包**
2. **打开终端/命令提示符**，进入项目目录：

```bash
cd /path/to/app-8l4ah7uddr7k
```

3. **安装依赖**（首次运行需要，可能需要几分钟）：

```bash
npm install
```

### 运行开发服务器

安装完依赖后，运行以下命令启动开发服务器：

```bash
npm run dev -- --host 127.0.0.1
```

成功启动后，您会看到类似以下的输出：

```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://127.0.0.1:5173/
  ➜  Network: use --host to expose
```

在浏览器中打开 `http://127.0.0.1:5173/` 即可访问网站。

**开发模式特点：**
- 代码修改后自动刷新浏览器
- 显示详细的错误信息
- 适合开发和调试

### 构建生产版本

如果您想要部署到服务器或分享给他人使用，需要构建生产版本：

```bash
npm run build
```

构建完成后，会在项目根目录生成 `dist` 文件夹，里面包含了所有优化后的静态文件。

**部署方式：**

1. **使用本地服务器预览**：

```bash
# 安装 serve（仅需一次）
npm install -g serve

# 预览构建结果
serve -s dist -p 3000
```

然后在浏览器中打开 `http://localhost:3000`

2. **部署到服务器**：
   - 将 `dist` 文件夹中的所有文件上传到您的 Web 服务器
   - 配置服务器将所有请求重定向到 `index.html`（用于支持前端路由）

3. **部署到云平台**：
   - Vercel：`npm install -g vercel && vercel`
   - Netlify：拖拽 `dist` 文件夹到 [Netlify Drop](https://app.netlify.com/drop)
   - GitHub Pages：参考 [Vite 部署文档](https://vitejs.dev/guide/static-deploy.html)

## 📁 项目结构

```
├── README.md                 # 项目说明文档
├── package.json              # 项目依赖和脚本配置
├── index.html                # HTML 入口文件
├── .env                      # 环境变量配置
├── vite.config.ts            # Vite 构建配置
├── tailwind.config.js        # Tailwind CSS 配置
├── tsconfig.json             # TypeScript 配置
├── public/                   # 静态资源目录
│   ├── favicon.png           # 网站图标
│   └── images/               # 图片资源
├── src/                      # 源代码目录
│   ├── main.tsx              # 应用入口
│   ├── App.tsx               # 根组件
│   ├── index.css             # 全局样式
│   ├── routes.tsx            # 路由配置
│   ├── components/           # UI 组件
│   │   ├── ui/               # shadcn/ui 组件库
│   │   └── layouts/          # 布局组件
│   ├── pages/                # 页面组件
│   │   ├── ResumePage.tsx    # 简历页面
│   │   ├── DemoCoursePage.tsx # 课程页面
│   │   ├── AdminEditPage.tsx  # 管理员编辑页面
│   │   ├── AdminCoursePage.tsx # 课程管理页面
│   │   └── LoginPage.tsx      # 登录页面
│   ├── contexts/             # React Context
│   │   └── AuthContext.tsx   # 认证上下文
│   ├── db/                   # 数据库相关
│   │   ├── supabase.ts       # Supabase 客户端
│   │   └── api.ts            # API 封装
│   ├── hooks/                # 自定义 Hooks
│   ├── lib/                  # 工具函数
│   ├── types/                # TypeScript 类型定义
│   └── services/             # 业务逻辑服务
└── supabase/                 # Supabase 配置
    ├── config.toml           # Supabase 配置
    └── migrations/           # 数据库迁移文件
```

## 🔧 技术栈

- **前端框架**：React 18 + TypeScript
- **构建工具**：Vite 5
- **UI 组件库**：shadcn/ui + Radix UI
- **样式方案**：Tailwind CSS
- **路由管理**：React Router v7
- **状态管理**：React Context + Hooks
- **后端服务**：Supabase（数据库 + 认证 + 存储）
- **表单处理**：React Hook Form + Zod
- **图标库**：Lucide React

## 👤 管理员功能

### 登录

1. 访问网站首页，点击右上角"登录"按钮
2. 输入管理员用户名和密码
3. 登录成功后可以看到"编辑"按钮

### 编辑简历

1. 登录后点击"编辑"按钮
2. 可以修改个人信息、工作经历、技能和荣誉
3. 可以上传个人照片（支持 JPEG、PNG、GIF、WEBP、AVIF，最大 10MB）
4. 点击"保存"按钮保存修改

### 管理课程

1. 访问"示范课程"页面
2. 点击"管理课程"按钮
3. 可以添加、编辑、删除课程
4. 可以上传课程视频（支持 MP4、WEBM、OGG、MOV，最大 100MB）
5. 可以上传课程资料（支持 PDF、Word、PowerPoint、Excel、TXT，最大 50MB）

## 🌐 公众访问

- 无需登录即可访问所有页面
- 可以查看简历内容（不可下载）
- 可以观看课程视频（不可下载）
- 可以下载课程资料
- 完美支持手机端浏览

## 🔒 安全保障

- 只有管理员可以登录（无公开注册）
- 只有管理员可以修改内容
- 只有管理员可以上传文件
- 数据库 RLS 策略保护所有表
- 存储桶策略保护所有文件
- 简历不可下载
- 视频不可下载（仅可在线观看）

## 📱 移动端适配

网站采用移动优先的响应式设计：

- **移动端**（< 1280px）：优化的触摸界面，紧凑的布局
- **桌面端**（≥ 1280px）：宽敞的布局，更多的信息展示

所有页面都经过精心优化，确保在手机、平板和桌面设备上都有良好的用户体验。

## 🗄️ 数据库配置

项目使用 Supabase 作为后端服务，包括：

- **PostgreSQL 数据库**：存储简历和课程数据
- **认证服务**：管理员登录认证
- **存储服务**：图片、视频和文件存储

### 存储桶配置

| 存储桶名称 | 用途 | 大小限制 | 支持格式 | 权限 |
|----------|------|---------|---------|------|
| resume_images | 简历图片 | 10MB | JPEG, PNG, GIF, WEBP, AVIF | 管理员上传，公众查看 |
| course_videos | 课程视频 | 100MB | MP4, WEBM, OGG, MOV | 管理员上传，公众查看 |
| course_files | 课程文件 | 50MB | PDF, DOC, PPT, XLS, TXT | 管理员上传，公众下载 |

## ❓ 常见问题

### 1. 为什么运行 `npm install` 很慢？

可以使用国内镜像源加速：

```bash
npm config set registry https://registry.npmmirror.com
npm install
```

### 2. 如何修改端口号？

在运行开发服务器时指定端口：

```bash
npm run dev -- --host 127.0.0.1 --port 3000
```

### 3. 如何修改网站内容？

- **简历内容**：登录后台，点击"编辑"按钮修改
- **课程内容**：登录后台，进入"课程管理"页面修改
- **样式和布局**：需要修改源代码，编辑 `src/` 目录下的文件

### 4. 如何更换数据库？

修改 `.env` 文件中的 Supabase 配置：

```env
VITE_SUPABASE_URL=你的Supabase项目URL
VITE_SUPABASE_ANON_KEY=你的Supabase匿名密钥
```

### 5. 构建后的文件可以直接打开吗？

不可以。构建后的文件需要通过 HTTP 服务器访问，不能直接用浏览器打开 `dist/index.html`。

推荐使用 `serve` 工具：

```bash
npm install -g serve
serve -s dist
```

## 📚 更多资源

- [React 官方文档](https://react.dev/)
- [Vite 官方文档](https://vitejs.dev/)
- [Tailwind CSS 文档](https://tailwindcss.com/)
- [Supabase 文档](https://supabase.com/docs)
- [shadcn/ui 组件库](https://ui.shadcn.com/)

## 📄 许可证

Copyright © 2025 个人简历展示网站

## 🆘 获取帮助

如果您在使用过程中遇到问题，可以：

1. 查看本文档的"常见问题"部分
2. 查看 [秒哒帮助文档](https://cloud.baidu.com/doc/MIAODA/s/Xmewgmsq7)
3. 检查浏览器控制台的错误信息
4. 确保 Node.js 和 npm 版本符合要求

---

**祝您使用愉快！** 🎉
