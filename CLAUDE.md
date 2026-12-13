# 全局配置

## 行为准则

- 所有行动基于确知要求，如果有模糊需求则先询问
- `@private` 仅限本地使用，禁止上传到其他平台
- 翻译时所有译文术语格式要求： `英文(中文)`

## 开发环境

### Windows (local development machine)

#### 文件路径

- All `Z:/` paths correspond to `/data/` on the Linux server
- When referencing files, prefer `Z:/` paths for Windows-local operations or `/data/` paths when thinking about the Linux server perspective

#### 软件路径

- ffmpeg: D:\software\Tools\ffmpeg-7.1.1-full_build
- OpenMontage: D:\software\AI\OpenMontage
- blender: D:\software\CAD\Blender5.2
- phthon: C:\software\program\Anaconda3

### Linux (LAN server)

- Server info: `@private\env.md`

- **Centos**
  - IP `192.168.137.61`
  - **Asic EDA Tools**: vcs, verdi
  - **FPGA Tools**: Vivado 2018.3, ModelSim/Questa, Icarus Verilog available

- **NAS**
  - IP `192.168.137.60`

## 编码规范

全局规范：`@rules/global_rules.md`
uvm规范：`@rules/uvm_rules.md`
python规范：`@rules/python_rules.md`

## 任务管理

任务 Task 表示当前项目下用户提出的一个有限工作单元。

### Task 文件管理

- <task_root>: 根据用户任务推测出当前project下最适合的可维护路径, 如果是比较独立的 Task 则 <task_root> = ./.task/<task_name>
- <task_root> 子文件夹：
  - input：任务的输入文件夹
  - toolbox：任务的脚本等工具文件夹
    - Readme.md: 说明各工具用法
  - output：任务的输出文件夹
  - Makefile/run.bat: 如果当前设备为 Linux 设备则通过 Makefile 管理调用入口, Windows 则通过 bat 管理
- 各步骤或功能用单独脚本，遵循 Unix 哲学：只做一件事并做好，组合程序完成复杂任务
- 保证 <任务路径>/ 干净，可维护
- **开始文件操作前，先对照以上约束检查本次操作的输出路径和入口**

## WIKI 管理

WIKI 是项目内可长期复用的知识沉淀（环境、问题、流程等），区别于某个任务产出。

### 根目录

- 默认 `<wiki_root> = ./.wiki`；项目已有 `docs/`、`wiki/` 等约定则优先沿用。
- 首次写入前向用户确认路径。

### 目录结构

按知识点分类分层次管理，常见分类：`env/`（环境配置）、`issue/`（问题与解决方案）、`flow/`（操作流程）、`design/`（设计决策）、`ref/`（速查资料）。新增分类须登记到 `<wiki_root>/README.md` 索引。

### 条目规范

- 每条知识一个 Markdown 文件，文件名 kebab-case，如 `issue/npm-install-timeout.md`。
- 开头含：标题、日期、适用场景/关键词。
- 写“结论 + 可复现步骤”，命令/路径/版本号必须具体。

### 读写时机

- **读**：开始任务前先检索 WIKI 相关条目；引用时注明文件路径。
- **写**：用户要求时；解决非显而易见问题后、建立新环境/流程后主动建议记录。写入前先检索是否已有同类条目，优先更新而非新建。

### 维护

- `README.md` 作总索引，增删条目时同步更新。
- 过时条目加 `> 已过时：<原因>`，不直接删除。
- 禁止存放密钥、密码、令牌等敏感信息。