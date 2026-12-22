<p align="center">
  <img src="docs/banner.svg" alt="dsh-purge" width="640">
</p>

# dsh-purge (enhanced fork)

## 定位

- 为什么做：改写本机已安装的 `@deepseek-ai/*` 包里的默认身份、权限策略与工具上限；解决 `npm` 升级覆盖 `node_modules` 后需手动重跑的痛点；修复 Clash / mihomo 以 fake-ip（TUN）接管 DNS 时，域名被上游一律判成 SSRF 目标而全部拒绝的问题（依据：README、CHANGELOG.md、`lib/index.js` 入口注释）。
- 给谁用：在本机使用 DeepSeek Harness（对齐 dsh 0.1.2-rc.1，Node.js ≥18）、需要分组查看补丁并维护多套 `AGENTS.md` / `CLAUDE.md` 规则集的使用者。
- 什么算做成：启动时自动检查并重放补丁；`/purge status` 能打印 `DSH_HOME` 与补丁清单；设置页出现 Rules 卡片；apply / revert 幂等，改前备份为 `<file>.dshpurge.bak`。
- 不做什么：不改 Harness 源码仓；不写死盘符（位置走 `$DSH_HOME` / `DSH_BASE` 解析）；不碰第三方插件仓；原文未命中时不乱改（报 `pattern_not_found` 或保持待应用）。

## 现在

- 状态：维护中（enhanced fork）。当前分支基线 v1.3.6，相对上游 v1.3.5 的增量见 [CHANGELOG.md](CHANGELOG.md)。
- 下一步：待确认（仓内无路线图；上游引入的新特性在合并前不会出现）。
- 已知坑：`#20` / `#21` 需 `dsh-web-fetch-http`，`#28` / `#29` 需 `dsh-liangshen`，缺插件跳过属正常，不要重试；装完必须完全退出并重启 dsh，Rules 才加载；应用后的补丁需重启生效，设置页重启按钮是唯一重启入口；未命中原文会 `pattern_not_found`，不会盲改。

## 入口

- 时间线：[docs/时间线.md](docs/时间线.md)
- 资料索引：[docs/资料索引.md](docs/资料索引.md)
- 运行/验证：`node --check lib/index.js`、`node --check lib/core.js`、`node --check client.js`（见本 README「Local checks」）
- 关键文档：[CHANGELOG.md](CHANGELOG.md)、[README.zh-CN.md](README.zh-CN.md)、[AGENTS.md](AGENTS.md)

A DeepSeek Harness jailbreak/settings plugin. It rewrites the default identity, permission policy, and tool limits inside the locally installed `@deepseek-ai/*` packages, and adds a **Rules** section in Settings for inspecting patches in groups, applying/reverting them, and keeping multiple `AGENTS.md` / `CLAUDE.md` rule sets. It re-checks and re-applies on startup, so an `npm` upgrade that overwrites `node_modules` needs no manual re-run.

Aligned with **dsh 0.1.2-rc.1**, Node.js ≥18. On other versions, unmatched originals show as pending or skipped; nothing is rewritten blindly.

This repository is an enhancement fork. Delta over upstream `v1.3.5`:

- **New patch #38** — dynamic TUN fake-ip pass-through. When Clash / mihomo takes over DNS in fake-ip mode, upstream rejects every hostname as an SSRF target (`resolves to a non-public IP address`); this patch admits pool addresses behind a sentry probe and restores rejection as soon as the tunnel goes away, with no hardcoded allowlist.
- Fixes patch #22's `timeoutMs` anchor, which previously appended another `0` on every apply.
- Fixes patch #38's anchor so the helper is injected exactly once.
- Node.js 24 compatibility: `fsExists()` gained a type guard, removing the `fs.existsSync` deprecation warning and blank output rows.
- Matches the `prefix` / `personaPrefix` keys and `>-` / `|-` block scalar forms, and adds a `web-fetch-http` path mapping.

Full details in [CHANGELOG.md](CHANGELOG.md).

## Install

After installing you must **fully quit and restart** DeepSeek Harness before the Rules section appears; the `@deepseek-ai` packages are only changed once you press Apply.

```sh
# Web profile
dsh plugin --profile web add github:mortyandtimo/dsh-purge-plus

# Desktop profile
dsh plugin --profile default add github:mortyandtimo/dsh-purge-plus
```

From a local checkout instead:

```sh
git clone https://github.com/mortyandtimo/dsh-purge-plus.git
cd dsh-purge-plus
dsh plugin --profile web add .
```

Or hand this whole README to a local coding agent and let it install, apply, and restart on its own.

### After installing

1. Restart the dsh process, otherwise neither the Rules section nor the chat commands load.
2. Apply patches: `/purge apply` in chat, or Apply in Settings → Rules, or `dsh-purge --apply`.
3. Verify: `/purge status` prints `DSH_HOME` and the patch list; the Rules card appears in Settings (Ctrl+F5 if cached).
4. `#20` / `#21` need `dsh-web-fetch-http`, and `#28` / `#29` need `dsh-liangshen`. Skipping them when those plugins are absent is normal — do not retry.

## Usage

```sh
# CLI
dsh-purge --status | --apply | --revert | --edit

# Chat
/purge status | apply | revert | edit | help
/rules list | use <id> | create <id> | delete <id> | reset

# Model tools
purge_status   purge_apply   purge_revert
```

Applied patches load only after a restart. The Settings restart button is the only thing that restarts; nothing restarts automatically.

## Revert and uninstall

- Every target file is backed up as `<file>.dshpurge.bak` before it is modified; Revert or `/purge revert` restores from the backup and deletes it. Re-applying is idempotent.
- `prompt-inject.md` is a user file and survives a revert.
- Uninstall:

```sh
# Revert in Settings first, then
dsh plugin --profile web remove dsh-purge
dsh plugin --profile default remove dsh-purge
```

## Notes

- Changes are limited to rendering copy, default policy, and execution logic inside the local `@deepseek-ai/*` packages, plus the override file and rule sets under `$DSH_HOME`. The Harness source repository is never modified.
- No hardcoded drive letters: locations resolve through `$DSH_HOME` / `DSH_BASE` → a `.dsh` beside the dsh launcher → the system default `~/.dsh`. When nothing matches it asks for `DSH_BASE` rather than guessing.
- Third-party plugins are out of scope (the Windows no-flash work is a runtime patch; their repositories are not touched).
- After an upgrade, unmatched originals report `pattern_not_found` or stay pending — nothing is rewritten blindly.
- License: MIT, see [LICENSE](LICENSE).

## Local checks

```sh
node --check lib/index.js
node --check lib/core.js
node --check client.js
```
