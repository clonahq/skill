# Clona Skills

Agent skill for [Clona](https://clonahq.com): hardware-isolated Linux sandboxes that boot in milliseconds, snapshot and
fork like Git, and run multi-service stacks, per-branch worktree environments, CI runner pools, private VPCs, NAT
gateways, DNS filtering and runtime security forensics.

Works with Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot, Antigravity and the other agents of the open
[`skills`](https://www.npmjs.com/package/skills) CLI.

## Install

With the open `skills` CLI, for one project or for every project:

```bash
npx skills add clonahq/skill --skill clona
npx skills add clonahq/skill --all --global
```

Claude Code can install it as a plugin, which also registers the `clona mcp` server:

```bash
/plugin install clona --marketplace clonahq/skill
```

Gemini CLI installs the latest release as an extension:

```bash
gemini extensions install https://github.com/clonahq/skill
```

The plugin is the `plugin/` directory of this repository, and its skill is `plugin/skills/clona/SKILL.md`.

## Setup

```bash
export CLONA_ENDPOINT="https://api.clonahq.com"
export CLONA_TENANT_ID="ten_your_tenant"
export CLONA_TOKEN="your_api_token"
clona doctor
```

Get a token from the [Clona dashboard](https://clonahq.com/dashboard). The MCP server, `clona mcp`, reads the same
variables.

## Skills

| Skill | When to use |
|-------|-------------|
| **clona** | Create disposable dev, test and agent machines, run untrusted code, snapshot and fork environments, define stacks in `clona.toml`, give each Git worktree its own stack, run warm CI jobs, configure VPC egress and DNS filtering, read forensic bundles |

## Documentation

- [CLI reference](https://clonahq.com/docs/cli-reference)
- [AI agents and MCP](https://clonahq.com/docs/ai-agents-mcp)
- [Python SDK](https://clonahq.com/docs/python-sdk)
- [Full docs for agents](https://clonahq.com/llms-full.txt)

## License

[MIT](LICENSE)
