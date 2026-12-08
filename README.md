# CZWL — 底板开发立创原理图工作流

汇总 **底板开发 / 底板开发2 / 底板开发3** 在「采集配电板」工程上共用的 AI 改图工作流。

## 目录

| 路径 | 内容 |
|------|------|
| `skills/` | EasyEDA Bridge、扇出、几何网表核对、立创原理图质量 |
| `agents/` | 三个底板开发实例的分工说明 |
| `project-conventions/` | 电气硬约束与改图纪律 |
| `prompts/` | 给 Cursor 等外部检查用的提示词 |
| `docs/` | 风格统一与对照老板修改等过程说明 |

## 技能

| 目录 | 用途 |
|------|------|
| `skills/easyeda-api` | Bridge、API 参考；触发：`嘉立创EDA，启动！` |
| `skills/easyeda-schematic-fanout` | 管脚短线扇出到电源地 / 网口 |
| `skills/easyeda-netlist-verify` | 改后几何网表核对 |
| `skills/lceda-schematic-quality` | 质量门禁与自检清单 |

`easyeda-api` 使用前在该目录 `npm install`（`node_modules` 未入库）。

## 本机前提

立创专业版 + `run-api-gateway` 扩展；本机跑 `skills/easyeda-api/scripts/bridge-server.mjs`（49620–49629）。
