# 小说创作系统 - 技术决策

## 技术架构概览
基于**现代Web技术**的前端应用架构，采用File System Access API实现本地化数据存储，确保用户完全掌控数据安全。

## 核心技术原则

### 设计哲学
- **Web-first**：现代化Web应用，支持PWA渐进式体验
- **本地化存储**：基于File System Access API，无需数据库，用户完全掌控数据
- **简化架构**：基于提示词工程实现AI功能，前端直调AI服务
- **用户掌控**：完全的数据主权，无服务端依赖
- **极简开发**：纯前端架构，开发复杂度极低

## 技术栈选型

### Web应用框架
- **主框架**：React 18 + TypeScript + Vite
  - 理由：现代化开发体验，快速热更新，优秀的类型支持
- **路由管理**：React Router v6
  - 理由：支持现代化路由功能，与React生态完美集成
- **部署方案**：Vercel / Netlify 静态部署
  - 理由：零配置部署，全球CDN加速，支持域名绑定

### 现代UI技术栈
- **组件库**：Shadcn/ui + Radix UI
  - 理由：2024年最流行的组件系统，无样式冲突，高度可定制
- **样式框架**：Tailwind CSS
  - 理由：原子化CSS，完美支持Apple Style设计系统
- **状态管理**：Zustand
  - 理由：轻量级，TypeScript友好，无需复杂配置
- **图标系统**：Lucide React + Heroicons
  - 理由：现代化图标库，与Shadcn/ui完美兼容

### File System Access API存储
- **本地文件操作**：原生Web File System Access API
  - 支持：Chrome 86+、Edge 86+（现代浏览器）
  - 功能：直接读写用户本地文件和目录
- **目录结构**：标准4目录架构
  ```
  [用户选择的项目根目录]/
  ├── 0-小说设定/
  ├── 1-故事大纲/
  ├── 2-故事概要/
  └── 3-小说内容/
  ```
- **文件格式**：Markdown（.md）便于编辑和版本控制
- **保存机制**：实时自动保存 + 手动保存
- **浏览器兼容性**：提供降级方案（下载/上传文件）

### AI集成架构
- **前端直调AI服务**：无需后端，直接调用AI API
- **支持模型**：
  - **主要**：OpenAI GPT-4、Claude 3.5（通过官方API）
  - **备选**：Google Gemini、通义千问（支持多API Key）
- **角色系统**：4个专业AI角色
  - 总监：统筹全局、质量把控
  - 架构师：世界观构建（小说设定）
  - 规划师：故事结构设计（大纲/概要）
  - 写手：文本创作（小说内容）
- **智能路由**：基于文件路径自动分配AI角色
- **上下文管理**：自动读取相关文件内容作为提示词context
- **API密钥管理**：本地localStorage加密存储

## 现代Web数据架构

### File System Access API存储策略
- **直接文件系统访问**：用户授权后可直接读写本地目录
- **项目结构**：每个项目独立目录，便于管理和备份
- **实时同步**：文件修改实时反映到本地文件系统
- **导出功能**：基于前端实现多格式导出（PDF、DOCX、EPUB等）

### Web存储管理
- **LocalStorage**：用户偏好设置、AI API配置
- **SessionStorage**：临时会话数据、编辑状态
- **IndexedDB**：离线缓存、对话历史（可选）
- **配置加密**：敏感信息（API密钥）使用Web Crypto API加密

## 现代化UI设计系统

### 2024年极简设计架构
- **双栏响应式布局**：左侧交互区(280px) + 右侧内容区(自适应)
- **Apple Style设计语言**：清晰、内容优先、简洁三大原则
- **现代化组件系统**：基于Shadcn/ui + Radix UI + Tailwind CSS

### 设计Token系统
```typescript
// Apple风格设计系统配置
const appleDesignSystem = {
  colors: {
    // 基础色彩（2024年Apple HIG标准）
    background: '#ffffff',
    foreground: '#1d1d1f', 
    muted: '#86868b',
    border: '#e5e5e7',
    
    // 功能色彩
    primary: '#007aff',    // Apple蓝
    success: '#34c759',    // Apple绿
    warning: '#ff9500',    // Apple橙
    destructive: '#ff3b30' // Apple红
  },
  typography: {
    fontFamily: {
      sans: ['SF Pro Display', 'PingFang SC', 'system-ui'],
      mono: ['SF Mono', 'Monaco', 'Consolas', 'monospace']
    },
    fontSize: {
      xs: '12px', sm: '14px', base: '16px',
      lg: '18px', xl: '20px', '2xl': '24px',
      '3xl': '30px', '4xl': '36px'
    }
  },
  spacing: {
    xs: '4px', sm: '8px', md: '12px', lg: '16px',
    xl: '24px', '2xl': '32px', '3xl': '48px'
  }
}
```

### 现代化UI组件架构
- **Shadcn/ui核心组件**：Button、Dialog、Tabs、Textarea、ScrollArea
- **AI对话界面**：类微信设计，支持角色标识和气泡样式
- **文件管理**：Apple Finder风格目录树，支持拖拽和上下文菜单
- **编辑器**：Monaco Editor集成，支持Markdown语法高亮
- **响应式设计**：640px/768px/1024px/1280px断点适配

### 微交互设计
- **悬停效果**：150ms缓动，scale(1.02)轻微放大
- **点击反馈**：active状态scale(0.98)收缩
- **加载动画**：优雅的skeleton loading和pulse动画
- **深色模式**：支持system/light/dark三种主题切换

## 现代Web开发工具链

### 构建和部署
- **构建工具**：Vite（极速开发服务器，优秀的HMR体验）
- **代码规范**：ESLint + Prettier + TypeScript严格模式
- **包管理**：pnpm（更快的安装速度，节省磁盘空间）
- **部署平台**：Vercel / Netlify（零配置静态部署，全球CDN）

### 现代测试策略
- **单元测试**：Vitest（Vite原生支持，极快的测试执行）
- **组件测试**：React Testing Library + Jest DOM
- **E2E测试**：Playwright（现代化端到端测试）
- **测试重点**：File System Access API、AI交互、响应式布局

### 质量保证体系
- **类型安全**：TypeScript strict模式 + 严格的类型检查
- **代码质量**：ESLint规则 + 自定义规范
- **性能监控**：Web Vitals + React DevTools Profiler
- **可访问性**：axe-core自动化测试

## File System Access API实现

### Web原生文件系统集成
```typescript
// File System Access API核心实现
class FileSystemManager {
  private directoryHandle: FileSystemDirectoryHandle | null = null;
  
  // 选择项目目录
  async selectProjectDirectory(): Promise<void> {
    this.directoryHandle = await window.showDirectoryPicker();
    await this.validateProjectStructure();
  }
  
  // 验证4目录结构
  async validateProjectStructure(): Promise<boolean> {
    const requiredDirs = ['0-小说设定', '1-故事大纲', '2-故事概要', '3-小说内容'];
    for (const dir of requiredDirs) {
      try {
        await this.directoryHandle?.getDirectoryHandle(dir);
      } catch {
        await this.createDirectory(dir); // 自动创建缺失目录
      }
    }
    return true;
  }
  
  // 读取文件
  async readFile(filePath: string): Promise<string> {
    const fileHandle = await this.getFileHandle(filePath);
    const file = await fileHandle.getFile();
    return await file.text();
  }
  
  // 写入文件
  async writeFile(filePath: string, content: string): Promise<void> {
    const fileHandle = await this.getFileHandle(filePath, { create: true });
    const writable = await fileHandle.createWritable();
    await writable.write(content);
    await writable.close();
  }
}
```

### AI角色路由系统
```typescript
// 基于文件路径的智能角色路由
const AI_ROLE_MAPPING = {
  '0-小说设定': 'architect',  // 架构师：世界观构建
  '1-故事大纲': 'planner',    // 规划师：故事结构
  '2-故事概要': 'planner',    // 规划师：详细概要  
  '3-小说内容': 'writer'      // 写手：文本创作
} as const;

export const getAIRole = (filePath: string): AIRole => {
  const dirName = filePath.split('/')[0];
  return AI_ROLE_MAPPING[dirName] || 'director';
};
```

### 前端AI服务架构
```typescript
// 统一AI服务调用接口
class AIService {
  async callAI(prompt: string, role: AIRole, context: string[]): Promise<string> {
    const apiKey = this.getEncryptedApiKey();
    const systemPrompt = this.getRolePrompt(role);
    
    // 支持多AI服务商
    const response = await fetch('https://api.openai.com/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${apiKey}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: 'gpt-4',
        messages: [
          { role: 'system', content: systemPrompt },
          ...context.map(c => ({ role: 'user', content: c })),
          { role: 'user', content: prompt }
        ]
      })
    });
    
    return response.json();
  }
  
  // API密钥加密存储
  private getEncryptedApiKey(): string {
    const encrypted = localStorage.getItem('ai_api_key');
    return this.decrypt(encrypted); // 使用Web Crypto API解密
  }
}
```

## Web安全和隐私

### 现代Web安全策略
- **File System Access API权限**：用户主动授权文件系统访问权限
- **API密钥安全**：使用Web Crypto API加密存储在localStorage
- **CORS策略**：仅允许与可信AI服务提供商通信
- **CSP安全策略**：Content Security Policy防止XSS攻击
- **HTTPS强制**：生产环境强制HTTPS访问

### 隐私保护机制
- **无服务器架构**：纯前端应用，无后端数据收集
- **本地优先**：所有创作内容仅存储在用户本地文件系统
- **透明度**：开源代码，用户可完全审查数据处理逻辑
- **可选遥测**：仅收集匿名使用统计（用户可关闭）

## 现代Web部署架构

### 静态部署优势
- **零服务器成本**：纯静态资源部署，无需后端维护
- **全球CDN加速**：Vercel/Netlify自动全球分发
- **自动HTTPS**：免费SSL证书和自动续期
- **极速访问**：静态资源缓存，首次加载后几乎即时

### 部署流程自动化
```yaml
# Vercel自动部署配置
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
      - run: pnpm install
      - run: pnpm build
      - uses: vercel/action@v1
```

### PWA渐进式增强
- **Service Worker**：离线缓存，提升加载速度
- **Web App Manifest**：支持添加到桌面，原生应用体验
- **自动更新**：新版本自动推送，用户无感知更新

## Web扩展性架构

### 插件化设计
- **AI服务插件**：支持OpenAI、Claude、Gemini等多AI服务商
- **导出格式插件**：PDF、DOCX、EPUB等格式导出扩展
- **主题系统**：支持自定义颜色主题和组件样式
- **编辑器插件**：Markdown扩展、语法高亮、快捷键自定义

### 未来演进路线
- **WebRTC协作**：基于P2P的实时多人协作编辑
- **云存储集成**：可选的Google Drive、OneDrive同步
- **AI能力扩展**：图像生成、语音转文字等多模态AI
- **社区生态**：用户自定义提示词模板分享

## Web技术债务管理
- **依赖更新**：定期更新React、Vite等核心依赖
- **性能监控**：Web Vitals指标持续监控优化
- **浏览器兼容性**：确保File System Access API降级方案
- **无障碍优化**：持续改进WCAG 2.1 AA标准合规性