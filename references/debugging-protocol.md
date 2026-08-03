# Debugging Protocol

1. Capture the exact error, page/template, viewport, steps, expected result, actual result, and relevant code.
2. Classify the issue as Liquid, schema, CSS, media, JavaScript, theme-editor lifecycle, theme dependency, or commerce integration.
3. Identify the root cause with evidence.
4. Make the smallest relevant change.
5. Preserve unrelated desktop/mobile behavior and existing theme contracts.
6. Re-test multiple instances and theme-editor reloads.
7. Report changed files, why the fix works, and regression checks.

## Common Whalebud checks

- Incorrect `PC;PAD;M` parsing or missing fallback
- Old `wb-` or `wb-its-` prefix still present
- Unverified `page-width`, `container`, or `row` class
- Three visible responsive images instead of one `<picture>`
- Image/video/YouTube layers rendered simultaneously
- Empty header markup still reserving margin
- JS using global selectors instead of the current `whalebud-` root
