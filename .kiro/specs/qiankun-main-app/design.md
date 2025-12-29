# Design Document

## Overview

本设计文档描述基于 qiankun 的 Vue 3 微前端主应用基座的技术实现方案。采用 Vite 作为构建工具，Vue Router 4 管理路由，qiankun 负责子应用的注册和生命周期管理。

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   Main App                       │
│  ┌─────────────────────────────────────────┐    │
│  │              Header Nav                  │    │
│  │   [首页] [子应用1] [子应用2] ...         │    │
│  └─────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────┐    │
│  │           App Container                  │    │
│  │    ┌─────────────────────────────┐      │    │
│  │    │      Sub App Content        │      │    │
│  │    │    (qiankun 挂载区域)        │      │    │
│  │    └─────────────────────────────┘      │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

### 技术栈

- Vue 3.4+ (Composition API)
- TypeScript 5.x
- Vite 5.x
- Vue Router 4.x
- qiankun 2.x

### 项目结构

```
src/
├── main.ts              # 应用入口，初始化 qiankun
├── App.vue              # 根组件
├── router/
│   └── index.ts         # 路由配置
├── micro/
│   ├── apps.ts          # 子应用配置列表
│   └── index.ts         # qiankun 注册逻辑
├── components/
│   └── HeaderNav.vue    # 顶部导航组件
└── views/
    └── Home.vue         # 主应用首页
```

## Components and Interfaces

### 1. 子应用配置接口

```typescript
// src/micro/apps.ts
interface MicroApp {
  name: string;           // 子应用唯一标识
  entry: string;          // 子应用入口地址
  container: string;      // 挂载容器选择器
  activeRule: string;     // 激活路由规则
  props?: Record<string, unknown>;  // 传递给子应用的数据
}

const microApps: MicroApp[] = [
  // 示例配置，实际子应用按需添加
];

export { microApps, MicroApp };
```

### 2. qiankun 注册模块

```typescript
// src/micro/index.ts
import { registerMicroApps, start, addGlobalUncaughtErrorHandler } from 'qiankun';
import { microApps } from './apps';

export function registerApps() {
  registerMicroApps(microApps, {
    beforeLoad: (app) => {
      console.log('[qiankun] before load', app.name);
      return Promise.resolve();
    },
    afterMount: (app) => {
      console.log('[qiankun] after mount', app.name);
      return Promise.resolve();
    },
  });

  addGlobalUncaughtErrorHandler((event) => {
    console.error('[qiankun] global error:', event);
  });
}

export function startQiankun() {
  start({
    sandbox: { experimentalStyleIsolation: true },
  });
}
```

### 3. 路由配置

```typescript
// src/router/index.ts
import { createRouter, createWebHistory, RouteRecordRaw } from 'vue-router';
import Home from '@/views/Home.vue';

const routes: RouteRecordRaw[] = [
  {
    path: '/',
    name: 'Home',
    component: Home,
  },
  // 子应用路由由 qiankun 的 activeRule 接管
];

const router = createRouter({
  history: createWebHistory(),
  routes,
});

export default router;
```

### 4. 顶部导航组件

```vue
<!-- src/components/HeaderNav.vue -->
<script setup lang="ts">
import { computed } from 'vue';
import { useRouter } from 'vue-router';
import { microApps } from '@/micro/apps';

const router = useRouter();

const navItems = computed(() => [
  { name: '首页', path: '/' },
  ...microApps.map(app => ({
    name: app.name,
    path: app.activeRule,
  })),
]);

function navigate(path: string) {
  router.push(path);
}
</script>
```

### 5. 应用入口

```typescript
// src/main.ts
import { createApp } from 'vue';
import App from './App.vue';
import router from './router';
import { registerApps, startQiankun } from './micro';

const app = createApp(App);
app.use(router);
app.mount('#app');

// 注册并启动 qiankun
registerApps();
startQiankun();
```

## Data Models

### 导航项模型

```typescript
interface NavItem {
  name: string;   // 显示名称
  path: string;   // 路由路径
}
```

### 子应用配置模型

```typescript
interface MicroApp {
  name: string;
  entry: string;
  container: string;
  activeRule: string;
  props?: Record<string, unknown>;
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do.*

基于需求分析，本项目的可测试属性主要是配置验证和 UI 结构验证，属于示例测试范畴。qiankun 运行时行为依赖集成环境，不在单元测试范围内。

### Property 1: 子应用配置完整性

*For any* 子应用配置对象，必须包含 name、entry、container、activeRule 四个必填字段

**Validates: Requirements 2.1**

### Property 2: 导航项与子应用配置一致性

*For any* 已注册的子应用，导航栏中应存在对应的导航项，且路径与 activeRule 一致

**Validates: Requirements 3.1, 3.2**

## Error Handling

| 场景 | 处理方式 |
|------|----------|
| 子应用加载失败 | 通过 qiankun 的 addGlobalUncaughtErrorHandler 捕获并输出到控制台 |
| 路由不匹配 | 由 Vue Router 处理，可后续添加 404 页面 |

## Testing Strategy

### 单元测试

- 验证子应用配置文件格式正确
- 验证导航组件正确渲染应用列表
- 验证路由配置包含首页路由

### 集成测试（后续扩展）

- 子应用加载和卸载流程
- 路由切换触发子应用激活

### 测试框架

- Vitest（与 Vite 集成良好）
- @vue/test-utils（Vue 组件测试）
