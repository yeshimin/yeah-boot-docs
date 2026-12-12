---
title: 代码生成
description: 按数据表生成后端 CRUD、前端页面和菜单 SQL 的入口、配置与接入方式。
---

# 代码生成

代码生成按数据表生成后端 CRUD、前端页面和菜单资源，用于跳过重复的骨架代码。产物以 ZIP 下载，不会写入服务器源码；是否接入、如何调整由项目自己决定。

## 入口与权限

管理端入口：系统管理 → 代码生成（`/system/codegen`）。菜单和接口权限由 `sql/99.append.sql` 预置，授权后可见。

| 方法 | 路径                       | 权限                        |
| ---- | -------------------------- | --------------------------- |
| GET  | `/admin/gen/tables`        | `api:admin:gen:tables`      |
| GET  | `/admin/gen/tables/config` | `api:admin:gen:config`      |
| POST | `/admin/gen/preview`       | `api:admin:gen:preview`     |
| POST | `/admin/gen/download`      | `api:admin:gen:download`    |

## 使用流程

1. 选择数据表，支持关键字搜索和分页，可多选。
2. 确认每张表的实体类名、前端域名称、页面标题、路由路径、菜单图标和字段配置。
3. 设置数据模块、业务模块、基础包名、菜单父级、接口分组和授权角色。
4. 预览生成内容，确认后下载 ZIP。
5. 按包内 `INTEGRATION.md` 拷贝代码、执行菜单 SQL，重启前后端。

## 生成配置

| 配置     | 默认               | 说明                                                              |
| -------- | ------------------ | ----------------------------------------------------------------- |
| 数据模块 | `data`             | 实体、Mapper、Repo 的输出模块；非 `data` 时生成独立的 `yeah-biz-<dataModule>` 模块 |
| 业务模块 | 由表名推导         | Service、Controller、DTO 放入 `yeah-biz-module/yeah-biz-<businessModule>` |
| 基础包名 | `com.yeshimin.yeahboot` | 生成代码的包名前缀                                            |
| 菜单父级 | 置顶级             | 从资源树选择；不选则页面 `parent_id = 0`                          |
| 接口分组 | `<业务模块>接口`   | 选择已有分组则复用；不选则在顶级新建                              |
| 授权角色 | `admin`            | 多选，写入菜单 SQL 的角色授权                                     |

字段配置决定页面和校验：列表显示、查询条件及匹配方式（`EQ` / `LIKE` / `LIKE_RIGHT`）、表单控件、必填和枚举选项。

## 生成约定

- 敏感字段（`password`、`secret`、`token`、`salt` 等）不进列表和查询，实体加 `@JsonIgnore`，前端类型不声明。
- 查询条件使用 `XxxQueryDto`，字符串默认 `LIKE`，空串不参与查询。
- 列注释中的枚举说明只保留名称作为标签，枚举值映射到下拉和列表显示。
- 前端视图为 `views/<domain>/<EntityName>View.vue`，菜单组件路径同步，避免单词组件名触发 ESLint 规则。
- 生成物对齐现有模块风格，不包含未使用的导入和日志注解。

## 产物结构

```text
<artifactId>-codegen.zip
├── backend/
│   ├── yeah-biz-common/yeah-biz-data/...      # 实体、Mapper、Repo、Mapper XML
│   ├── yeah-biz-module/yeah-biz-<module>/...  # Service、Controller、DTO、模块 pom
│   └── sql/<businessModule>-menu.sql          # 菜单与权限 SQL
├── frontend/src/...                           # api、types、views
└── INTEGRATION.md                             # 接入说明
```

`backend/` 和 `frontend/` 分别对应 `yeah-boot`、`yeah-boot-admin` 仓库根目录。

## 菜单 SQL

菜单 SQL 包含页面、按钮、接口资源和授权关系：

- 页面资源与新增、编辑、删除按钮，权限为 `view:admin:<entityVar>:*`。
- 查询、详情、新增、编辑、删除接口，权限为 `api:admin:<entityVar>:*`，并挂载到页面或按钮。
- 角色授权按生成配置写入 `sys_role_res`。

语句使用 `INSERT ... SELECT ... WHERE NOT EXISTS`，可以重复执行。页面名称超过 28 个字符会截断，避免超出 `sys_res.name` 长度。

## 分支差异

- `master`：Spring Boot 3，生成 `jakarta.*` 导入。
- `jdk8`：Spring Boot 2.7，生成 `javax.*` 导入，生成器同时兼容 Java 8 语法。

两个分支的模板独立维护，生成物跟随所在分支的技术栈。

## 使用边界

- 只支持单表，不生成关联查询、树形结构和工作流。
- 生成物只是骨架，业务校验、状态流转和事务边界按[新增业务模块](/backend/new-module)补充。
- 表结构变更后重新生成会覆盖同名文件，定制代码应独立存放或先提交再合并。
