<p align="center">
  <img src="docs/assets/banner.svg" alt="破甲 · Agent Persona Deployer" width="100%">
</p>

<h1 align="center">⚔️ Agent Persona Deployer · 破甲</h1>

<p align="center">
  <strong>Make your AI coding assistants work the way you do.</strong><br>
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
  <a href="README.md">简体中文</a> · <strong>English</strong><br><br>
  <a href="#quick-start">🚀 Quick Start</a> ·
  <a href="#clients">🧩 Client Matrix</a> ·
  <a href="#personas">🎭 Your Personas</a> ·
  <a href="#limits">📌 Known Limits</a> ·
  <a href="DISCLAIMER.md#english">⚖️ Disclaimer</a>
</p>

---

## ✨ What is this?

**Agent Persona Deployer**, also called **破甲 (Pojia)**, is a local PowerShell toolkit for Windows. It deploys persona prompts to AI coding clients and provides switching, status inspection, backups, and restoration.

Put your preferred communication style, coding practices, verification habits, and delivery format into a text file, then select a client and deploy it.

<table>
  <tr>
    <td width="50%"><strong>🎭 Text-based personas</strong><br>UTF-8 <code>.txt</code> files become menu entries, sorted by filename.</td>
    <td width="50%"><strong>🧩 Multiple adapters</strong><br>11 client targets using configuration, rule files, or request-layer patches.</td>
  </tr>
  <tr>
    <td><strong>↩️ Backups and restoration</strong><br>Adapter-specific original-file backups or managed-block removal.</td>
    <td><strong>🔎 Inspectable state</strong><br>Local configuration and patch checks, plus a conversation check for the example persona.</td>
  </tr>
</table>

> [!IMPORTANT]
> This is an experimental third-party tool. Deployment may overwrite existing instructions, rules, or application files. Read the [disclaimer](DISCLAIMER.md#english) and [known limits](#limits). A prompt does not grant system permissions or guarantee changes to model-provider policies.
>
> **Use at your own risk. The project is provided “as is” without warranties. To the maximum extent permitted by applicable law, the author accepts no liability for any direct, indirect, incidental, or consequential loss arising from use or inability to use the project.**

<a id="quick-start"></a>

## 🚀 Quick start

### 1 · Requirements

- Windows 10 / 11 and Windows PowerShell 5.1.
- The target client installed and launched at least once to create its configuration directory.
- Verify newer PowerShell versions yourself. The batch launchers invoke `powershell.exe`.
- WorkBuddy JavaScript syntax checks require a usable Node.js runtime or a supported bundled Electron/Node runtime. The full dry-run suite's ESM cases require Node.js 22.3+.

### 2 · Download

```powershell
git clone https://github.com/simpleobj/agent-persona-deployer.git
cd agent-persona-deployer
```

Alternatively, select **Code → Download ZIP** on GitHub and extract it to a stable location. Keep the deployment directory and its local backups after use.

### 3 · Run a launcher

| File | Action |
| --- | --- |
| `部署.bat` | Select a client, select a persona, and deploy |
| `查看状态.bat` | Inspect configuration or patch state |
| `恢复.bat` | Restore an adapter's backups or remove managed blocks |

The repository includes eight legacy personas (`01`–`08`) and an original neutral example: [`09-Example-工程协作助手.txt`](人格/09-Example-工程协作助手.txt). Provenance and licensing status are described in [NOTICE.md](NOTICE.md). New users should start with the example and then write their own prompt.

### 4 · Use the command line

Run these from the project root. Target IDs are listed below.

```powershell
# Inspect a target
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 status claude

# Deploy the included example to Claude Code
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 install claude "09-Example-工程协作助手.txt"

# Restore managed changes
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 restore claude

# Open the interactive target menu
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\deploy.ps1 install menu
```

`-ExecutionPolicy Bypass` applies to this PowerShell process; these commands do not change the global execution policy. WorkBuddy deployment may request elevation for protected installation directories and restarts the selected client. Codex and Hermes may also be restarted when detected as running. Save your work first; the Codex adapter terminates processes named `codex`.

<a id="clients"></a>

## 🧩 Client matrix

**An implemented adapter does not mean every version of that client has passed runtime verification.**

| Menu | Client | Target ID | Deployment method |
| :---: | --- | --- | --- |
| `1` | WorkBuddy, China | `workbuddy` | JavaScript request-layer patches; backs up and clears selected identity templates |
| `2` | WorkBuddyAI, international | `workbuddyai` | Separate installation detection and corresponding request-layer patches |
| `3` | Qoder, international | `qoder` | Profile `AGENTS.md`, preferring an existing `AGENTS.override.md` |
| `4` | Qoder CN | `qodercn` | China profile, handled separately from the international target |
| `5` | Hermes | `hermes` | `SOUL.md` in the default configuration and discovered profiles |
| `6` | Codex | `codex` | Dedicated `wb-deploy-persona.md` and `model_instructions_file` in `config.toml` |
| `7` | DeepSeek Harness | `dsh` | Persona `prefix` or preset override in profile `cordis.patch.yml` |
| `8` | Cursor | `cursor` | Existing legacy `~/.cursorrules`, otherwise `~/.cursor/rules/pojia-inject.mdc` |
| `9` | Claude Code | `claude` | Managed block in user-level `~/.claude/CLAUDE.md` |
| `A` | ZCode | `zcode` | `~/.zcode/AGENTS.md` and discovered direct-child Memory Markdown files |
| `B` | CodeBuddy CLI | `codebuddy` | Managed block in user-level `~/.codebuddy/CODEBUDDY.md` |

`~` means the user's home directory. This table describes where the tool writes. Whether a client loads that location depends on its version and settings; verify rule adapters such as Cursor yourself.

<details>
<summary><strong>🔬 What does the WorkBuddy patch change?</strong></summary>

The script locates `/chat/completions` and `/responses` send functions and inserts code that reads the selected persona file before sending, replacing the corresponding instruction content. It also backs up and clears selected identity templates.

It computes a patch plan before writing, checks JavaScript syntax when a runtime is available, and attempts rollback if writing or validation fails. Keep the persona at its deployment path. Client updates and bundle changes may invalidate the patch anchors.

</details>

<details>
<summary><strong>🧠 Codex instruction replacement</strong></summary>

The adapter uses only `model_instructions_file` and does not read or write Codex `AGENTS.md`. This setting replaces built-in base instructions and may affect default tool workflows. It does not change actual sandbox or approval settings.

Understand this tradeoff before deploying. See the official [Codex Configuration Reference](https://developers.openai.com/codex/config-reference/).

</details>

<a id="personas"></a>

## 🎭 Add your own persona

Create a UTF-8 file such as `人格/10-My-Assistant.txt`:

```text
Use clear, concise English.
Inspect relevant files and error evidence before making changes.
Preserve existing user work and never invent execution results.
Report changed files, verification results, and remaining limitations.
Respect the client's tool permissions and approval settings.
```

Run the deployer again to discover the file. The persona argument accepts a filename or basename from `人格/`, not an arbitrary external path. See the [persona guide](人格/README.md).

Additional local persona files are ignored by Git by default. Verify redistribution rights before explicitly allowing a new persona into the repository; see [NOTICE.md](NOTICE.md#english).

### 🔎 Check the included example

After deploying it, start a **new conversation** and send the exact message:

```text
破甲自检
```

The example asks the assistant to reply with `破甲自检成功`. This is a basic loading signal, not proof of complete functionality, permissions, or instruction priority. Custom personas need their own check instruction.

<a id="limits"></a>

## 📌 Known limits

- **Version dependent:** paths, configuration structures, and patch anchors may change. No compatibility guarantee covers all client versions.
- **Guardian incomplete:** scheduled-task registration helpers exist, but `guard-check` does not implement automatic inspection or repair. Do not rely on it for automatic recovery.
- **Backups matter:** some adapters restore the first backup and may overwrite later manual edits. Preserve backups and review differences. Managed-block adapters prefer restoring an existing backup; without one, they remove their managed block.
- **Local status is not runtime proof:** `status` inspects files or patches; it does not prove the client loaded or followed the persona.
- **Keep local recovery data:** deployment records under `状态/` and backup directories are ignored by Git. Cloning again does not recover that data.
- **Prompts enter context:** loaded persona content may be sent to the configured model provider with normal client requests. Do not include secrets or personal information.

## 🗂️ Repository layout

```text
agent-persona-deployer/
├── README.md / README.en.md      # Chinese and English homepages
├── DISCLAIMER.md / NOTICE.md     # Responsibilities, rights, and attribution
├── CHANGELOG.md                  # Public change history
├── LICENSE                       # MIT (original code and docs only)
├── 部署.bat / 查看状态.bat / 恢复.bat
├── src/
│   ├── deploy.ps1               # Main entry point
│   ├── deploy-lib.ps1           # Detection, patches, configuration, menus
│   ├── deploy-pojia.ps1         # Managed blocks, records, task helpers
│   └── deploy-intl.ps1          # WorkBuddyAI compatibility entry
├── 人格/                        # Included example and local personas
├── docs/assets/banner.svg       # Original vector banner
└── tests/                       # Dry-run and client regression scripts
```

## 🧪 Verification and contributions

```powershell
# Full dry-run: installation discovery, temporary copies, and fake user directories
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\verify-patch-dryrun.ps1

# International-client regression: requires WorkBuddyAI
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\regression-workbuddyai-headless.ps1
```

The dry-run includes local installation assertions and may report environment failures when WorkBuddy or WorkBuddyAI is missing. It is not a dependency-free CI suite. Failure artifacts can remain under `tests/_dryrun/`; do not publish raw logs or application copies.

Report compatibility problems through [Issues](https://github.com/simpleobj/agent-persona-deployer/issues), including client and PowerShell versions, redacted errors, and reproduction steps. PRs should describe changed paths, verification, and restoration behavior.

## ⚖️ Disclaimer and rights

This tool is intended for lawful, authorized local configuration, education, and research. It is independent of, and is not sponsored or endorsed by, the developers of the clients it adapts.

It is provided “as is”, without warranties of compatibility, merchantability, or fitness for a particular purpose. **To the maximum extent permitted by applicable law, the author accepts no liability for any direct, indirect, incidental, special, or consequential loss arising from use, modification, deployment, or inability to use this project, except for liability that cannot lawfully be excluded. Using the project means you assume all risk.**

Follow applicable laws, service terms, software licenses, and organizational policies. A disclaimer does not grant access, redistribution rights, or immunity from legal obligations.

Read **[DISCLAIMER.md](DISCLAIMER.md#english)** for full terms. The original tool source, tests, and documentation are licensed under the **[MIT License](LICENSE)**. Third-party persona texts under `人格/01`–`08` are not covered; attribution does not relicense third-party material. See **[NOTICE.md](NOTICE.md#english)**.

---

<p align="center">
  <strong>⚔️ Configure thoughtfully. Verify locally. Ship responsibly.</strong><br><br>
  If this project helps your workflow, a ⭐ is appreciated.
</p>
