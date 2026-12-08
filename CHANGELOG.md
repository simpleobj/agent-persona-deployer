# 📝 Changelog · 公开变更记录

Only public, non-sensitive changes are listed here. Local deployment records and private development notes are excluded.

## 2026-12-08 · v5.8 public source snapshot

### Documentation & distribution

- Add Chinese and English homepages with an original SVG banner, badges, a client matrix, usage instructions, and known limits.
- Add bilingual disclaimers, rights notices, and attribution.
- Add an MIT license covering the original code, tests, and documentation only.
- Include a new neutral engineering persona with a basic loading-check reply; the eight collected legacy personas are included as-is, with their licensing status documented in `NOTICE.md`.
- Exclude private configuration backups, deployment state, and original client templates from public Git tracking.
- Move the PowerShell entry points and libraries under `src/`; root `.bat` files remain the user-facing entry points.
- Add line-ending rules and a UTF-8 BOM to the WorkBuddyAI compatibility entry for Windows PowerShell 5.1 parsing.

### Existing adapter capabilities

- 11 client targets: WorkBuddy, WorkBuddyAI, Qoder, Qoder CN, Hermes, Codex, DeepSeek Harness, Cursor, Claude Code, ZCode, and CodeBuddy CLI.
- WorkBuddy dynamic bundle discovery, request-layer patching, backups, and JavaScript syntax checks when a runtime is available.
- Independent domestic/international target handling for WorkBuddy and Qoder.
- Codex adapter using only `model_instructions_file`.
- DSH persona prefix handling and preset overrides.
- Managed-block adapters with deployment records and restoration helpers.

### Known limitations

- Scheduled-task registration exists, but automatic `guard-check` repair is not implemented.
- Adapter presence does not establish runtime compatibility with every client version.
- The full dry-run suite contains machine-specific installation assertions.

See [README.md](README.md) / [README.en.md](README.en.md) for usage and [DISCLAIMER.md](DISCLAIMER.md) for operational risks.
