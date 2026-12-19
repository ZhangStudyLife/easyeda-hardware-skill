# EasyEDA Hardware

让支持 Agent Skills 的编程助手通过桌面 CLI 使用嘉立创 EDA 专业版与 EasyEDA Pro，从原理图排版、PCB 布局试布，到铺铜、丝印和生产文件复核。

## 复制给 Agent 即可安装

在有联网和本地文件写入权限的 Agent 里发送下面整段话。无需提前下载仓库。

```text
请帮我安装 https://github.com/ZhangStudyLife/easyeda-hardware-skill 的 v1.0.0 版。仓库根目录就是 Skill，请将完整目录安装为 easyeda-hardware。Codex 用 ~/.agents/skills，Claude Code 用 ~/.claude/skills，其他 Agent 请先确认自己的用户级 Skill 目录。优先用 git clone --branch v1.0.0 --depth 1，没有 Git 就下载对应标签的源码包并去掉外层目录。已有同名目录时先检查版本，不覆盖本地修改。验证 SKILL.md、references 和 scripts 完整，运行适合本机的只读探测脚本。告诉我安装位置、检测结果和如何启用。不要安装或启动 EDA，不修改我的工程。
```

安装后新开一个会话。Codex 可以输入 `$easyeda-hardware`，Claude Code 可以输入 `/easyeda-hardware`。第一次建议先做只读检查。

```text
使用 easyeda-hardware 检查本机嘉立创 EDA 专业版或 EasyEDA Pro 的安装情况。
请读取随附的原理图规范和 PCB 规范，说明开始新板前还需要确认哪些参数。不要打开或修改工程。
```

**安装 Skill 和安装 EDA 是两件事。** 没找到客户端时，仍可读规范和规划设计。实际操作工程需要支持 CLI 的专业版桌面客户端。可从 [嘉立创 EDA](https://lceda.cn/page/download) 或 [EasyEDA Pro](https://easyeda.com/page/download) 获取。命令和接口以本机版本的帮助为准。

## 设计流程

| 阶段 | Agent 会做什么 |
| --- | --- |
| 开工 | 从已有资料提取约束，集中确认板框、层数、圆角、安装孔、供电和接口 |
| 原理图 | 按功能分区，核对封装、局部接线、渲染、网表和 ERC |
| PCB 布局 | 默认双层、正面安装、圆角、嘉立创经济型工艺。空间和电气性能允许时优先 0603、0805 |
| 试布 | 每轮在独立副本中实际试布。只要求布局时，正式板保留原有布线状态 |
| 布线 | 检查电源环路、地回流、去耦、晶振、SPI、USB、敏感信号和铺铜连通性 |
| 丝印 | 默认隐藏位号，保留外框、极性与方向。标注脚序、电压范围，背面添加板名、版本和功能 |
| 验收 | 核对 DRC、实际制造约束及 Gerber 方向，区分仿真结果和实板验证 |

单板明确要求优先。不会默认添加个人 Logo、启动独立审查 Agent 或为每块板生成完整仿真报告。仿真工具、器件模型和实测设备需另行准备。

## 示例任务

```text
请用 easyeda-hardware 给当前工程做第一版布局。先整理已知约束，再一次问清缺失项。
优先检查开关电源、晶振和 SPI 外设。在副本中试布并调整布局，正式板只交付布局。
```

## 手动安装与维护

仓库根目录含 [SKILL.md](SKILL.md)、[原理图规范](references/schematic-style.md)、[PCB 规范](references/pcb-design.md) 和 [探测脚本](scripts/)。请保留目录结构。选择对应的安装命令即可。

**[Codex](https://developers.openai.com/codex/skills/)**

```sh
git clone --branch v1.0.0 --depth 1 https://github.com/ZhangStudyLife/easyeda-hardware-skill.git ~/.agents/skills/easyeda-hardware
```

**[Claude Code](https://code.claude.com/docs/en/skills)**

```sh
git clone --branch v1.0.0 --depth 1 https://github.com/ZhangStudyLife/easyeda-hardware-skill.git ~/.claude/skills/easyeda-hardware
```

Windows PowerShell 用户请将目标路径写成 `"$HOME/.agents/skills/easyeda-hardware"` 或 `"$HOME/.claude/skills/easyeda-hardware"`。安装后确认目标目录的下一层直接是 `SKILL.md`。在该目录运行只读检测。

| 系统 | 命令 |
| --- | --- |
| Windows PowerShell | `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\detect-easyeda-cli.ps1 --text` |
| macOS / Linux | `bash scripts/detect-easyeda-cli.sh --text` |

固定标签安装不会自动更新。升级时让 Agent 检查本地差异、读取新版本变更并切换到指定标签。卸载时先确认目录属于本 Skill 并备份个人修改，再移除该目录。无需删除 EDA 或工程文件。

## 来源与许可

基于 [easyeda/easyeda-cli-skill](https://github.com/easyeda/easyeda-cli-skill) 的社区增强版。保留上游 CLI 操作说明和跨平台探测脚本，增加中文硬件设计规范、独立技能名称与安装流程。按 [Apache License 2.0](LICENSE) 分发。
