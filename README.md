# Clona Skills

Agent skill for [Clona](https://clonahq.com): hardware-isolated Linux sandboxes that boot in milliseconds, snapshot and
fork like Git, and run multi-service stacks, per-branch worktree environments, CI runner pools, private VPCs, NAT
gateways, DNS filtering and runtime security forensics.

Works with Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot, Antigravity and the other agents of the open
[`skills`](https://www.npmjs.com/package/skills) CLI.

## Install with a Coding Agent

Paste this prompt into Claude Code, Cursor, Codex, Gemini CLI, or Antigravity:

```text
Set up Clona sandboxes in this project. Read https://clonahq.com/llms-full.txt for the integration reference, install the CLI (`curl -fsSL https://clonahq.com/install.sh | sh`) and agent skill (`npx skills add clonahq/skill --skill clona`), then run `clona init` and `clona doctor` from the project root.
```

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

Install the `clona` CLI (or `brew install clonahq/tap/clona`):

```bash
curl -fsSL https://clonahq.com/install.sh | sh
```

Export your project API key and verify connectivity (the CLI and MCP server connect to `https://api.clonahq.com` by default):

```bash
export CLONA_API_KEY="sk-..."
clona doctor
```

Get an API key from the [Clona dashboard](https://clonahq.com/dashboard). The MCP server, `clona mcp`, reads the same
variable.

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
