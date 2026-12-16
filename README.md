# Warm MD Previewer

Light and dark VS Code themes built on GitHub's Primer palette, tuned for Markdown.
Prose stays plain black (light) or white (dark). Red is reserved for Markdown structure.

| Element | Light | Dark |
|---|---|---|
| Heading text (bold) | `#cf222e` | `#ff7b72` |
| `#` marks, inline code, fence language | `#a40e26` | `#ffa198` |
| List markers, `>`, `**`/`*` marks, backticks, rules, table pipes | `#cf222e` | `#ff7b72` |
| Bold, italic, link text | plain, styled | plain, styled |
| Quote text, URLs, comments | gray | gray |

Code inside fenced blocks follows GitHub's syntax colors, with red keywords.

## Notes

- The themes style the editor. VS Code's built-in Markdown preview uses its own highlighter for code blocks.
- The same token rules work in Shiki: use the JSON files in `themes/` directly.

## Install

`code --install-extension warm-md-extension-0.1.0.vsix`, then **Preferences: Color Theme**.
