# Conic agent skills

Agent skills for [Conic](https://useconic.dev), which deploys your apps to your own Cloudflare account.

With the `conic` skill, your AI agent (Claude Code, Cursor, Codex, OpenCode and others) can deploy an app, read why a deployment failed, fix the code and deploy again.

[Website](https://useconic.dev) · [Docs](https://docs.useconic.dev) · [CLI on npm](https://www.npmjs.com/package/@useconic/cli)

## Install

```bash
npx skills add P-Essonam/conic-skills -g
```

`-g` installs the skill for your user, so every project has it. This uses the [skills CLI](https://github.com/vercel-labs/skills). Pick the agents to install to, or name one:

```bash
npx skills add P-Essonam/conic-skills -g -a claude-code
```

Update it later with `npx skills update -g`.

## Skills

| Skill | What the agent learns |
| --- | --- |
| [`conic`](skills/conic/SKILL.md) | Sign in, link the folder, push, deploy, read the failure, fix it, deploy again. It also manages logs, environment variables, domains and bindings, and offers a security audit with Cloudflare's [security-audit skill](https://github.com/cloudflare/security-audit-skill). |

## What you need

- A Conic account with Cloudflare and E2B connected. Sign up at [useconic.dev](https://useconic.dev).
- Node.js 20 or later. The agent runs the CLI with `npx @useconic/cli` if `conic` is not installed.

Then ask your agent to "deploy this app with Conic". When it signs in, it gives you a URL and a code to approve in your browser.

## The commands the agent uses

Every command takes `--json`, which the agent always passes. The full reference with every option is in the [CLI README](https://www.npmjs.com/package/@useconic/cli).

| Area | Commands |
| --- | --- |
| Account and folder | `login`, `logout`, `whoami`, `link`, `unlink`, `open` |
| Deploy | `deploy` (`--prod`, `--preview`, `--branch`, `--commit`, `--local`, `--no-wait`) |
| Projects | `projects create`, `projects ls`, `projects get`, `projects rm` |
| Deployments | `deployments ls`, `get`, `redeploy`, `promote-preview`, `promote`, `rollback`, `undo-rollback`, `cancel`, `rm` |
| Logs | `logs` (runtime, `-f` to stream), `logs <deploymentId>` (build log) |
| Environment variables | `env ls`, `env set`, `env rm` |
| Domains | `domains ls`, `domains add`, `domains zones`, `domains check`, `domains rm` |
| Resources (bindings) | `resources ls`, `resources create`, `resources use`, `resources reset`, `resources preview-mode` |

The agent stops and gives you the dashboard URL for what only you can do: connect Cloudflare, Daytona or your Git host, fix billing, or approve access to a repository.

## In CI

Create a token under **Settings → Tokens** in the dashboard and set it as `CONIC_TOKEN`. The agent then skips the browser sign-in.

## License

MIT
