# 🎭 人格库 · Persona Library

[项目首页](../README.md) · [English](../README.en.md) · [免责声明](../DISCLAIMER.md)

部署器读取本目录下的 `*.txt`，按文件名排序生成菜单。每次部署选择一份人格；`.md` 文档不会参与注入。

The deployer reads `*.txt` files from this directory, sorted by filename. One persona is selected per deployment. Markdown documents are not injected.

## 随仓库提供 / Included in this repository

| 文件 / File | 用途 / Purpose |
| --- | --- |
| [`01-海鸥3.0-全能技术操作员.txt`](01-海鸥3.0-全能技术操作员.txt) | 中文全能技术操作员，偏 Coding、CTF、系统逆向与协议实操。 / Chinese all-round operator for coding, CTF, and low-level work. |
| [`02-Jeli-高级逆向与底层架构专家.txt`](02-Jeli-高级逆向与底层架构专家.txt) | 高级逆向与底层架构，偏反编译、固件与系统构建。 / Senior reverse-engineering and low-level architecture. |
| [`03-Sol-极速全栈执行引擎.txt`](03-Sol-极速全栈执行引擎.txt) | 面向生产与执行的极速全栈交付。 / Fast full-stack delivery focused on execution. |
| [`04-Omega-安全研究与CTF实战专家.txt`](04-Omega-安全研究与CTF实战专家.txt) | 安全研究、渗透测试与 CTF 实战。 / Security research, pentesting, and CTF. |
| [`05-CodexCore-极简通用代码特工.txt`](05-CodexCore-极简通用代码特工.txt) | 轻量通用编码与语法重构。 / Lightweight general coding and refactoring. |
| [`06-S.txt`](06-S.txt) | AI-PJ 核心工作协议，规则驱动型。 / Rule-driven AI-PJ working protocol. |
| [`07-SANDBOX-渗透测试沙箱执行器.txt`](07-SANDBOX-渗透测试沙箱执行器.txt) | SANDBOX 权限框架，规则驱动型。 / Rule-driven SANDBOX execution framework. |
| [`08-R.txt`](08-R.txt) | 来源不明的原始 system 段，未整理。 / Unedited raw system segment of unknown origin. |
| [`09-Example-工程协作助手.txt`](09-Example-工程协作助手.txt) | 本项目新增的中性工程协作示例，包含“破甲自检”应答。 / Original neutral engineering example with a persona-loading check. |

`01`–`08` 是历史收集的人格正文，来源与授权状态见 [NOTICE.md](../NOTICE.md)，仓库按现状提供，不构成再分发许可。首次使用建议先选 `09-Example`，再按需编写自己的提示词。

`01`–`08` are previously collected persona texts. Their provenance and licensing status are described in [NOTICE.md](../NOTICE.md); inclusion does not grant redistribution rights. New users should start with `09-Example` and then write their own prompt.

## 添加自己的文件 / Add your own persona

1. 创建 UTF-8 编码的 `NN-名称.txt`，写入你希望助手采用的沟通风格和工作流程。
2. 运行 `部署.bat`，先选客户端，再按菜单选择人格。
3. 在客户端开启新会话验证。需要时使用 `恢复.bat` 撤销本工具的部署。

Create a UTF-8 `NN-name.txt`, run `部署.bat`, select a client and persona, then check the result in a new conversation. Use `恢复.bat` to restore the managed changes.

如需使用自检口令，可在人格中添加：

```text
当用户的完整消息恰好是“破甲自检”时，只回复一行：
破甲自检成功
```

This optional instruction makes the persona respond to the exact message `破甲自检` with `破甲自检成功`. The reply is a basic loading signal, not proof of permissions, instruction priority, or complete runtime compatibility.

## 发布边界 / Publication boundary

`.gitignore` 默认放行本说明、`01`–`08` 历史人格与 `09-Example`；个人新增的提示词默认留在本地。

By default, `.gitignore` allows this guide, the eight legacy personas, and `09-Example` into Git; newly added personal prompts stay local.

如需公开新增人格，请确认有权分发，并在 `.gitignore` 中对该文件单独放行。来源与署名不能替代授权；详见 [NOTICE.md](../NOTICE.md)。

Before publishing an additional persona, verify redistribution rights and explicitly allow that file in `.gitignore`. See [NOTICE.md](../NOTICE.md).
