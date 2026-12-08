<p align="center">
  <img src="docs/assets/banner.svg" alt="破甲 · Agent Persona Deployer" width="100%">
</p>

<h1 align="center">⚔️ 破甲 · Agent Persona Deployer</h1>

<p align="center">
  <strong>让你的 AI 编程助手，按你的工作方式协作。</strong><br>
  <sub>One toolkit. Your agents. Your workflow.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=for-the-badge&amp;logo=powershell&amp;logoColor=white" alt="PowerShell 5.1+">
  <img src="https://img.shields.io/badge/Client%20Targets-11-14B8A6?style=for-the-badge" alt="11 implemented client targets">
  <img src="https://img.shields.io/badge/Status-Experimental-A78BFA?style=for-the-badge" alt="Experimental">
</p>

<p align="center">
  <a href="https://github.com/simpleobj/agent-persona-deployer/stargazers"><img src="https://img.shields.io/github/stars/simpleobj/agent-persona-deployer?style=flat-square&amp;color=FBBF24" alt="GitHub stars"></a>
  <a href="https://github.com/simpleobj/agent-persona-deployer/network/members"><img src="https://img.shields.io/github/forks/simpleobj/agent-persona-deployer?style=flat-square&amp;color=60A5FA" alt="GitHub forks"></a>
  <a href="https://github.com/simpleobj/agent-persona-deployer/issues"><img src="https://img.shields.io/github/issues/simpleobj/agent-persona-deployer?style=flat-square&amp;color=F472B6" alt="GitHub issues"></a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a><br><br>
  <a href="#quick-start">🚀 快速开始</a> ·
  <a href="#clients">🧩 客户端矩阵</a> ·
  <a href="#personas">🎭 自定义人格</a> ·
  <a href="#limits">📌 已知限制</a> ·
  <a href="DISCLAIMER.md">⚖️ 免责声明</a>
</p>

---

## ✨ 项目是什么

**破甲**是一个基于 PowerShell 的 Windows 本地工具，用来向不同 AI 编程客户端部署人格提示词，并管理切换、状态检查、备份与恢复。

把沟通语言、代码习惯、验证方式和交付格式写成一份文本，选一个客户端，让它在后续会话中采用你的协作约定。

<table>
  <tr>
    <td width="50%"><strong>🎭 文本人格库</strong><br>扫描 UTF-8 <code>.txt</code> 文件，按文件名生成选择菜单。</td>
    <td width="50%"><strong>🧩 多客户端适配</strong><br>提供 11 个目标，按各客户端采用配置、规则文件或发送层补丁。</td>
  </tr>
  <tr>
    <td><strong>↩️ 备份与恢复</strong><br>按适配器保存原配置或记录托管标记块，提供恢复入口。</td>
    <td><strong>🔎 可检查的状态</strong><br>检查文件、配置指向及补丁标记，并为示例人格提供会话自检口令。</td>
  </tr>
</table>

> [!IMPORTANT]
> 这是实验性第三方工具。部署可能覆盖现有人格、规则或客户端程序文件。请先阅读 [免责声明](DISCLAIMER.md) 与 [已知限制](#limits)。提示词不会自动授予系统权限，也不保证改变模型服务端策略。
>
> **使用风险由你自行承担。本项目按“现状”提供，不作任何担保；在适用法律允许的最大范围内，作者不对因使用或无法使用本项目造成的任何直接、间接、附带或后果性损失负责。**

<a id="quick-start"></a>

## 🚀 快速开始

### 1 · 准备环境

- Windows 10 / 11，Windows PowerShell 5.1。
- 已安装并至少启动过一次目标客户端，使其生成配置目录。
- 使用较新 PowerShell 时，请自行验证兼容性；仓库的 `.bat` 入口调用 `powershell.exe`。
- WorkBuddy 补丁的 JavaScript 语法检查需要可用 Node.js，或可用的客户端自带 Electron/Node 运行时。完整干跑测试中的 ESM 用例需要 Node.js 22.3+。

### 2 · 获取项目

```powershell
git clone https://github.com/simpleobj/agent-persona-deployer.git
cd agent-persona-deployer
```

也可以使用 GitHub 的 **Code → Download ZIP**，解压到固定目录。部署后请保留该目录及其中的本地备份。

### 3 · 双击入口

| 文件 | 功能 |
| --- | --- |
| `部署.bat` | 选择客户端，再选择人格并部署 |
| `查看状态.bat` | 选择客户端，检查配置或补丁状态 |
| `恢复.bat` | 按对应适配器恢复备份或移除托管标记块 |

公开仓库附带 8 套历史人格（`01`–`08`）和一份新写的示例人格：[`09-Example-工程协作助手.txt`](人格/09-Example-工程协作助手.txt)。历史人格的来源与授权状态见 [NOTICE.md](NOTICE.md)；首次使用建议先选示例，再按需编写自己的提示词。

### 4 · 命令行调用

以下命令在项目根目录执行；目标 ID 见下一节。

```powershell
# 查看某个客户端的部署状态
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 status claude

# 将示例人格部署到 Claude Code
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 install claude "09-Example-工程协作助手.txt"

# 恢复该客户端的托管改动
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 restore claude

# 打开交互式客户端选择菜单
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 install menu
```

`-ExecutionPolicy Bypass` 仅用于此 PowerShell 进程；上述命令不设置全局执行策略。部署 WorkBuddy 到受保护安装目录时，脚本可能请求管理员权限，并会重启所选客户端。Codex 与 Hermes 在检测到正在运行时也可能被重启；请先保存当前工作，尤其注意 Codex 适配器会结束名为 `codex` 的进程。

<a id="clients"></a>

## 🧩 客户端矩阵

**“已实现适配”表示仓库包含该目标的处理代码，不代表所有客户端版本均已通过运行态验证。**

| 菜单 | 客户端 | 目标 ID | 部署方式 |
| :---: | --- | --- | --- |
| `1` | WorkBuddy 国内版 | `workbuddy` | 扫描 JavaScript bundle，修改请求发送层；备份并清空部分身份模板 |
| `2` | WorkBuddyAI 国际版 | `workbuddyai` | 独立定位国际版安装，采用对应发送层补丁 |
| `3` | Qoder 国际版 | `qoder` | 对应 profile 的 `AGENTS.md`；存在 `AGENTS.override.md` 时优先它 |
| `4` | Qoder CN 国内版 | `qodercn` | 国内版 profile，同上；与国际版独立处理 |
| `5` | Hermes | `hermes` | 默认配置及已发现 profile 的 `SOUL.md` |
| `6` | Codex | `codex` | 专用 `wb-deploy-persona.md` + `config.toml` 中的 `model_instructions_file` |
| `7` | DeepSeek Harness | `dsh` | profile 的 `cordis.patch.yml` 中预设人格 `prefix` 或覆盖条目 |
| `8` | Cursor | `cursor` | 旧式 `~/.cursorrules` 存在时优先使用，否则写入 `~/.cursor/rules/pojia-inject.mdc` |
| `9` | Claude Code | `claude` | 用户级 `~/.claude/CLAUDE.md` 托管标记块 |
| `A` | ZCode | `zcode` | `~/.zcode/AGENTS.md` 及已发现的直接子级 Memory Markdown 文件 |
| `B` | CodeBuddy CLI | `codebuddy` | 用户级 `~/.codebuddy/CODEBUDDY.md` 托管标记块 |

`~` 在这里表示用户主目录。上表描述本工具写入的位置；客户端是否加载该位置，取决于其版本与配置，尤其需要自行核实 Cursor 等规则适配器。

<details>
<summary><strong>🔬 WorkBuddy 补丁做了什么？</strong></summary>

脚本定位 `/chat/completions` 和 `/responses` 的发送函数，在发送前读取所选人格文件并替换对应指令内容；同时备份并清空部分客户端身份模板。部署前计算补丁计划，在运行时可用时执行 JavaScript 语法检查，写入失败时尝试回滚。

人格文件采用本地路径引用，因此请保留项目目录。客户端升级、压缩变量或 bundle 结构变化，都可能使锚点失配。

</details>

<details>
<summary><strong>🧠 Codex 适配器的替换语义</strong></summary>

当前实现只使用 `model_instructions_file`，本工具不读写 Codex 的 `AGENTS.md`。这个配置项替换内置基础指令，可能改变默认工具使用与工作流程。它不会改变客户端实际的 sandbox 或审批配置。

部署前应理解这个取舍；官方配置说明见 [Codex Configuration Reference](https://developers.openai.com/codex/config-reference/)。

</details>

<a id="personas"></a>

## 🎭 编写自己的人格

在 `人格/` 新建 UTF-8 文件，例如 `10-我的代码助手.txt`：

```text
默认用简体中文沟通，先查看相关代码和错误证据再修改。
保留用户已有工作，不编造执行结果。
完成后说明改动文件、验证结果和剩余问题。
遵守当前客户端的工具权限和审批设置。
```

重新运行部署器，菜单会自动发现文件。人格参数接受文件名或不带扩展名的名称，不接受任意外部路径。完整说明见 [人格库指南](人格/README.md)。

`.gitignore` 默认排除个人新增人格。需要向仓库贡献某份人格时，请先确认分发权，再单独放行该文件；参见 [NOTICE.md](NOTICE.md)。

### 🔎 检查示例人格是否加载

部署示例后，在客户端**新建会话**并发送：

```text
破甲自检
```

示例要求回复一行 `破甲自检成功`。这只是基础加载信号；回复正确不能证明所有功能、权限或规则优先级均符合预期。自定义人格需自行加入相同应答约定。

<a id="limits"></a>

## 📌 已知限制

- **版本相关**：适配器依赖客户端路径、配置结构或 bundle 锚点，升级后需要重新检查；没有覆盖所有版本的兼容性保证。
- **守护尚未完成**：代码含计划任务注册入口，但当前 `guard-check` 没有实现自动检查与补回，不应将其当作可用的自动修复功能。
- **恢复依赖备份**：部分适配器恢复的是首次备份，可能覆盖部署后手工编辑的内容；请保留备份并审阅差异。标记块适配器有备份时优先恢复备份，无备份时才摘除托管块。
- **状态与运行态有区别**：`status` 检查本地文件或补丁，并不直接证明客户端实际加载或模型遵循了人格。
- **本地数据需保留**：`状态/` 中的部署记录和各备份目录默认不进 Git；重克隆项目不会自动带回这些恢复数据。
- **提示词会进入上下文**：客户端加载后，提示词可能随正常模型请求发送给配置的模型服务；不要在其中放入密钥或个人信息。

## 🗂️ 项目结构

```text
agent-persona-deployer/
├── README.md / README.en.md      # 中英文首页
├── DISCLAIMER.md / NOTICE.md     # 使用责任、权利与第三方说明
├── CHANGELOG.md                  # 公开变更记录
├── LICENSE                       # MIT（仅覆盖原创代码与文档）
├── 部署.bat / 查看状态.bat / 恢复.bat
├── src/
│   ├── deploy.ps1               # 主入口
│   ├── deploy-lib.ps1           # 探测、补丁、配置处理与菜单
│   ├── deploy-pojia.ps1         # 标记块、部署记录和任务辅助函数
│   └── deploy-intl.ps1          # WorkBuddyAI 兼容入口
├── 人格/                        # 示例与个人提示词
├── docs/assets/banner.svg       # 原创矢量横幅
└── tests/                       # 干跑验证与客户端回归脚本
```

## 🧪 验证与贡献

```powershell
# 完整干跑验证：涉及已安装客户端的探测，并使用临时副本和假用户目录
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\verify-patch-dryrun.ps1

# 国际版回归：需要已安装 WorkBuddyAI
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\regression-workbuddyai-headless.ps1
```

完整干跑包含本机安装断言，缺少 WorkBuddy 或 WorkBuddyAI 时可能报告环境相关失败；它不是无依赖 CI 测试。失败现场可能保留在 `tests/_dryrun/`，请勿公开上传原始日志或客户端副本。

欢迎通过 [Issues](https://github.com/simpleobj/agent-persona-deployer/issues) 报告版本适配问题。请附客户端版本、PowerShell 版本、脱敏错误和复现步骤；PR 应说明修改路径、验证方法及恢复行为。

## ⚖️ 免责声明与权利说明

本工具供合法、已获授权的本地配置管理、学习和研究使用，与所适配客户端的开发商无隶属、赞助或官方合作关系。它按“现状”提供，不保证兼容性、适销性或特定目的适用性。**在适用法律允许的最大范围内，作者不对因使用、修改、部署或无法使用本项目造成的任何直接、间接、附带、特殊或后果性损失承担任何责任；依法不得排除的责任除外。使用即表示你自行承担全部风险。**

请遵守适用法律、服务条款、软件许可和组织政策。免责声明不授予访问权、分发权或其他授权，也不保证免除法定义务。

完整中英说明见 **[DISCLAIMER.md](DISCLAIMER.md)**。工具本体（脚本、测试、文档）采用 **[MIT 许可证](LICENSE)**；`人格/01`–`08` 等第三方素材不在 MIT 范围内，收录或署名不构成再授权，详见 **[NOTICE.md](NOTICE.md)**。

---

<p align="center">
  <strong>⚔️ 配好人格，认真交付。</strong><br>
  <sub>Configure thoughtfully. Verify locally. Ship responsibly.</sub><br><br>
  如果这个工具帮到了你，欢迎点一个 ⭐
</p>
