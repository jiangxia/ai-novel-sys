# 小说创作系统 - 项目结构指南

## 总体项目结构
基于现代Web技术的前端应用架构，采用File System Access API实现本地化存储，双栏响应式界面设计。

```
ai-novel-sys/
├── .spec-workflow/              # Spec workflow配置和文档
├── src/                         # 主应用源代码
│   ├── components/              # React组件
│   ├── pages/                   # 页面组件
│   ├── hooks/                   # 自定义React Hooks
│   ├── services/                # 服务层（AI服务、文件服务）
│   ├── types/                   # TypeScript类型定义
│   ├── utils/                   # 工具函数
│   ├── store/                   # 状态管理
│   └── styles/                  # 样式文件
├── public/                      # 静态资源文件
├── dist/                        # 构建输出
├── tests/                       # 测试文件
├── .github/                     # GitHub Actions CI/CD
├── package.json                 # 项目配置
├── vite.config.ts              # Vite构建配置
├── tailwind.config.js          # Tailwind CSS配置
├── vercel.json                  # Vercel部署配置
└── README.md                   # 项目说明
```

## React Web应用架构

### 现代React应用结构
```
src/
├── main.tsx                     # 应用入口
├── App.tsx                      # 根组件
├── components/                  # React组件库
│   ├── ui/                      # Shadcn/ui基础组件
│   │   ├── button.tsx           # 按钮组件
│   │   ├── input.tsx            # 输入框组件
│   │   ├── dialog.tsx           # 对话框组件
│   │   ├── tabs.tsx             # 标签页组件
│   │   ├── textarea.tsx         # 文本区域
│   │   ├── scroll-area.tsx      # 滚动区域
│   │   └── toast.tsx            # 消息提示
│   ├── layout/                  # 布局组件
│   │   ├── MainLayout.tsx       # 主布局（双栏设计）
│   │   ├── Sidebar.tsx          # 左侧边栏
│   │   ├── ContentArea.tsx      # 右侧内容区
│   │   └── Header.tsx           # 顶部导航（可选）
│   ├── editor/                  # 编辑器组件
│   │   ├── MarkdownEditor.tsx   # Monaco编辑器封装
│   │   ├── FileTab.tsx          # 文件标签页
│   │   └── EditorToolbar.tsx    # 编辑器工具栏
│   ├── ai-chat/                 # AI对话组件
│   │   ├── ChatInterface.tsx    # 聊天界面
│   │   ├── MessageBubble.tsx    # 消息气泡
│   │   ├── RoleIndicator.tsx    # AI角色指示器
│   │   └── ChatInput.tsx        # 聊天输入框
│   ├── project/                 # 项目管理组件
│   │   ├── ProjectSelector.tsx  # 项目选择器
│   │   ├── FileTree.tsx         # 文件目录树
│   │   └── DirectoryGuide.tsx   # 目录创建指导
│   └── common/                  # 通用组件
│       ├── LoadingSpinner.tsx   # 加载动画
│       ├── ErrorBoundary.tsx    # 错误边界
│       └── ThemeToggle.tsx      # 主题切换
├── hooks/                       # 自定义React Hooks
│   ├── useFileSystem.ts         # File System Access API Hook
│   ├── useProject.ts            # 项目管理Hook
│   ├── useAIChat.ts             # AI对话Hook
│   ├── useTheme.ts              # 主题管理Hook
│   └── useLocalStorage.ts       # 本地存储Hook
├── services/                    # 服务层
│   ├── fileSystemService.ts     # File System Access API封装
│   ├── aiService.ts             # AI服务调用
│   ├── projectService.ts        # 项目管理服务
│   └── exportService.ts         # 文件导出服务
├── store/                       # Zustand状态管理
│   ├── useProjectStore.ts       # 项目状态
│   ├── useAIStore.ts            # AI对话状态
│   ├── useUIStore.ts            # UI状态
│   └── useSettingsStore.ts      # 用户设置状态
├── types/                       # TypeScript类型定义
│   ├── project.types.ts         # 项目相关类型
│   ├── ai.types.ts              # AI相关类型
│   ├── fileSystem.types.ts      # 文件系统类型
│   └── ui.types.ts              # UI相关类型
├── utils/                       # 工具函数
│   ├── fileUtils.ts             # 文件操作工具
│   ├── markdownUtils.ts         # Markdown处理工具
│   ├── aiUtils.ts               # AI相关工具
│   └── validationUtils.ts       # 验证工具
├── lib/                         # 第三方库配置
│   ├── utils.ts                 # Tailwind工具类
│   └── validations.ts           # 表单验证schema
└── styles/                      # 样式文件
    ├── globals.css              # Tailwind全局样式
    └── components.css           # 自定义组件样式
```

### 配置文件结构
```
根目录配置文件/
├── vite.config.ts               # Vite构建配置
├── tailwind.config.js           # Tailwind CSS配置
├── tsconfig.json                # TypeScript配置
├── eslint.config.js             # ESLint配置
├── prettier.config.js           # Prettier配置
├── package.json                 # 项目依赖和脚本
├── pnpm-lock.yaml              # 依赖锁定文件
├── vercel.json                  # Vercel部署配置
├── .env.example                 # 环境变量示例
└── components.json              # Shadcn/ui配置
```

## 用户项目结构规范

### 标准4目录结构
每个用户项目都遵循以下标准结构：

```
[用户项目根目录]/
├── 0-小说设定/                   # 小说世界观设定
│   ├── 故事世界.md               # 时空框架、世界规则
│   ├── 故事主题.md               # 作品定位、核心价值观
│   └── 故事角色.md               # 主角设定、人物关系
├── 1-故事大纲/                   # 故事整体框架
│   ├── 第1篇：[标题].md          # 四要素大纲模板
│   ├── 第2篇：[标题].md
│   └── ...
├── 2-故事概要/                   # 详细故事骨架
│   ├── 第1篇：[标题].md          # 6步逻辑结构
│   ├── 第2篇：[标题].md
│   └── ...
└── 3-小说内容/                   # 完整小说内容
    ├── 第1篇：[标题].md          # 文学作品
    ├── 第2篇：[标题].md
    └── ...
```

### 文件命名规范
- **格式**：Markdown (.md) 文件
- **编码**：UTF-8
- **命名**：`第N篇：[具体标题].md`
- **索引**：按数字顺序排列，便于管理

### 内容模板规范

#### 小说设定模板
```markdown
# 故事世界
## 时空框架
- 时间设定：[时代背景]
- 空间设定：[地理环境]
- 时代特征：[社会文化特色]

## 世界规则
- 核心设定：[基本世界观]
- 运行机制：[规则体系]
- 边界限制：[约束条件]
```

#### 故事大纲模板
```markdown
# 第N篇：[篇章标题]
## 1. 背景设定
[时代环境、重要事件/社会背景、时代特征]

## 2. 主题立意
[核心价值观/哲学内涵]

## 3. 核心事件
[主角面临的核心矛盾、关键行动、结局成长]

## 4. 价值意义
[个人成长意义、社会价值]
```

#### 故事概要模板
```markdown
# 第N篇：[篇章标题]详细概要

## 基本信息
- 时代背景：[具体时代]
- 主要人物：[核心角色]
- 核心矛盾：[主要冲突]

## 6步情节脉络
### 1. 起始状态
[何人+何时+何地+何事] + [原因分析]

### 2. 矛盾发生
[何人+何时+何地+何事] + [原因分析]

### 3. 冲突升级
[何人+何时+何地+何事] + [原因分析]

### 4. 智慧介入
[何人+何时+何地+何事] + [原因分析]

### 5. 问题解决
[何人+何时+何地+何事] + [原因分析]

### 6. 结果状态
[何人+何时+何地+何事] + [原因分析]
```

## 现代Web UI设计系统架构

### Shadcn/ui + Tailwind CSS集成
```typescript
// 设计系统配置
const designSystem = {
  // Apple风格色彩系统
  colors: {
    background: 'hsl(0 0% 100%)',
    foreground: 'hsl(240 10% 3.9%)',
    primary: 'hsl(214 100% 50%)',    // Apple蓝 #007AFF
    muted: 'hsl(210 40% 98%)',
    border: 'hsl(214.3 31.8% 91.4%)',
  },
  
  // 现代字体系统
  fontFamily: {
    sans: ['SF Pro Display', 'PingFang SC', 'system-ui'],
    mono: ['SF Mono', 'Monaco', 'Consolas', 'monospace']
  },
  
  // 间距系统
  spacing: {
    xs: '0.25rem',  // 4px
    sm: '0.5rem',   // 8px  
    md: '0.75rem',  // 12px
    lg: '1rem',     // 16px
    xl: '1.5rem',   // 24px
    '2xl': '2rem',  // 32px
  }
};
```

### 响应式布局系统
```css
/* 双栏布局实现 */
.main-layout {
  @apply min-h-screen bg-background;
  display: grid;
  grid-template-columns: 280px 1fr;
}

/* 响应式断点 */
@media (max-width: 768px) {
  .main-layout {
    grid-template-columns: 1fr;
  }
  .sidebar {
    @apply fixed inset-y-0 left-0 z-50 w-72 transform -translate-x-full transition-transform;
  }
}

@media (min-width: 1024px) {
  .main-layout {
    grid-template-columns: 320px 1fr;
  }
}
```

### AI角色视觉设计
```tsx
// AI角色指示器组件
const AIRoleIndicator = ({ role }: { role: AIRole }) => {
  const roleConfig = {
    director: { icon: '🎯', name: '总监', color: 'text-purple-600' },
    architect: { icon: '🏗️', name: '架构师', color: 'text-blue-600' },
    planner: { icon: '📋', name: '规划师', color: 'text-green-600' },
    writer: { icon: '✍️', name: '写手', color: 'text-orange-600' }
  };
  
  const config = roleConfig[role];
  
  return (
    <div className="flex items-center gap-2 px-3 py-1 bg-muted rounded-full">
      <span className="text-sm">{config.icon}</span>
      <span className={`text-xs font-medium ${config.color}`}>
        {config.name}
      </span>
    </div>
  );
};
```

## 现代Web开发工作流

### Git工作流（简化）
- **main**: 生产环境代码，自动部署到Vercel
- **develop**: 开发分支，预览环境
- **feature/***: 功能开发分支

### 开发脚本规范
```json
// package.json scripts
{
  "scripts": {
    "dev": "vite",                    // 开发服务器
    "build": "tsc && vite build",     // 生产构建  
    "preview": "vite preview",        // 预览构建结果
    "lint": "eslint . --ext ts,tsx",  // 代码检查
    "lint:fix": "eslint . --ext ts,tsx --fix", // 修复代码问题
    "type-check": "tsc --noEmit",     // 类型检查
    "test": "vitest",                 // 运行测试
    "test:ui": "vitest --ui"          // 测试UI界面
  }
}
```

### CI/CD自动化部署
```yaml
# .github/workflows/deploy.yml
name: Deploy to Vercel
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm run build
      - run: pnpm run test
      - uses: vercel/action@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
```

## 现代Web测试策略

### 测试重点
- **File System Access API**：目录选择、文件读写、权限处理
- **AI交互功能**：角色路由、对话处理、API调用错误处理
- **响应式界面**：不同屏幕尺寸的布局适配
- **浏览器兼容性**：Chrome、Edge、Firefox、Safari

### 测试工具链
```typescript
// vitest.config.ts - 现代测试配置
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    globals: true,
    css: true
  }
});
```

### 测试覆盖率目标
- File System API封装 > 90%
- AI服务调用逻辑 > 85%
- UI组件交互 > 80%
- 错误处理和边界情况 > 75%

## 现代Web部署架构

### 开发环境优化
- **Vite开发服务器**：极速热更新，毫秒级响应
- **现代调试工具**：React DevTools + Vite DevTools
- **实时类型检查**：TypeScript严格模式即时反馈

### 生产构建优化
```typescript
// vite.config.ts - 生产优化配置
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { resolve } from 'path';

export default defineConfig({
  plugins: [react()],
  build: {
    target: 'esnext',
    minify: 'terser',
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          monaco: ['@monaco-editor/react'],
          ui: ['@radix-ui/react-dialog', '@radix-ui/react-tabs']
        }
      }
    }
  },
  resolve: {
    alias: {
      '@': resolve(__dirname, './src')
    }
  }
});
```

### Vercel部署优势
- **零配置部署**：Git推送自动触发部署
- **全球CDN**：边缘网络加速访问
- **预览环境**：每个PR自动创建预览链接
- **域名管理**：自定义域名和SSL证书

## Web应用配置管理

### 现代Web存储策略
1. **环境变量**：构建时配置（API端点、功能开关）
2. **LocalStorage**：用户偏好设置和API密钥
3. **SessionStorage**：临时会话状态
4. **IndexedDB**：大量数据缓存（可选）

### 配置类型定义
```typescript
// src/types/config.types.ts
export interface AppConfig {
  ai: {
    provider: 'openai' | 'claude' | 'gemini';
    model: string;
    apiKey: string;
    maxTokens: number;
    temperature: number;
  };
  
  ui: {
    theme: 'light' | 'dark' | 'system';
    sidebarWidth: number;
    fontSize: 'small' | 'medium' | 'large';
    language: 'zh-CN' | 'en-US';
  };
  
  editor: {
    wordWrap: boolean;
    lineNumbers: boolean;
    autoSave: boolean;
    autoSaveInterval: number; // 秒
  };
  
  file: {
    defaultEncoding: 'utf-8';
    lineEnding: 'auto' | 'lf' | 'crlf';
  };
}

// 配置管理Hook
export const useConfig = () => {
  const [config, setConfig] = useState<AppConfig>(defaultConfig);
  
  const updateConfig = (updates: Partial<AppConfig>) => {
    const newConfig = { ...config, ...updates };
    setConfig(newConfig);
    localStorage.setItem('app-config', JSON.stringify(newConfig));
  };
  
  return { config, updateConfig };
};
```

## 现代Web文档规范

### 代码文档标准
- **TSDoc注释**：所有导出的函数、接口、类型
- **组件文档**：Props类型、使用示例、交互行为
- **API文档**：自动生成的类型文档
- **Storybook**：组件可视化文档（可选）

### 项目文档结构
```
docs/
├── README.md                    # 项目概览和快速开始
├── DEVELOPMENT.md              # 开发环境搭建
├── DEPLOYMENT.md               # 部署指南
├── API.md                      # API接口文档
├── COMPONENTS.md               # 组件使用说明
├── CHANGELOG.md                # 版本变更记录
└── TROUBLESHOOTING.md          # 常见问题和解决方案
```

## Web应用质量保证

### 代码质量工具链
```json
// .eslintrc.json - 现代ESLint配置
{
  "extends": [
    "@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "prettier"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "react/prop-types": "off",
    "react/react-in-jsx-scope": "off"
  }
}
```

### Web性能监控
- **Core Web Vitals**：LCP < 2.5s, FID < 100ms, CLS < 0.1
- **Bundle大小**：主包 < 500KB，总体 < 1MB
- **File System API响应**：< 50ms
- **AI API调用**：超时15s，自动重试机制

### 用户体验保证
- **错误边界**：React Error Boundary防止白屏
- **加载状态**：Skeleton loading提升感知性能
- **离线体验**：Service Worker缓存关键资源
- **无障碍支持**：WCAG 2.1 AA标准合规
- **多语言支持**：i18n国际化框架

### 安全和隐私
- **CSP策略**：Content Security Policy防XSS
- **API密钥安全**：Web Crypto API加密存储
- **用户隐私**：本地优先，无数据上传
- **透明度**：开源代码，可审计