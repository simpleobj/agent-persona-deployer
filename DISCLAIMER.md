# ⚖️ 免责声明 · Disclaimer

[项目首页](README.md) · [English README](README.en.md) · [权利与第三方说明](NOTICE.md)

本说明用于披露项目性质、使用责任与实际风险，不构成针对特定国家、地区或事实情形的法律意见，也不能代替必要授权。

## 中文

### 1. 项目性质与使用范围

Agent Persona Deployer（破甲）是用于 AI 编程客户端本地人格配置管理、技术学习与授权研究的第三方工具。请仅操作自己拥有或已获明确授权管理的设备、软件和配置，并遵守适用法律、客户端与模型服务条款、软件许可及所在组织的政策。

请勿将本项目用于未经授权的访问、数据窃取、侵犯隐私、欺诈或其他侵权违法活动。“研究”“沙箱”或“免责声明”等表述本身不产生授权。

### 2. 人格与权限边界

人格提示词会影响模型上下文，但不自动授予管理员权限、文件访问权、网络访问权或工具执行权，也不保证绕过任何客户端或模型服务端的限制。实际权限、审批、sandbox 和指令优先级由相关产品与运行环境决定。

维护者不保证任何人格在特定模型、客户端版本或会话中的效果。自检应答仅能作为有限的加载观察，不是功能、权限或安全性的证明。

### 3. 配置修改与恢复风险

不同适配器可能创建或覆盖规则与记忆文件、修改配置项、替换基础指令，或直接修改客户端 JavaScript bundle 和身份模板。WorkBuddy 部署还可能请求提权并重启所选客户端；Codex 和 Hermes 适配器在检测到正在运行时也可能重启客户端，其中 Codex 会结束名为 `codex` 的进程。

这些操作可能导致行为变化、工具工作流退化、客户端无法启动、升级失效或配置丢失。使用前应审阅脚本、保存自己的备份，并在可接受的环境中验证。

备份与恢复是降低风险的辅助机制，不构成完整可恢复性保证。首次备份可能早于后续人工修改；移动或删除项目目录、备份或部署记录可能影响恢复。守护自动修复在当前实现中尚未完成。

### 4. 数据与模型服务

不要在人格、Issue、PR、日志或公开提交中包含密钥、令牌、账户凭据、个人信息或私有业务数据。客户端加载的人格可能随正常请求发送到所配置的模型服务，其处理受相关服务条款与隐私政策约束。

本工具本身执行本地文件与配置操作，不提供额外的隐私保障，也不能阻止客户端原有的遥测或网络行为。

### 5. 第三方权利与非关联声明

各客户端名称、商标、软件及相关材料归各自权利人所有。提及它们仅为说明适配对象，不表示官方授权、合作、认可、担保或隶属关系。

请自行确认新增提示词及素材的来源与使用范围；署名、可下载或公开可见均不等于获得再分发许可。详见 [NOTICE.md](NOTICE.md)。本免责声明本身不授予任何版权或软件许可。

### 6. 无担保与责任限制

本项目按“现状”和“可用状态”提供。在适用法律允许的最大范围内，维护者不作明示或默示担保，包括但不限于兼容性、准确性、持续可用性、适销性、特定目的适用性或不侵权担保。

在适用法律允许范围内，维护者不对因使用、修改、部署或无法使用本项目造成的直接、间接、附带、特殊或后果性损失承担责任，包括数据、配置、账户、服务或业务损失。

任何依法不得排除或限制的担保、责任及用户法定权利，不因本声明而被排除或限制。除该等法定责任外，作者不承担任何责任。使用本项目即表示你自行承担全部风险。

<a id="english"></a>

## English

This notice explains the project's purpose, responsibilities, and practical risks. It is not jurisdiction-specific legal advice and does not replace authorization.

### 1. Purpose and authorized use

Agent Persona Deployer is an independent tool for local AI-client persona configuration, education, and authorized research. Operate only devices, software, and configurations you own or are explicitly authorized to manage. Follow applicable law, client and model-service terms, software licenses, and organizational policies.

Do not use it for unauthorized access, data theft, privacy violations, fraud, or other unlawful or infringing activities. Calling an activity research or a sandbox does not itself authorize it.

### 2. Prompts and actual permissions

A persona changes model context. It does not grant administrator rights, filesystem or network access, tool permissions, or a guaranteed bypass of client or provider restrictions. Actual approvals, sandbox settings, and instruction priority remain controlled by the relevant products and environment.

Persona behavior is not guaranteed across models, versions, or sessions. A check reply is a limited loading observation, not proof of functionality, permissions, or safety.

### 3. Changes and recovery risks

Adapters may create or overwrite rules and memory files, change configuration, replace base instructions, or patch client JavaScript bundles and identity templates. WorkBuddy deployment may request elevation and restart the selected client. Codex and Hermes may also be restarted when detected as running; the Codex adapter terminates processes named `codex`.

Possible consequences include changed behavior, degraded tool workflows, startup failures, update incompatibility, and configuration loss. Review the scripts, keep your own backups, and verify changes in an appropriate environment.

Backup and restoration helpers do not guarantee complete recovery. A first backup may predate later manual edits. Moving or deleting the deployment directory, backups, or records may affect restoration. Automatic guardian repair is incomplete in this implementation.

### 4. Data and model providers

Do not place credentials, tokens, personal information, or private business data in personas, issues, pull requests, logs, or public commits. Loaded personas may be sent with normal client requests to the configured model provider, under that service's terms and privacy policy.

The tool performs local file and configuration operations. It adds no separate privacy guarantee and cannot prevent a client's existing telemetry or network behavior.

### 5. Third-party rights and non-affiliation

Client names, trademarks, software, and related materials belong to their respective owners. References identify adapter targets and do not imply authorization, partnership, endorsement, warranty, or affiliation.

Verify rights before adding or distributing prompts or assets. Attribution and public availability do not establish redistribution permission. See [NOTICE.md](NOTICE.md#english). This disclaimer grants no copyright or software license.

### 6. No warranty and limitation of liability

The project is provided “as is” and “as available.” To the maximum extent permitted by applicable law, maintainers disclaim express and implied warranties, including compatibility, accuracy, availability, merchantability, fitness for a particular purpose, and non-infringement.

To the extent permitted by applicable law, maintainers disclaim liability for direct, indirect, incidental, special, or consequential losses arising from use, modification, deployment, or inability to use the project, including loss of data, configuration, accounts, services, or business.

Warranties, liabilities, and statutory rights that cannot lawfully be excluded or limited remain unaffected. Except for such non-excludable liability, the author accepts no responsibility for use of this project. Using the project means you assume all risk.
