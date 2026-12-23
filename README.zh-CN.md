# 微信历史文章 HTML 管道（`wechat-ingest`）

[English](README.md) · 简体中文

面向本项目操作者本人的本地自用管道：采集微信公众号历史文章链接，归档文章与资源包，转换为 Markdown 与 LLM 可用产物，并运行下游抽取，为个人的中国地下电子音乐图鉴及其每周活动小程序提供数据。

> [!IMPORTANT]
> **自用工作管道，不是成品产品。** 这是一个 `private` npm 包（`wechat-ingest` 0.1.0），当前默认分支是救援／开发中分支。仓库没有 release、tag、安装包或 npm 发布，也没有 `LICENSE` 文件。`docs/` 下多数内容是中文操作笔记和历史交接材料，不是用户手册。

[架构](docs/03_ARCHITECTURE.md) · [数据管道](docs/08_DATA_PIPELINE.md) · [项目地图](docs/01_PROJECT_MAP.md) · [排障](docs/11_TROUBLESHOOTING.md) · [安全与隐私](docs/13_SECURITY_PRIVACY.md) · [Issue](https://github.com/huaidj/wechathtmldownload/issues)

## 快速开始

**前置要求：** Node.js **20 或更高**（`engines.node` 为 `>=20`；`.node-version` 固定 `22.21.1`，`.nvmrc` 为 `22`，CI 覆盖 Node 20 与 22）。Python 侧的 Stage7 面向 Python 3.11。Electron 工作台和许多脚本假定使用 Windows 与 PowerShell。

```powershell
npm install
npm run build
npx tsx src/cli.ts
```

**预期的首次可见结果：** `npm run build`（`tsc -p tsconfig.json`）退出码为 0 并写出 `dist/`；不带参数运行 TypeScript CLI 会打印用法列表（26 个命令）。本次文档整理只做了只读检查，没有运行安装、构建、测试或任何管道任务，因此不声称已在干净机器上验证。

> [!NOTE]
> `package.json` 的 `npm test` 定义为 `tsx --test tests/**/*.test.ts`，但当前检出没有 `tests/` 目录。与现有代码树对应的测试入口位于 `services/weekly_activity_cloudrun/tests`、`apps/weekly_activity_miniprogram/tests` 和 `tools/stage7_rewrite/tests`，详见下文「验证」。

## 功能与数据流

```mermaid
flowchart LR
    SRC["微信公众号文章 URL<br/>或已保存 HTML"] --> CAP["采集与归档<br/>prefetch · archive · mptext<br/>本地资源保留"]
    CAP --> MD["Markdown<br/>OCR · MarkItDown<br/>清洗 / LLM 输入"]
    MD --> LLM["LLM 阶段<br/>export · finalize · 下游抽取"]
    LLM --> S7["Stage7（Python）<br/>活动 / DJ / 场地 / 城市抽取<br/>门禁 · 合并 · 校验"]
    S7 --> RAW["Source / raw SQLite<br/>不入 Git"]
    RAW --> SERV["Serving SQLite<br/>消费端只读副本"]
    SERV --> API["CloudRun weekly API"]
    API --> MINI["微信小程序"]
    S7 --> GRAPH["Atlas 图谱与向量层<br/>Neo4j staging · Qdrant · 社交证据"]
    GRAPH --> WEB["Atlas Web 前端"]
    CAP --> PCUI["Electron PCUI<br/>操作工作台"]
    MD --> PCUI
```

*简化后的运行时流程，依据原 README 与 `docs/03_ARCHITECTURE.md`、`docs/08_DATA_PIPELINE.md`。数据库、归档与外部服务不在本仓库内。*

## 谁会用到

- **这条数据线的操作者。** 用来采集操作者自行选择的文章链接、归档 HTML 与资源、产出 Markdown 与 LLM 输入、抽取活动／DJ／场地／城市／日期等结构化数据，并发布每周活动与图鉴视图。
- **在本地审阅或复用管道内部实现的开发者。**
- **不是**通用微信下载器，也不是可安装的应用：没有面向终端用户的图形界面；采集后端（mptext、Dajiala 等）、OCR、MarkItDown、LLM API Key、云服务和数据库都在仓库之外，需要另行配置。

## 仓库内容

| 区域 | 位置 | 说明 |
| --- | --- | --- |
| TypeScript 采集核心 | `src/` | 84 个受跟踪的 `.ts` 文件；CLI `src/cli.ts`（26 个命令）与历史链接 CLI `src/historyCli.ts` |
| Electron PCUI | `desktop/` | 入口 `desktop/main.mjs`；37 个受跟踪文件 |
| Stage7 Python 管道 | `tools/stage7_rewrite/` | 抽取、合并与图谱脚本；Python 测试 |
| 每周活动 API | `services/weekly_activity_cloudrun/` | 提供每周活动数据的 Node 服务 |
| 每周活动小程序 | `apps/weekly_activity_miniprogram/` | 微信小程序源码与测试 |
| 文档与操作规则 | `docs/`、`AGENTS.md` | 以中文为主；设计笔记、SSOT 与历史交接材料 |
| 合成样例 | `data/samples/README.md`、`services/weekly_activity_cloudrun/data/samples/` | 虚构／脱敏的活动、场地、manifest 与来源样例 |

## 当前状态与限制

- **分支与时间。** 默认分支是 `wip/rescue-20260605-160743`，不是 `main`。最后一个提交是 `35391d4`（2026-07-11）；最后推送时间为 2026-08-05（UTC）。仓库没有 `main` 分支。CI 工作流只在推送到 `main` 或 pull request 时触发，因此默认分支的推送不会跑 CI。
- **没有发行物。** 没有任何 release、tag；`package.json` 标记 `private: true`。只能从源码使用。
- **没有许可证。** 仓库没有 `LICENSE`／`COPYING` 文件，也没有 `license` 字段，本首页同样不新增许可证；不要默认拥有开源权利。第三方依赖沿用各自许可证。
- **自用、本地。** 配置、API Key、归档根目录、数据库和输出都不在仓库内。生产数据库可能包含真实用户标识（openid／unionid），归档的微信公众号文章属于平台版权内容——不要提交、公开或分享。参见 [docs/13_SECURITY_PRIVACY.md](docs/13_SECURITY_PRIVACY.md) 与 `EXTERNAL_ARTIFACTS_MANIFEST.md`。
- **历史文档不等于现状。** `docs/`、`reports/` 以及下文保留的 README 正文记录的是更早的运行、状态、本机路径和内部主机。可从 `docs/00_AI_README.md` 入手了解项目，但动手前请以代码为准。
- **本快照中的已知偏差（2026-12-23 核对）。** `npm test` 指向不存在的 `tests/` 目录；旧计数表（例如 50 个 package 脚本、60 个 TypeScript 测试）已与代码树不符——`package.json` 现有 238 个脚本，且没有受跟踪的 `*.test.ts` 文件。较早的文档还提到操作者本机路径和旧的克隆地址；快速开始不需要它们。
- **本次未验证：** 安装、构建、测试、Electron、微信开发者工具、CloudRun／CloudBase 部署、Neo4j／Qdrant 与真实采集都未运行。仓库中仅有的图片是 `docs/longrun-ui/weekly-miniapp/screenshots/` 下的 5 张旧每周活动小程序截图；本页未使用它们。

## 验证（仓库已定义，本次未复跑）

命令取自 `package.json`；本次文档整理未执行。

```powershell
npm run build            # tsc -p tsconfig.json
npm run test:cloudrun    # node --test services/weekly_activity_cloudrun/tests/*.test.mjs
npm run test:miniprogram # node --test apps/weekly_activity_miniprogram/tests/*.test.cjs
```

- CI（`.github/workflows/ci.yml`）在 Ubuntu 与 Windows、Node 20/22、Python 3.11 上执行 `npm run bootstrap`、重建 `better-sqlite3`、安装 `requirements-dev.txt`，然后运行 `test:cloudrun`、`test:miniprogram`、`validate:weekly-package`、`check:current-release`；触发条件为推送到 `main` 与 pull request。
- Python 测试位于 `tools/stage7_rewrite/tests/`（6 个文件）和 `tools/stage7_rewrite/weekly_atlas_bridge/tests/`（3 个文件）。`requirements-dev.txt` 未列出 `pytest`；运行前请先看 `docs/09_LOCAL_DEV_SOP.md`。
- 2026-12-23 对当前检出只读实测的计数：npm 脚本 238 个；`src/cli.ts` 中 CLI 命令 26 个；`src/` 下 `.ts` 文件 84 个；`desktop/` 下文件 37 个；prompts 16 个；profiles 4 个；小程序测试文件 17 个（其中 `*.test.cjs` 15 个），CloudRun `.test.mjs` 文件 14 个。

## 常用场景

- **查看 CLI 全貌。** 不带参数运行 `npx tsx src/cli.ts` 会打印用法列表；`docs/CLI_REFERENCE.md` 是生成的参考。
- **打开操作工作台。** `npm run start:gui` 会先构建再启动 Electron（`desktop/main.mjs`）。需要可用的 Electron／Windows 环境；本次未实际运行。
- **在本地运行每周活动 API。** `npm run weekly-api:start`；`.env.example` 使用 `PORT=8787`。它需要本地数据与配置——不要公开暴露。
- **开发每周活动小程序。** `npm run test:miniprogram` 运行 Node 测试；完整界面流程需要微信开发者工具。
- **修改代码或文档。** 不要把密钥、`.env`、数据转储和生成的 `dist/` 提交进仓库；改完 TypeScript 后运行 `npm run build`。

## 清理与回退

本项目不会全局安装任何东西。删除 `node_modules/` 与 `dist/` 即可移除本地依赖与构建产物；自行创建的归档或产物目录请自行清理。没有安装器、迁移或升级路径。要撤销某次文档提交，用 Git 回退即可。

## 帮助与贡献

- **延伸阅读：** [docs/00_AI_README.md](docs/00_AI_README.md)（入门）、[docs/01_PROJECT_MAP.md](docs/01_PROJECT_MAP.md)、[docs/03_ARCHITECTURE.md](docs/03_ARCHITECTURE.md)、[docs/08_DATA_PIPELINE.md](docs/08_DATA_PIPELINE.md)、[docs/11_TROUBLESHOOTING.md](docs/11_TROUBLESHOOTING.md)、[docs/09_LOCAL_DEV_SOP.md](docs/09_LOCAL_DEV_SOP.md)、[docs/CONFIGURATION.md](docs/CONFIGURATION.md)、[docs/RUNBOOK.md](docs/RUNBOOK.md)。多数为中文。
- **寻求帮助：** 在 [huaidj/wechathtmldownload/issues](https://github.com/huaidj/wechathtmldownload/issues) 提交 issue。请附上提交号、Node／Python 版本、准确命令和报错文本。不要贴出凭据、Cookie、`.env` 内容、原始归档、SQLite 数据库或个人信息。
- **贡献：** 仓库没有 `CONTRIBUTING.md`。欢迎 issue 与 pull request；由于默认分支是个人救援分支，较大改动请先开 issue 确认范围。请把源码、生成产物与文档分开提交。
- **许可与致谢：** 本仓库未声明许可证（见上）；不要假定拥有开源权利。Node、TypeScript 与 Python 依赖沿用各自许可证。© 2026 坏DJ。

---

## 历史 README 正文（保留原文）

> **这是档案，不是当前操作说明。** 原 README 正文从 2026-05-19 的活动记录起，连同早期参考章节与生成计数，按原样保留在 [README.md](README.md) 末尾，以免丢失工作记录。其中部分命令、计数和状态已经过时（例如 `npm test` 现在指向不存在的 `tests/` 目录，脚本与测试计数也已变化）；它提到的本机路径、报告和主机属于更早的操作者运行。当前事实请看上面的章节。英文原文未翻译。
