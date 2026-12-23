<!-- toolkit-charter: v1.0 -->
# 项目协作规范索引

> 本文件为规范载体唯一入口与唯一权威；规范全貌见下方索引，条文见各分册。
> 读面纪律：`history.md` / `retired.md` 属归档面，仅在审计 / 恢复时读，不在常规读面。

## 一、端清单

> 端名与任务 frontmatter 的 `scope` 取值共用同一套词表；保留字 `index` / `common` 不得作端名。

| 端名 | 说明 |
| --- | --- |
| src | 框架源码（`src/`） |
| build | 构建与工具链（`vite.config.ts`、`vitest.config.ts`、`scripts/`、`package.json`） |

## 二、索引

| ID | 规则 | 当前语义 | 归属 | 单一事实源 |
| --- | --- | --- | --- | --- |
| C-1 | 任务区不出现外部仓库实名 | 写 `.tasks/` 文本时：指称外部仓库一律用通用措辞（接入方仓库 / 被参考仓库），不写实名 | common | [common.md](./common.md) |
| C-2 | 路径书写与归档归一 | 写仓库引用时：用仓库根相对路径；任务进行中可留本机资源路径，归档时归一为 `<本机>/…`、`~/` 或 `%USERPROFILE%` | common | [common.md](./common.md) |
| C-3 | 单一真源 | 写枚举与工具清单时：只留一处定义；产物清单由 `scripts/manifest.mjs` 生成，不手改 | common | [common.md](./common.md)、`scripts/manifest.mjs` |
| C-4 | 测试分层 | 写测试时：核心逻辑单测、公共 API 输出契约、适配降级路径各自覆盖，统一放 `src/__tests__/` | common | [common.md](./common.md) |
| C-5 | 构建触发面 | 改 `verify` 时：只改文档 / 测试 / 变更集则跳过打包，无基准或未跟踪文件时保守构建 | common | [common.md](./common.md)、`scripts/verify.mjs` |
| C-6 | 覆盖率分层 | 采集覆盖率时：核心 `src/` 按改动行要求，适配层豁免；阈值集中一处，本地按改动面采集 | common | [common.md](./common.md)、`vitest.config.ts` |
| C-7 | 发版入口与派生 | 发版时：入口、派生同步与门禁以 AGENTS.md「本仓发版入口与派生」节为单一真源，技能与工具按此读取，不另写命令 | common | [AGENTS.md](../../AGENTS.md) |
| C-8 | 未发版边界锚点 | 判断未发版区间时：正式标签只在 dist 分发提交上，main 不另打标签；取 `origin/dist` 最新标签版本号 `X.Y.Z`，在 main 上定位提交信息为「版本：X.Y.Z」的提交，其后即未发版 | common | [AGENTS.md](../../AGENTS.md) |
| C-9 | 多面一致 | 改公共 API 时：实现、文档与契约至少两面同步，目录引用了已不存在的入口须修；细则见概念「多面一致」 | common | [common.md](./common.md) |
| C-10 | 发布面边界 | 写变更集与发布说明时：用户可见变化进用户分组，本仓开发侧变化进主日志维护者分组，不混入用户条目；两层均保留具体变化与可验证数据，只限制无价值内部信息；细则见概念「发布面边界」 | common | [common.md](./common.md) |

## 三、用法说明

- **载体形态**：本项目采用「条文式」，条文全文落在本载体分册，本载体即项目唯一规范载体。
- **本项目约定**：`scope` 取端清单的 `src` / `build`，全端通用任务写 `common`。任务区文本治理中的「跨仓库改动各自归档」与「归档块不可变」已由全局规则与 `skills/fxri-plan-task` 承载，本载体不重复。
- **读写与维护**：读面与读写判定、写入归属、语义修订与退休流程一律见全局技能 `fxri-plan-task` 的 charter-spec，本载体不另述。
