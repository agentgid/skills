# Guide for agents

Two Agent Skills in Markdown. There is no build step and no code to run.

- `skills/<name>/SKILL.md` is the text agents read. https://agentgid.com serves the same files, byte for byte, so a change here must go out together with the site. Propose it in an issue or a pull request; do not edit one side only.
- `README.md` explains installation and use. Every number in it has a date or can be checked on the linked page.
- `CHANGELOG.md` holds the release notes, newest first.
- `.claude-plugin/`, `.codex-plugin/` and `.agents/plugins/` describe the plugin. The version in both `plugin.json` files is the newest one in the changelog.

Rules for the text: plain words, no advertising, no promise of better results, and no skill is ever called safe or dangerous.
