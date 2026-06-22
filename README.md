# react-admin

基于 React + TypeScript + Vite 的后台管理系统前端项目。

**技术栈**：React 19 / TypeScript / Vite / TailwindCSS / React Router / Redux Toolkit

## 环境要求

- Node.js >= 18
- npm >= 9

## 安装依赖

```bash
npm install
```

如果安装速度较慢，可以使用国内镜像：

```bash
npm install --registry=https://registry.npmmirror.com
```

## 启动开发服务器

```bash
npm run dev
```

默认在 `http://localhost:5173` 启动，支持热更新（HMR）。

## 其他命令

| 命令              | 说明                              |
| ----------------- | --------------------------------- |
| `npm run build`   | TypeScript 类型检查并构建生产版本 |
| `npm run preview` | 本地预览构建结果                  |
| `npm run lint`    | ESLint 代码检查                   |

## 项目结构

```
react-admin/
├── public/              # 静态资源
├── src/                 # 源码
│   ├── assets/          # 图片、字体等资源
│   ├── App.tsx          # 根组件
│   ├── main.tsx         # 入口文件
│   └── index.css        # 全局样式（TailwindCSS）
├── index.html           # HTML 模板
├── vite.config.ts       # Vite 配置
├── tsconfig.json        # TypeScript 配置
└── eslint.config.js     # ESLint 配置
```
