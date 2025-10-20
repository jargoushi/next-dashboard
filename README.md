# 后台管理系统

基于 Next.js 15 + TypeScript + Tailwind CSS + shadcn/ui 的现代化后台管理系统项目模板。

## 🚀 技术栈

- **框架**: Next.js 15 (App Router)
- **语言**: TypeScript 5
- **样式**: Tailwind CSS 4
- **组件库**: shadcn/ui
- **状态管理**: Zustand
- **表单处理**: React Hook Form + Zod
- **HTTP客户端**: Axios
- **图标**: Lucide React
- **代码规范**: ESLint + Prettier
- **Git钩子**: Husky + lint-staged

## 📦 项目结构

```
admin-dashboard/
├── src/
│   ├── app/                 # Next.js App Router
│   │   ├── globals.css      # 全局样式
│   │   ├── layout.tsx       # 根布局
│   │   └── page.tsx         # 首页
│   ├── components/          # 组件
│   │   └── ui/             # shadcn/ui 组件
│   ├── lib/                # 工具函数
│   │   ├── utils.ts        # cn 函数等工具
│   │   ├── api.ts          # API 配置
│   │   └── validations.ts  # Zod 验证模式
│   ├── hooks/              # 自定义 Hooks
│   ├── stores/             # Zustand 状态管理
│   ├── types/              # TypeScript 类型定义
│   └── styles/             # 样式文件
├── public/                 # 静态资源
├── .env.local.example      # 环境变量示例
├── components.json         # shadcn/ui 配置
├── tailwind.config.ts      # Tailwind 配置
├── tsconfig.json          # TypeScript 配置
├── next.config.ts         # Next.js 配置
├── prettier.config.js     # Prettier 配置
└── eslint.config.mjs      # ESLint 配置
```

## 🛠️ 开始使用

### 1. 环境准备

确保你的开发环境已安装：

- Node.js 18+
- npm 或 yarn

### 2. 安装依赖

```bash
npm install
```

### 3. 环境变量配置

复制环境变量示例文件并根据需要修改：

```bash
cp .env.local.example .env.local
```

### 4. 启动开发服务器

```bash
npm run dev
```

访问 [http://localhost:3000](http://localhost:3000) 查看应用。

## 🎯 可用命令

```bash
# 开发
npm run dev          # 启动开发服务器

# 构建
npm run build        # 构建生产版本
npm run start        # 启动生产服务器

# 代码检查
npm run lint         # 运行 ESLint
npm run lint:fix     # 自动修复 ESLint 问题
npm run format       # 格式化代码
npm run format:check # 检查代码格式

# 类型检查
npm run type-check   # TypeScript 类型检查
```

## ✨ 功能特性

### 🔐 认证系统

- 基于 Zustand 的状态管理
- 模拟登录功能
- 用户角色管理
- 持久化存储

### 🎨 UI 组件

- shadcn/ui 组件库集成
- 响应式设计
- 深色模式支持
- 可定制主题

### 📝 表单处理

- React Hook Form 集成
- Zod 数据验证
- 类型安全的表单
- 错误处理

### 🔧 开发体验

- TypeScript 严格模式
- ESLint 代码检查
- Prettier 代码格式化
- Husky Git 钩子
- 热模块替换

## 🧪 测试账号

项目提供了演示登录功能：

- **邮箱**: admin@example.com
- **密码**: password

## 📚 技术文档

### shadcn/ui 组件

添加新组件：

```bash
npx shadcn@latest add [component-name]
```

### 状态管理

使用 Zustand 进行状态管理，示例：

```typescript
import { useAuthStore } from '@/stores/authStore'

function MyComponent() {
  const { user, login, logout } = useAuthStore()
  // ...
}
```

### API 请求

配置了 Axios 拦截器，示例：

```typescript
import { request } from '@/lib/api'

// GET 请求
const data = await request.get<User[]>('/users')

// POST 请求
const result = await request.post('/users', userData)
```

## 🤝 贡献指南

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🌟 致谢

- [Next.js](https://nextjs.org/) - React 框架
- [Tailwind CSS](https://tailwindcss.com/) - CSS 框架
- [shadcn/ui](https://ui.shadcn.com/) - 组件库
- [Zustand](https://github.com/pmndrs/zustand) - 状态管理
- [Lucide](https://lucide.dev/) - 图标库
