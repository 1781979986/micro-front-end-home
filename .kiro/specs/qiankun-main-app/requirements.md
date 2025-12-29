# Requirements Document

## Introduction

基于 qiankun 微前端框架的最小可用主应用基座，使用 Vue 3 + Vite 构建，提供子应用注册和加载的核心能力。

## Glossary

- **Main_App**: 主应用基座，负责子应用的注册和加载
- **Sub_App**: 子应用，独立的微前端应用
- **App_Container**: 子应用渲染容器

## Requirements

### Requirement 1: 项目基础搭建

**User Story:** 作为开发者，我希望有一个可运行的 Vue 3 基座项目。

#### Acceptance Criteria

1. THE Main_App SHALL 使用 Vue 3 + TypeScript + Vite 初始化项目
2. THE Main_App SHALL 集成 qiankun 微前端框架
3. THE Main_App SHALL 配置 Vue Router 4 管理路由

### Requirement 2: 子应用注册与加载

**User Story:** 作为开发者，我希望能注册并加载子应用。

#### Acceptance Criteria

1. THE Main_App SHALL 提供子应用配置文件定义应用列表
2. WHEN 路由匹配子应用规则 THEN THE Main_App SHALL 加载对应子应用
3. THE Main_App SHALL 提供 App_Container 作为子应用挂载点
4. WHEN 子应用加载失败 THEN THE Main_App SHALL 在控制台输出错误信息

### Requirement 3: 基础布局

**User Story:** 作为用户，我希望有基本的页面结构。

#### Acceptance Criteria

1. THE Main_App SHALL 提供顶部导航栏显示应用列表
2. WHEN 点击导航项 THEN THE Main_App SHALL 切换到对应子应用
3. THE Main_App SHALL 提供主应用首页作为默认页面
