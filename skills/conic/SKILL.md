---
name: conic
description: Deploy apps to the user's Cloudflare account with the Conic CLI (`conic`), then read why a deployment failed and fix it. Use when the user asks to deploy, ship or publish an app, mentions Conic or useconic.dev, a Conic deployment failed, or they want a project's logs, environment variables, domains or bindings changed.
---

# Conic

Conic builds a git repository (or a folder) and deploys it as a Cloudflare Worker on the user's own Cloudflare account. The `conic` CLI does everything the dashboard does except connecting accounts, billing and members. `conic <command> --help` lists every flag.

Pass `--json` on every command you run: stdout is then one JSON document, errors included (`{ "error": { code, message, hint, url } }`). The exit code says what kind of outcome it was (table below).

## Deploy loop

1. **Install.** If `conic` is missing, run it with `npx -y @useconic/cli` in place of `conic`.
2. **Sign in.** `conic whoami --json`. Exit 3 means there is no token:
   - In CI or a cloud sandbox, ask the user for a token from Settings → Tokens, to set as `CONIC_TOKEN`.
   - On the user's machine, run `conic login --json`. Its first line holds `url` and `code`: give both to the user, who approves in the browser (signing up and connecting Cloudflare and E2B there if needed). The command ends once approved.
   - Done when `whoami` exits 0 and `workspace.cloudflareConnected` and `workspace.e2bConnected` are both true. If either is false, send the user the dashboard link from the result: only they can connect it.
3. **Link.** `conic link --json` in the app's folder (in a monorepo, the app's own folder). It finds the project from the git remote. Exit 2 with `PROJECT_NOT_FOUND`: the repository has no project yet. Create one with `conic projects create --json` (it imports the GitHub or GitLab remote, links the folder and deploys the default branch; exit 4 with `GITHUB_NOT_CONNECTED`, `GITHUB_APP_NOT_INSTALLED` or `GITLAB_NOT_CONNECTED` means the user connects it at the `url` given), or deploy the folder with `conic deploy --local --name <name>`. A folder linked to a deleted project exits 2 with `NOT_FOUND`: run `conic unlink`, then link or deploy again.
4. **Push.** A git deploy builds the commit from the remote. Commit and push the work first (`git push`). Use `--local` (it uploads the folder) only when there is no repository, or the user asks to deploy uncommitted work.
5. **Deploy.** `conic deploy --json` waits for the end and prints `{ deploymentId, status, url, failure, health }`. It deploys the current branch: the production branch to production, any other branch to a preview. `--prod` and `--preview` override that.
   - Exit 0: give the user `url`.
   - Exit 5 (build failed) or 6 (runtime error): go to step 6.
6. **Fix.** Read `failure`: `code`, `step`, `message`, `hint`, `docs`, `file`, `line`, `logTail`. Follow `hint`, open `file` at `line`, and read `docs` when the fix depends on Cloudflare behaviour. The full build log: `conic logs <deploymentId> --json`. For a runtime error: `conic logs --level error --json`. Fix the code, commit, push, deploy again.
7. **Stop after 3 failed deploys** of the same problem, or at once on a code from the human-only list. Tell the user what failed, what you tried, and the dashboard `url`.
8. **Offer a security audit.** When you give the user the `url` of a project's first deploy, offer once to audit the app's security (next section). Do not run it unless the user says yes.

## Security audit (optional)

Cloudflare's [security-audit skill](https://github.com/cloudflare/security-audit-skill) audits a repository in six phases and writes the verified findings to `REPORT.md`. It runs many agents, so it takes time and tokens: run it only when the user asks for it.

1. If the skill is missing, install it: `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit`.
2. Run it on the app's repository, as its `SKILL.md` tells you.
3. Give the user the `confirmed` findings from `REPORT.md`, most severe first. Fix them only if the user agrees, then commit, push and deploy again (steps 4 and 5).

## Failure codes

The `hint` already says what to change. The codes split by who acts:

- **You fix it in the code or config**: `TYPE_ERROR`, `MODULE_NOT_FOUND`, `PACKAGE_NOT_FOUND`, `LOCKFILE_MISMATCH`, `INSTALL_FAILED`, `BUILD_SCRIPT_FAILED`, `BUNDLE_FAILED`, `NODE_VERSION`, `NATIVE_MODULE`, `NODE_API_UNSUPPORTED`, `WORKER_TOO_LARGE`, `STARTUP_CPU_EXCEEDED`, `COMPAT_DATE`, `INVALID_WRANGLER_CONFIG`, `FRAMEWORK_UNSUPPORTED`, `ROOT_DIRECTORY_MISSING`, `OUT_OF_MEMORY`, `RUNTIME_ERROR`.
- **You fix it with the CLI**: `MISSING_ENV_VAR` (`conic env set KEY -` with the value on stdin; ask the user for secret values), `BINDING_MISSING` (`conic resources ls`, then `resources create` or `resources use`).
- **Deploy again once**: `TIMEOUT`, `CLONE_FAILED`, `UPLOAD_EXPIRED`, `DEPLOY_FAILED`, `UNKNOWN`.
- **Human-only, stop and hand over the `url`**: `CLOUDFLARE_NOT_CONNECTED`, `CLOUDFLARE_AUTH`, `E2B_NOT_CONNECTED`, `REPO_ACCESS`, `REPO_DISCONNECTED`, `REGISTRY_AUTH`, `COMMIT_NOT_FOUND` (when pushing did not help).

## Exit codes

| Exit | Meaning                                                         | Next move                  |
| ---- | --------------------------------------------------------------- | -------------------------- |
| 0    | Done                                                            | Report the result          |
| 2    | Usage: not linked, not pushed, bad flag                         | Follow `hint`              |
| 3    | No token, or expired, revoked, read-only                        | Step 2                     |
| 4    | Cloudflare or E2B not connected, or a plan limit (`PLAN_LIMIT`) | Hand the `url` to the user |
| 5    | Build failed                                                    | Step 6                     |
| 6    | Deployed, but the site answers 5xx                              | Step 6                     |
| 7    | Rate limited                                                    | Wait `retryAfter` seconds  |

## Cloudflare Workers

The app runs on the Workers runtime, not Node.js. Most `NODE_API_UNSUPPORTED`, `RUNTIME_ERROR` and `COMPAT_DATE` fixes are about that runtime. Read Cloudflare's own docs, which stay current, rather than guessing:

- Docs index for agents: https://developers.cloudflare.com/workers/llms.txt
- Node.js APIs and the `nodejs_compat` flag: https://developers.cloudflare.com/workers/runtime-apis/nodejs/
- Compatibility dates and flags: https://developers.cloudflare.com/workers/configuration/compatibility-flags/
- Limits (size, CPU, memory): https://developers.cloudflare.com/workers/platform/limits/
- Wrangler config: https://developers.cloudflare.com/workers/wrangler/configuration/

## Command reference

Every command takes `--json`. Commands on a project use the folder's link, or `--project <id>`. A list cut into pages (`deployments ls`, `logs`) gives a cursor in its `--json` result: pass it back with `--cursor <cursor>` for the next page.

**Account and folder**

- `conic login [--no-browser]`: signs in through the browser and stores a token for this machine (step 2).
- `conic logout`: revokes this machine's token on the server, then removes it. `CONIC_TOKEN` is not touched.
- `conic whoami`: the user, workspace, token scope, and whether Cloudflare and E2B are connected.
- `conic link [--project <id>]`: links the folder to its project, found from the git remote (step 3).
- `conic unlink`: removes the folder's link. The next `conic deploy --local` creates a new project.
- `conic open`: opens the project in the dashboard.

**Deploy**

- `conic deploy`: builds the current branch's pushed commit (step 5). `--prod` / `--preview` pick the environment, `--branch` / `--commit` another commit, `--local` uploads the folder (`--name` for a new project), `--wait` (the default) waits for the end, `--no-wait` returns once queued, `--timeout <minutes>` (default 30), `--no-health-check` skips the request to the URL.

**Projects**

- `conic projects create [--name] [--root <dir>]`: creates a project from the folder's GitHub or GitLab remote, links the folder and deploys the default branch. It waits like `deploy`: `--wait` / `--no-wait`, `--timeout`, `--no-health-check`.
- `conic projects ls`: the workspace's projects, most recently deployed first.
- `conic projects get [id]`: a project's settings and production state.
- `conic projects rm [id] --yes [--delete-worker]`: deletes the project (admins only, cannot be undone). `--delete-worker` also deletes its Workers and the resources no other Worker uses. Ask the user before you run it.

**Deployments**

- `conic deployments ls [--environment production|preview] [--branch] [--status] [--limit]`: newest first.
- `conic deployments get <id>`: status, steps and, once failed, `failure`.
- `conic deployments redeploy <id>`: builds the same commit again.
- `conic deployments promote-preview <id>`: builds a preview's commit for production.
- `conic deployments promote <id>`: makes a ready production deployment live at once, with no build.
- `conic deployments rollback <id>`: serves an older production deployment at once. `conic deployments undo-rollback` serves the one from before the rollback again.
- `conic deployments cancel <id>`: stops a queued or running deployment.
- `conic deployments rm <id>`: deletes a deployment.

**Logs**

- `conic logs`: production's runtime logs. Filters: `--level error|warn|info`, `--status 2xx|3xx|4xx|5xx`, `--search <text>`, `--period 30m|1h|12h|1d|3d|7d`. `-f` / `--follow` streams new entries.
- `conic logs <deploymentId>`: that deployment's build log.

**Environment variables**

- `conic env ls`: keys and targets. Values are never shown.
- `conic env set KEY VALUE [--target production|preview|production,preview] [--preview-value <v>]`: adds or replaces a variable. Pass `-` as the value to read it from stdin, always for secrets. Production uses it at once; previews from their next deployment.
- `conic env rm KEY`: removes a variable.

**Domains**

- `conic domains ls`: the domains, their state, and what each waits for (nameservers or DNS records).
- `conic domains add <hostname> [--redirect none|toApex|toWww]`: adds a domain. If its zone is not on the Cloudflare account yet, Conic adds it, and the user moves the domain's nameservers to the ones `ls` shows. `--redirect` adds the apex/www pair, one redirecting to the other.
- `conic domains add <hostname> --saas-zone <id:name>`: a domain that keeps its DNS provider, served through a zone from `conic domains zones`.
- `conic domains check <id>`: checks DNS and the certificate again now.
- `conic domains rm <id>`: removes the domain, and the domain redirecting to it (its www pair). On the zone's last domain, a zone Conic added is removed too while still pending. `projects rm` does not do this: run `conic domains rm` on each domain before deleting a project, or the pending zone stays on the account.

**Resources (bindings)**

- `conic resources ls`: each binding of the Wrangler config, its state (found, chosen, missing…) and the resources it can use. Then the bindings that need no resource (rate limiters, Durable Objects, Workflows, Workers AI…), deployed as the config declares them, with a rate limiter's current limit.
- `conic resources create --kind <d1|kv|r2|queue|…> --name <name>`: creates a resource on the Cloudflare account. Hyperdrive also needs `--connection-string <url>`; Vectorize takes `--preset <preset>` (an embedding model).
- `conic resources use <binding> --name <name> | --id <id>`: points a binding at a resource.
- `conic resources reset <binding>`: goes back to the resource (or, for a rate limiter, the limit) the Wrangler config names.
- `conic resources rate-limit <binding> <limit> [--period 10|60]`: changes a rate limiter's limit to `<limit>` requests per 10 or 60 seconds (default: its current period). The repository is not changed: Conic writes the limit into the config at deploy.
- `conic resources preview-mode <binding> separate|production`: whether previews get their own resource (default) or share production's.
