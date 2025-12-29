# Implementation Plan: qiankun 微前端主应用基座

## Overview

基于 Vue 3 + Vite + qiankun 构建最小可用的微前端主应用基座，按增量方式实现项目初始化、qiankun 集成、路由配置和基础布局。

## Tasks

- [x] 1. 初始化 Vue 3 项目
  - 使用 Vite 创建 Vue 3 + TypeScript 项目
  - 配置路径别名 `@` 指向 `src` 目录
  - _Requirements: 1.1_

- [ ] 2. 集成 qiankun 微前端框架
  - [ ] 2.1 安装 qiankun 依赖
    - 安装 qiankun 包
    - _Requirements: 1.2_
  - [ ] 2.2 创建子应用配置文件
    - 创建 `src/micro/apps.ts` 定义 MicroApp 接口和配置数组
    - _Requirements: 2.1_
  - [ ] 2.3 创建 qiankun 注册模块
    - 创建 `src/micro/index.ts` 实现 registerApps 和 startQiankun 函数
    - 配置生命周期钩子和错误处理
    - _Requirements: 2.2, 2.4_

- [ ] 3. 配置路由系统
  - [ ] 3.1 安装 Vue Router
    - 安装 vue-router 包
    - _Requirements: 1.3_
  - [ ] 3.2 创建路由配置
    - 创建 `src/router/index.ts` 配置首页路由
    - _Requirements: 3.3_

- [ ] 4. 实现基础布局
  - [ ] 4.1 创建首页组件
    - 创建 `src/views/Home.vue` 作为主应用首页
    - _Requirements: 3.3_
  - [ ] 4.2 创建顶部导航组件
    - 创建 `src/components/HeaderNav.vue` 显示导航菜单
    - 从子应用配置动态生成导航项
    - _Requirements: 3.1, 3.2_
  - [ ] 4.3 更新根组件
    - 更新 `src/App.vue` 集成导航栏和子应用容器
    - 添加 id 为 `subapp-container` 的挂载点
    - _Requirements: 2.3_

- [ ] 5. 整合入口文件
  - 更新 `src/main.ts` 初始化路由和 qiankun
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 6. Checkpoint - 验证基座运行
  - 确保项目可正常启动
  - 确保导航栏正确显示
  - 确保子应用容器存在
  - 如有问题请向用户确认

## Notes

- 任务按增量方式设计，每步都可验证
- 子应用配置初始为空数组，后续按需添加
- MVP 版本不包含样式美化，聚焦核心功能
