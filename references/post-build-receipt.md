# Post-build Receipt

Every build, modification, or installation task must include a concise **构建完成回执**. This receipt is mandatory even when the implementation is only partially completed. When theme installation is pending, place the receipt before the permission or numbered-selection question defined in `theme-installation-handoff.md`.

## Required fields

Report all of the following:

1. **环境识别** — detected project type, exact local theme root, Shopify CLI availability/version, remote connection state, store, and remote theme when verified.
2. **构建结果** — `成功`, `部分完成`, or `失败`.
3. **模块名称** — the merchant-facing section name from `schema.name`.
4. **Section 文件** — the exact filename and repository-relative path, normally `sections/<filename>.liquid`.
5. **Preset 名称** — every `schema.presets[].name`; write `无` when the section is intentionally not dynamically addable.
6. **文件大小** — main section file size in bytes and KB. When snippets/assets were also created or changed, include per-file sizes and a total changed-code size.
7. **目标主题** — theme name, local path, theme ID, and store domain when actually known. Never invent missing identifiers.
8. **主题集成状态** — report each stage separately:
   - `已写入主题代码`: the file exists inside the verified target theme repository.
   - `可在主题编辑器添加`: schema is valid and contains an applicable preset.
   - `已嵌入模板`: a verified JSON template or section group references this section type.
   - `已推送远程主题`: a real Shopify CLI/API push completed successfully to the named theme.
9. **验证结果** — schema parse, Liquid/Theme Check, file existence, template reference, and push result when available.
10. **未完成事项** — any manual editor addition, remote push, visual QA, or target-theme verification still required.
11. **安装交接状态** — `无需安装`, `等待只读权限`, `等待主题序号`, `安装中`, `已验证安装`, or the exact blocker.

## Evidence rules

Do not report a stronger status than the evidence supports.

- No verified `layout/theme.liquid` or equivalent theme root → do not call the workspace a local Shopify theme.
- Shopify CLI installed but no successful current-run store/theme query → do not call Codex remotely connected to Shopify.
- Successful read-only store result but no theme ID/name → `已连接店铺，远程主题未锁定`.
- Remote connector can read a theme but no local theme root exists → `仅远程连接，无本地主题根目录`.
- Code shown in chat only → `仅生成代码，未写入主题`.
- File created in a generic output folder → `已生成文件，未写入目标主题`.
- File exists under the verified theme `/sections` directory → `已写入主题代码`.
- Valid preset exists → `可在主题编辑器添加`; this does **not** mean it has been added to a page.
- JSON template contains an entry whose `type` equals the section filename without `.liquid` → `已嵌入模板`.
- A successful `shopify theme push` or equivalent verified deployment to a known theme → `已推送远程主题`.
- Theme name, theme ID, repository, template, or deployment cannot be inspected → mark the relevant field `未验证`.

Never say “已成功嵌入到 XX 主题” merely because a section file or preset was generated.

## File-size measurement

When shell access exists, measure the final saved files rather than estimating from displayed code.

Recommended commands:

```bash
wc -c sections/whalebud-example.liquid
find sections snippets assets -type f -name 'whalebud-*' -print0 | xargs -0 wc -c
```

Display bytes and rounded KiB:

`18,432 bytes（18.0 KiB）`

## Template-embedding verification

For JSON templates and section groups, verify that the section type is actually referenced. Example section file:

`sections/whalebud-image-benefits.liquid`

Expected template type:

`whalebud-image-benefits`

Check only the target template or section group. Do not modify a template automatically unless the user asked for the module to be inserted there.

## Mandatory output format

Use this compact format at the end of the response:

```text
构建完成回执

- 项目类型：本地 Shopify 主题 + 已验证远程连接
- 本地主题根目录：/workspace/themes/dawn
- Shopify CLI：已安装 3.x（实际版本以检测结果为准）
- 远程连接：已连接指定远程主题
- 店铺：example.myshopify.com
- 远程主题：Dawn / theme ID 123456789 / unpublished
- 构建结果：成功
- 模块名称：图文卖点
- Section 文件：sections/whalebud-image-benefits.liquid
- Preset 名称：Whalebud - 图文卖点
- 文件大小：18,432 bytes（18.0 KiB）
- 目标主题：Dawn / theme ID 123456789 / example.myshopify.com
- 已写入主题代码：是
- 可在主题编辑器添加：是
- 已嵌入模板：否（尚未加入 templates/index.json）
- 已推送远程主题：未执行
- 验证：Schema 通过；Theme Check 通过；多实例检查通过
- 待完成：首页模板添加模块并进行真实设备视觉检查
- 安装交接状态：已验证安装
```

When a task fails or is incomplete, keep the same fields and state the exact blocker. When the handoff state is `等待只读权限` or `等待主题序号`, the receipt is followed by exactly one corresponding question, and that question is the final line of the response.
