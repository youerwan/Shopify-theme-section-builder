# Theme Installation Handoff

Use this workflow after generating or patching a Shopify Section when it is not yet installed into a verified target theme. This is a stateful, multi-turn handoff. Never invent themes or collapse permission, selection, and installation into an unverified claim.

## State 1: Request read-only permission

Re-check the current project and record:

- project classification
- exact generated Section path
- whether a verified local theme root exists
- Shopify CLI or approved connector availability
- whether the user already requested code only, declined installation, or selected a target theme

If installation remains appropriate and read-only access was not explicitly authorized, include the build receipt and end with exactly one concise question equivalent to:

`可以授权我使用 Shopify CLI（或已批准的 Shopify 连接器）只读获取当前店铺的主题列表吗？`

Do not run `shopify theme list`, remote theme reads, pulls, or writes before the user grants this permission. User consent to read is separate from Shopify authentication. If CLI authentication later opens a Shopify authorization flow, pause for the user to complete it and do not request or print passwords, tokens, or Theme Access credentials.

Skip the handoff when the user explicitly requests code only, says not to install, or no Section file was built.

## State 2: List themes and request a number

After permission is granted:

1. Use a read-only command or connector operation that returns the real current theme list. Prefer JSON output when supported.
2. When a verified local theme root exists, pass its exact path. When the current project is an App or unrelated repository, do not treat it as a theme root.
3. Record the store domain when returned. Do not infer it from stale config alone.
4. Display every selectable theme in a stable numbered list containing:
   - number
   - theme name
   - theme ID
   - role/status such as live, unpublished, or development
5. Mark the live theme conspicuously as `LIVE`.
6. Keep the number-to-theme-ID mapping in the active conversation state.
7. End with one question equivalent to `请输入要安装的主题序号。`

Do not auto-select a theme even when only one is returned. Do not ask the user to type a raw theme ID when a numbered list is available. If no themes can be read, report the exact authentication or connection blocker and do not fabricate a list.

## State 3: Resolve the selection

When the user replies with a number:

1. Accept only an integer present in the most recently displayed list.
2. Resolve it to the stored theme ID, name, and role.
3. Refresh the remote theme list immediately before writing and verify that the same ID still exists with the same store and expected role.
4. If the number is invalid, ask for one valid number and do nothing else.
5. If the ID disappeared, the store changed, or the mapping is stale, stop, display a fresh numbered list, and request a new number.

A valid numeric selection is explicit authorization to install the generated Section into that exact theme, including when it is marked LIVE. Do not ask for a redundant second confirmation unless the target evidence changed or the operation cannot remain file-scoped.

## State 4: Install only the Section

Before writing:

- Resolve the exact local Section filename and confirm it passed schema/Liquid checks.
- Confirm the target theme ID from State 3.
- Determine whether the same Section path already exists remotely.
- If it exists, pull or read that one remote file into a timestamped temporary backup and report the backup location. Do not overwrite without a recoverable copy.
- Use a temporary upload root when the current project is not a verified local theme. Never create theme directories inside an ordinary Shopify App merely to satisfy the command.

Install with the narrowest supported operation:

- target the selected theme ID explicitly
- include only `sections/<section-name>.liquid`
- disable remote deletion, for example with the CLI's supported no-delete option
- do not include templates, config, locales, snippets, assets, or other sections unless the user separately requested them
- do not publish the theme
- do not add the Section to a JSON template or section group unless the user separately requested template embedding

If the installed file depends on new snippets or assets, disclose those dependencies before the numbered selection step and include only the explicitly reported dependency files in the scoped operation. Never silently broaden the upload.

## State 5: Verify and report

After the write succeeds:

1. Pull or read the exact remote Section from the selected theme into a separate temporary verification location.
2. Compare it with the intended local file using a content hash or exact diff.
3. Confirm the remote theme ID, name, role, and store from current-run evidence.
4. Update the post-build receipt:
   - `已写入主题代码`: yes only after the scoped write succeeds
   - `可在主题编辑器添加`: yes only when schema and preset are valid
   - `已嵌入模板`: no unless a verified template references the Section type
   - `已推送远程主题`: yes only after remote pull/hash verification succeeds
5. Report backup availability when a prior remote file was replaced.

On any push or verification failure, do not claim installation success. Report the exact completed stage, preserve the backup, and provide the smallest safe recovery step.
