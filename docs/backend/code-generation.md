---
title: 代码生成
description: 管理后台代码生成入口、生成配置、ZIP 产物结构与菜单 SQL 接入说明。
---

# 代码生成

代码生成把已有数据表转换为后端 CRUD 和前端管理页面骨架，用于减少重复编码。它是开发提效工具，产物以 ZIP 下载，不会直接写入服务器源码，接入方式和后续调整由使用方负责。

## 入口与权限

管理端入口为“系统管理 → 代码生成”（`/system/codegen`）。页面与接口权限由 `sql/99.append.sql` 预置，授权对应角色后可见。

| 接口 | 方法 | 权限标识 | 说明 |
| --- | --- | --- | --- |
| `/admin/gen/tables` | GET | `api:admin:gen:tables` | 分页查询可生成的表 |
| `/admin/gen/tables/config` | GET | `api:admin:gen:config` | 查询单表默认配置（`tableName` 参数） |
| `/admin/gen/preview` | POST | `api:admin:gen:preview` | 生成文件预览 |
| `/admin/gen/download` | POST | `api:admin:gen:download` | 下载 ZIP 代码包 |

## 使用流程

1. 选择数据表：支持关键字搜索和分页，可一次选择多张表。
2. 逐表确认配置：实体类名、前端域名称、页面标题、路由路径、菜单图标和字段配置。
3. 设置公共配置：数据模块、业务模块、基础包名、作者、是否生成前端、菜单父级、菜单排序、接口分组和授权角色。
4. 预览文件内容，确认后下载 ZIP。
5. 按包内 `INTEGRATION.md` 拷贝代码、执行菜单 SQL，然后重启前后端。

## 公共配置

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| 数据模块 `dataModule` | `data` | 实体、Mapper、Repo 的输出模块；非 `data` 时额外生成 `yeah-biz-<dataModule>` 模块与 pom |
| 业务模块 `businessModule` | 由表名推导 | Service、Controller、DTO 输出到 `yeah-biz-module/yeah-biz-<businessModule>` |
| 基础包名 `basePackage` | `com.yeshimin.yeahboot` | 生成代码的包名前缀 |
| 作者 `author` | 生成器配置 | 写入类注释 |
| 生成前端 `generateFrontend` | 开启 | 关闭时只输出 backend |
| 菜单父级 `menuParentName` | 置顶级 | 从资源树选择；不选则页面 `parent_id = 0` |
| 菜单排序 `menuSort` | `100` | 同级菜单排序值 |
| 接口分组 `apiGroupName` | `<业务模块>接口` | 选择已有分组则复用；不选则在顶级新建 |
| 授权角色 `roleCodes` | `admin` | 多选，写入菜单 SQL 的角色授权 |

## 字段配置

| 配置 | 说明 |
| --- | --- |
| `label` | 表单、表头和查询条件使用的显示名；列注释里的枚举说明会被剥离 |
| `component` | 表单控件：`input`、`textarea`、`input-number`、`select`、`switch`、`date-picker`、`datetime-picker` |
| `required` | 是否必填，生成 `@NotNull` / `@NotBlank` |
| `listVisible` | 是否出现在列表 |
| `queryVisible` / `queryType` | 是否作为查询条件，以及 `EQ` / `LIKE` / `LIKE_RIGHT` 匹配方式 |
| `enumOptions` | 从列注释解析的枚举选项，前端下拉和列表标签共用 |

生成时遵循以下约定：

- 敏感字段（`password`、`secret`、`token`、`salt` 等）默认不进列表和查询，实体加 `@JsonIgnore`，前端类型不声明。
- 查询条件统一使用 `XxxQueryDto`，字符串默认 `LIKE`，空串不参与查询。
- 前端视图输出为 `views/<domain>/<EntityName>View.vue`，菜单 `component` 同步为该路径，避免单词组件名触发 ESLint 规则。
- 生成物不包含未使用的导入和 `@Slf4j`，风格对齐现有 `SysUser`、`SysRes` 模块。

## 产物结构

```text
<artifactId>-codegen.zip
├── backend/
│   ├── yeah-biz-common/yeah-biz-data/...          # 实体、Mapper、Repo、Mapper XML
│   ├── yeah-biz-module/yeah-biz-<module>/...      # Service、Controller、DTO、模块 pom
│   └── sql/<businessModule>-menu.sql              # 菜单与权限 SQL
├── frontend/
│   └── src/
│       ├── api/<domain>.ts
│       ├── types/<domain>.ts
│       └── views/<domain>/<EntityName>View.vue
└── INTEGRATION.md                                 # 接入说明
```

`backend/` 与 `frontend/` 下的路径分别对应 `yeah-boot` 和 `yeah-boot-admin` 仓库根目录，可以直接覆盖拷贝。

## 菜单 SQL

`sql/<businessModule>-menu.sql` 会生成：

- 页面资源（`type = 2`）和新增、编辑、删除按钮（`type = 3`）。
- 查询、详情、新增、编辑、删除接口资源（`type = 4`），权限标识形如 `api:admin:<entityVar>:query`。
- 接口挂载：查询、详情挂到页面，新增、编辑、删除挂到对应按钮。
- 角色授权：按配置的 `roleCodes` 写入 `sys_role_res`。

语句统一使用 `INSERT ... SELECT ... WHERE NOT EXISTS`，可以重复执行；页面名称超过 28 个字符会截断，避免超出 `sys_res.name` 长度。

## 分支差异

- `master`：Spring Boot 3，生成 `jakarta.*` 导入。
- `jdk8`：Spring Boot 2.7，生成 `javax.*` 导入，生成器本体同时适配 Java 8 语法。

两个分支的模板独立维护，切换分支后生成物会跟随对应技术栈。

## 使用边界

- 只支持单表，不生成关联查询、树形结构和工作流。
- 生成物是骨架，业务校验、状态流转和事务边界仍需按[新增业务模块](/backend/new-module)补充。
- 表结构变更后重新生成会覆盖同名文件，业务定制代码应放在独立文件，或先提交再合并生成结果。
