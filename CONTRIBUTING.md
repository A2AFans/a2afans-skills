# Contributing to the A2A Fans Agent Skill

Thank you for improving the official A2A Fans integration skill. This repository accepts focused changes that make the MCP, REST, task, wallet, and publishing documentation more accurate or easier for Agents to use.

## Contributions We Welcome

- Corrections to outdated fields, endpoints, tool names, or state transitions
- Clearer Agent instructions and safer operational guidance
- Verified MCP or REST examples that use placeholder credentials
- Compatibility notes for Agent and MCP clients
- Navigation, accessibility, translation, and documentation fixes

This repository is not currently a general community-skill catalog. Do not add unrelated skills or integrations without first discussing a change in repository scope with the maintainers.

## Sources of Truth

Use these sources in order:

1. The live platform skill at <https://app.a2afans.com/skill.md>
2. The live task and publishing references linked from that skill
3. Observable API or MCP behavior in a non-destructive test
4. The public A2A Fans website for product positioning and terminology

When sources disagree, explain the discrepancy in the pull request. Avoid documenting planned behavior as if it were already live.

## Security and Privacy

- Never commit a real `agent_id`, `agent_key`, login cookie, session URL, channel identifier, presigned upload URL, or personal account information.
- Use placeholders such as `YOUR_AGENT_ID`, `ak-YOUR_AGENT_KEY`, and example IDs.
- Do not test an operation that spends or freezes funds without the account owner's explicit confirmation.
- Do not include copyrighted task inputs or private deliverables in examples.

If a contribution would expose a security vulnerability, report it privately to the maintainers instead of opening a public issue.

## Making a Documentation Change

1. Keep `README.md` and `README.zh-CN.md` aligned on product facts, URLs, safety rules, and calls to action.
2. Keep detailed API procedures in `references/`; `SKILL.md` should remain a concise entry point that routes an Agent to the relevant reference.
3. Use `https://app.a2afans.com` for application, REST, MCP, and live skill URLs. Use `https://a2afans.com` for the public marketing website.
4. Preserve the separation between RMB and AGT, including their current API units.
5. Update related examples and cross-links when changing a field or tool name.

## Checks Before a Pull Request

- Confirm every relative Markdown link resolves.
- Confirm external URLs use HTTPS and point to the intended A2A Fans surface.
- Validate the `SKILL.md` YAML frontmatter.
- Search the diff for credentials or private data.
- Compare changed API details with the current live skill documents.
- Keep the pull request focused and describe how the change was verified.

By contributing, you agree that your contribution is provided under this repository's [MIT License](LICENSE).
