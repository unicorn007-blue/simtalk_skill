# SimTalk Skill

面向 Siemens Plant Simulation 的 AI 建模技能，帮助你编写 **SimTalk 2.0** 方法、审查控制逻辑、分析仿真异常，并在可读取的 `.psfm` 模型中定位和修改对象。

例如，一条合流线在下游解除堵塞后仍然不走车。你可以让 AI 沿着入口控制、放行条件和状态复位逐步排查，标出相关方法和属性，再设计一个能复现问题的最小测试场景。

[安装](#安装) · [使用示例](#使用示例) · [工作原理](#工作原理) · [更新](#更新) · [参考资料](#参考资料)

## 适用场景

| 你想解决的问题 | 建议提供的资料 | 可以要求 AI 交付的结果 |
| --- | --- | --- |
| 编写设备控制方法 | 软件版本、对象类型、触发位置、输入输出 | SimTalk 2.0 代码、挂载位置、API 依据 |
| 排查停流、死锁或重复派单 | 相关方法、设备状态、异常前后的事件记录 | 条件分析、可疑位置、复现步骤 |
| 审查调度策略 | 业务规则、任务表、资源占用与释放时点 | 规则与实现的差异、边界工况、回归用例 |
| 修改文件夹模型 | 可访问的 `.psfm` 目录、目标框架、允许修改的范围 | 对象引用关系、修改清单和验证结果 |
| 统一团队建模规范 | 现有代码、数据表定义、项目约定 | 命名、数据类型和表结构建议 |

## 安装

本仓库包含一个 [SKILL.md](SKILL.md) 入口和配套的参考资料。请保留完整目录结构。以下示例使用 Codex，其他支持 `SKILL.md` 的客户端可按各自的技能目录规则安装。

### Windows · PowerShell

```powershell
git clone https://github.com/unicorn007-blue/simtalk_skill.git "$HOME\.codex\skills\plantsimulation-unicorn"
```

### macOS / Linux

```bash
git clone https://github.com/unicorn007-blue/simtalk_skill.git "$HOME/.codex/skills/plantsimulation-unicorn"
```

安装后重新打开客户端或开始新会话，检查技能列表中是否出现 `plantsimulation-unicorn`。这是技能的内部调用名，GitHub 仓库名是 `simtalk_skill`。

> 已经安装过同名技能时，先检查 [更新](#更新) 一节中的远程地址和本地改动。不要直接覆盖已有目录。

## 使用示例

在 Codex 中输入 `$plantsimulation-unicorn`，再描述任务。写清 **Plant Simulation 版本、对象路径、触发条件和预期行为**，可以减少版本与上下文歧义。

### 1. 编写双入口合流控制

```text
$plantsimulation-unicorn
使用 Plant Simulation 2404。输送线 A、B 合流到 C。
只有一侧有车时直接放行，两侧同时有车时交替放行。
C 堵塞时保留当前优先权，实际交接成功后再切换。
请给出 SimTalk 2.0 方法、需要新增的属性和方法挂载位置，
并列出单侧来车、双侧竞争、堵塞恢复三个测试场景。
```

### 2. 排查模型停流

```text
$plantsimulation-unicorn
读取当前工作区的 .psfm 模型，先不要修改文件。
升降机已到达目标层，下游辊床为空，但车辆没有移出。
请沿到位反馈、交接许可、任务状态和资源释放检查相关方法。
区分已从代码确认的事实和需要运行模型验证的假设。
```

### 3. 检查不同版本的 API

```text
$plantsimulation-unicorn
我的模型在读取 EventController.StartDate 时提示标识符未知。
请对照目标版本帮助，说明如何获取仿真基准日期、已运行时间
和当前绝对仿真时间，并注明各属性的类型和依据。
```

## 工作原理

1. **检查语法和对象接口。** 优先读取 SimTalk 2.0 语法速查表及常用对象 API 索引。
2. **按需查阅帮助。** 对于传感器回调、3D 图形、特殊对象等问题，通过知识库索引定位具体章节。
3. **说明依据与限制。** 生成代码时列出关键 API 的来源。查不到的属性或方法应标明待核实，并说明还缺什么资料。

### 本地实践中整理的易错点

| 问题 | 建议写法 |
| --- | --- |
| 判断两个值不相等 | 使用 `/=`。`~=` 表示近似相等 |
| 处理 `switch` 未匹配的分支 | 使用 `else` |
| 自定义方法没有返回值 | 省略返回类型声明。内置函数与回调请核对各自签名 |
| 读取事件控制器的基准日期 | 对照目标版本帮助确认 `Date` 等属性，避免直接套用其他版本的名称 |

仓库附带的帮助资料对应 **Plant Simulation 2504**。使用 2404、16.1 等版本时，请提供目标版本及必要的帮助截图或报错原文。代码审查可以在文件层面进行，实际运行验证还需要可用的 Plant Simulation 环境及相应授权。

## 更新

以 Windows PowerShell 为例，先检查当前目录关联的仓库以及是否有未提交的修改。

```powershell
$skill = Join-Path $HOME ".codex\skills\plantsimulation-unicorn"
git -C $skill remote -v
git -C $skill status --short
```

确认 `origin` 指向 `unicorn007-blue/simtalk_skill`，且已保存自己的改动后，执行以下命令。

```powershell
git -C $skill pull --ff-only origin main
```

如果安装目录仍然指向其他仓库，请先备份本地定制内容，再决定是否切换来源。

## 参考资料

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 技能入口、工作流程与代码审查要求 |
| [SimTalk 2.0 语法速查](references/simtalk-syntax-quick-ref.md) | 参数、类型、运算符、分支和循环 |
| [对象 API 索引](references/simtalk-api-index.md) | 常用对象的属性、方法与版本提示 |
| [建模规范](references/modeling-standards.md) | 命名、数据表结构和方法组织 |
| [知识库地图](references/knowledge-base-map.md) | 按对象和主题查找帮助章节 |
| [Plant Simulation 2504 帮助资料](knowledge_base/pts_help_2504/) | 详细的对象、SimTalk 与 3D 参考资料 |

本项目基于 [zheng-h-4 的上游项目](https://github.com/zheng-h-4/plantsim-copilot-in-vscode) 整理和维护。欢迎通过 [Issues](https://github.com/unicorn007-blue/simtalk_skill/issues) 反馈版本差异。请附软件版本、最小复现代码和报错信息，并移除内部路径及敏感生产数据。
