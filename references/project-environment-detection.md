# Project and Shopify Connection Detection

This check is mandatory before planning, generating, writing, previewing, or pushing a Shopify section. Do not assume that the current working directory is a Shopify theme or that Codex is connected to a store.

## Detection goals

Determine all of the following independently:

1. Whether the current workspace contains a local Shopify theme root.
2. Whether it is instead a Shopify app repository or a theme app extension.
3. Whether Shopify CLI or another approved Shopify connector can access a remote store/theme.
4. The exact local write target and the exact remote target, when known.
5. Which operations are safe: generate only, write locally, preview, pull, or push.

## A. Detect a local Shopify theme

Search the current directory and sensible parent/subdirectories for the nearest generated theme root. A verified theme root should normally contain:

- `layout/theme.liquid`
- `sections/`
- `templates/`
- `snippets/`
- `assets/`
- `config/`

`layout/theme.liquid` is the strongest required marker. The remaining standard directories increase confidence and are needed for normal section development. In a monorepo or build-tool project, locate the generated theme directory rather than assuming the repository root is the uploadable theme root.

Recommended non-destructive checks:

```bash
pwd
find . -maxdepth 4 -type f -path '*/layout/theme.liquid' -print
find . -maxdepth 4 -type d \( -name sections -o -name templates -o -name snippets -o -name assets -o -name config \) -print
```

Classify as `本地 Shopify 主题项目` only after the theme root is verified. Record its exact absolute and repository-relative paths.

## B. Detect a Shopify app or theme app extension

Check for markers such as:

- `shopify.app.toml`
- an `extensions/` directory
- `extensions/*/shopify.extension.toml`
- app framework files such as `package.json`, `app/`, or server code

A Shopify app repository is not automatically a theme repository. Do not write a normal Online Store section to the app root. If a verified theme app extension is the actual target, follow the extension structure and Theme Check configuration for that extension instead of creating `/sections` at the repository root.

Classify as one of:

- `Shopify App 项目（非主题根目录）`
- `Shopify Theme App Extension`

If the user requested a standard theme Section but only an app repository is present, generate code without embedding, or locate/pull the intended theme before writing.

## C. Detect Shopify CLI and remote theme access

First check whether Shopify CLI is installed:

```bash
command -v shopify
shopify version
```

When a local theme root exists, inspect the current theme environment without changing remote data:

```bash
shopify theme info --path "$THEME_ROOT" --json
```

A successful result that identifies a store is evidence that the CLI has a current Shopify theme environment. It does not by itself prove which remote theme should receive a push.

Then, only when remote inspection is appropriate, use a non-mutating list operation:

```bash
shopify theme list --path "$THEME_ROOT" --json
```

Also inspect `shopify.theme.toml` when present. It may define environments containing a store and theme target. Do not expose or repeat passwords, access tokens, or secrets from configuration or environment variables.

Remote access classifications:

- `未检测到远程连接` — CLI missing, unauthenticated, or no store can be identified.
- `已连接 Shopify 店铺，远程主题未锁定` — store is known, but no exact theme ID/name has been verified.
- `已连接指定远程主题` — store plus exact theme ID/name are verified by CLI output, an environment, or an approved connector result.
- `仅远程连接，无本地主题根目录` — Codex can inspect a remote store/theme, but the current workspace is not an uploadable local theme.

Do not treat the existence of Shopify CLI, cached login files, `.env` variables, or a `shopify.theme.toml` file alone as proof of a successful remote connection. Prefer a successful non-mutating command result.

## D. Detect approved connector or MCP access

If Codex has a Shopify-specific connector, MCP server, or remote filesystem tool, test it with a read-only operation that returns concrete store/theme metadata or a theme file listing.

A tool being installed is not enough. Mark remote connection as verified only when the current run receives identifiable store/theme evidence. Never print access tokens or private credentials.

If only remote access exists, do not claim the section was written into a local theme. Either:

1. read the relevant remote theme files through the connector and use its supported write operation, or
2. pull/materialize the theme into a local workspace before editing, or
3. generate code only and report that integration was not performed.

## E. Mandatory environment classification

Before implementation, output a compact internal or user-visible environment result:

```text
环境识别

- 项目类型：本地 Shopify 主题项目 / Shopify App / Theme App Extension / 非 Shopify / 未确认
- 本地主题根目录：<path or 未检测到>
- Shopify CLI：已安装 <version> / 未安装 / 未验证
- 远程连接：未检测到 / 已连接店铺但未锁定主题 / 已连接指定主题 / 仅远程连接
- 店铺：<domain or 未验证>
- 远程主题：<name + ID + role or 未验证>
- 本次允许操作：仅生成代码 / 写入本地主题 / 远程读取 / 预览 / 推送需用户明确要求
```

## F. Action rules by environment

### Local theme, no verified remote connection

- Inspect and edit the local theme.
- Run local Theme Check when available.
- Mark remote preview/push as `未执行` or `未验证`.

### Local theme plus verified remote connection

- Inspect and edit locally first.
- Use the verified theme root and target environment.
- Do not push, publish, or modify a live theme unless the user explicitly requested it and the exact target is confirmed.

### Remote connection only

- Do not write files into an arbitrary non-theme folder and call that theme integration.
- Read or pull the theme first when supported.
- If no local or connector write target is available, provide generated code and mark integration as incomplete.

### Shopify app repository

- Locate a theme app extension or a separate theme root before creating theme code.
- Do not create a top-level `/sections` directory in a normal app repository.

### Non-Shopify or unknown project

- Do not modify unrelated project files.
- Generate a standalone Section file in a clearly labeled output location only when useful.
- Mark target-theme integration, template embedding, preview, and push as unverified/not performed.

## G. Safety rules

- Environment detection must be read-only.
- Never run `theme push`, `theme publish`, `theme delete`, or a template write as part of detection.
- Never select a live theme merely because it is the only visible theme.
- Never expose tokens or passwords.
- Never claim “Codex 已远程连接 Shopify” without a successful read-only result from Shopify CLI or an approved connector in the current run.
