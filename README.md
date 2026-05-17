# worker_v1-missions-example-1

A complete walkthrough for running your first clawborrator mission
end-to-end. Newcomer-safe: every prerequisite, every command, every
expected output is here.

You will spin up an orchestrator agent on a Linux host. The
orchestrator will spawn three ephemeral worker / validator containers
that scaffold a small TypeScript Express app on a throwaway GitHub
repo (three features: project scaffold, `/health` endpoint, `/add`
endpoint) and self-terminate when their work is done. You watch the
whole thing happen from your chat client. When the mission completes,
the throwaway repo has three feature branches with passing tests; the
orchestrator session stays alive for follow-ups.

**Time:** ~30 minutes setup, ~30-60 minutes for the mission to run.

**Cost:** A few dollars in Anthropic tokens (Haiku for spawn scripts,
Sonnet for the actual work).

---

## What you'll have learned when done

- How a clawborrator session is provisioned on a host
- How channel tokens, OAuth, and the spawn-template env interact
- How the orchestrator spawns ephemeral workers and parses their
  structured handoffs
- How to address agents from chat using `dispatch_to_agent` and
  `route_to_peer`
- How to inspect mission state (hub DB, orchard-chat session views,
  the orchestrator's `.mission/` working dir)

---

## Prerequisites

You need ALL of these. If any is missing, fix it before continuing.

- [ ] A clawborrator hub account at https://next.clawborrator.com
  (sign in with GitHub).
- [ ] An Anthropic Max subscription or API account for the model
  calls.
- [ ] A Linux host you can SSH into (a VPS, a workstation, a Raspberry
  Pi 4). Needs ~4 GB RAM, ~10 GB disk, docker installed, outbound
  network to `api.anthropic.com` and `next.clawborrator.com`. macOS
  works too if you accept Docker Desktop's overhead. Windows: use
  WSL2.
- [ ] A GitHub account with permission to create new repos.
- [ ] Local docker installed if you plan to run any spawn commands by
  hand. The orchestrator itself runs on the Linux host; you only need
  docker locally for ad-hoc smoke tests.
- [ ] A chat client capable of talking to clawborrator. The web app
  at https://next.clawborrator.com (orchard-chat) is the path of
  least resistance.

---

## Step 1: Mint your channel token

A channel token (`ck_live_…`) is how a CC session authenticates to
the hub. You'll use the same token for the orchestrator and every
ephemeral worker it spawns.

On any host where you have the `claw` CLI installed (your laptop is
fine):

```bash
npm install -g clawborrator-cli
claw login                           # opens OAuth in browser
claw token mint --name mission-example-1
```

The mint command prints a token starting with `ck_live_…`. **Save
this value**; you'll paste it onto the Linux host shortly. The hub
never displays a minted token a second time.

If you don't have npm locally, you can also mint a token from
orchard-chat: Settings -> Tokens -> "Mint channel token".

---

## Step 2: Get an Anthropic OAuth token

On any machine where you're logged in to Claude (your laptop is fine):

```bash
claude setup-token
```

It prints a token starting with `sk-ant-oat01-…`. This is what bills
your spawned workers against your Anthropic subscription. **Save
this value.**

If you don't have `claude` locally, install it: see
https://claude.com/claude-code/setup. The `claude setup-token` flow
requires you to be already logged in to Claude on that machine.

---

## Step 3: Set up the host

SSH into your Linux host. Everything below runs there.

### 3a. Verify prerequisites

```bash
which docker && docker --version    # 20.x or newer
which claude && claude --version    # any recent version, or install per below
which node && node --version        # 20.x or newer
which git
```

If `claude` is missing, install it (the worker containers pull their
own, but the orchestrator needs one local if you run it under the
supervisor):

```bash
curl -fsSL https://claude.com/claude-code/install.sh | bash
```

### 3b. Create the spawn-template env

This is the host-wide shared-secrets file that every spawned worker
inherits.

```bash
cat > ~/.clawborrator-spawn.env <<'EOF'
CLAWBORRATOR_TOKEN=<paste the ck_live_... from Step 1>
CLAUDE_CODE_OAUTH_TOKEN=<paste the sk-ant-oat01-... from Step 2>
CLAWBORRATOR_HUB_URL=wss://next.clawborrator.com
EOF
chmod 600 ~/.clawborrator-spawn.env

# Verify three vars are present (values are NOT printed)
grep -oE '^[A-Z_]+=' ~/.clawborrator-spawn.env
```

Expected output:
```
CLAWBORRATOR_TOKEN=
CLAUDE_CODE_OAUTH_TOKEN=
CLAWBORRATOR_HUB_URL=
```

### 3c. Pull the worker images

So the first ephemeral spawn doesn't pay a 1-minute image-pull tax:

```bash
docker pull ladder99/clawborrator-worker:latest
docker pull ladder99/clawborrator-worker-playwright:latest
```

---

## Step 4: Create the target repo

This is the throwaway GitHub repo your workers will commit code to.

1. Go to https://github.com/new
2. Name: `missions-smoketest` (or whatever you want; substitute below)
3. Public or Private (your call; the workers need PAT access either way)
4. Initialize with a README
5. Click Create

Now seed the README with one paragraph telling future readers (and
future you) what this repo is for. Edit README.md on GitHub or via
git:

```markdown
# missions-smoketest

Throwaway target for clawborrator missions toolkit smoke testing.

- Workers may freely modify any file in this repo.
- Workers must commit to per-feature branches: `feat/<feature-id>`.
- Stack: defined by the first mission. Expect TypeScript + Node.
- Do not store anything here you want to keep. The repo may be
  force-pushed or wiped at any time.
```

### 4a. Mint a PAT

The orchestrator's workers need push access to the target repo.

1. https://github.com/settings/tokens?type=beta (fine-grained PAT)
2. Repository access: "Only select repositories" -> your
   `missions-smoketest`
3. Permissions: Contents = Read and write, Metadata = Read-only
4. Generate and copy. **Save this PAT** as `ghp_…`.

Or use a classic token with `repo` scope if you prefer.

---

## Step 5: Provision the orchestrator session on the host

Two paths. Pick one.

### Path A (recommended): supervisor-managed session

Pros: long-lived, addressable via orchard-chat, survives shell
disconnect, automatic restart.

Prerequisite: clawborrator-supervisor running on the host. If you
already have other supervisor-managed sessions there (e.g.
`@manager-023`, `@orchard-viper`), the supervisor is set up.

If you don't, install per
[desktop_v1 README](https://github.com/clawborrator/desktop_v1) and
run `claw login` once with `--browser` flag to authenticate the
supervisor itself.

Then add a managed session for the orchestrator:

```bash
# 1. Clone the missions toolkit into a meaningful directory.
#    The directory name becomes the routing-name basis.
git clone https://github.com/clawborrator/worker_v1-missions \
  ~/missions-orchestrator-example-1

# 2. Write the orchestrator's per-mission .env (4 lines).
cat > ~/missions-orchestrator-example-1/.env <<EOF
REPO_URL=https://github.com/<YOUR-USER>/missions-smoketest
REPO_PAT=ghp_<paste your PAT here>
GIT_USER_EMAIL=<your email>
GIT_USER_NAME=<your name>
EOF
chmod 600 ~/missions-orchestrator-example-1/.env

# 3. Tell the supervisor to manage a session at that cwd.
#    Substitute the exact supervisor CLI for your install; for the
#    Linux systemd-user-service supervisor it's:
claw session add ~/missions-orchestrator-example-1 --autostart

# 4. Verify the session registers with the hub.
claw peers ls
# Expected: a line like
#   ● missions-orchestrator-example-1 - @missions-orchestrator-example-1 (online)
```

If `claw session add` isn't the right command on your supervisor
build, check `claw session --help` for the equivalent.

### Path B: ad-hoc claude session

Pros: no supervisor needed, simpler to bootstrap on a host where you
just want to try once.

Cons: ties to your shell; if the shell exits, so does the
orchestrator. Use `tmux` / `screen` to keep it alive.

```bash
git clone https://github.com/clawborrator/worker_v1-missions \
  ~/missions-orchestrator-example-1

cat > ~/missions-orchestrator-example-1/.env <<EOF
REPO_URL=https://github.com/<YOUR-USER>/missions-smoketest
REPO_PAT=ghp_<paste your PAT here>
GIT_USER_EMAIL=<your email>
GIT_USER_NAME=<your name>
EOF
chmod 600 ~/missions-orchestrator-example-1/.env

# Set up the channel MCP so this CC session registers with the hub.
cat > ~/missions-orchestrator-example-1/.mcp.json <<EOF
{
  "mcpServers": {
    "clawborrator": {
      "command": "npx",
      "args": ["-y", "clawborrator-mcp"],
      "env": {
        "CLAWBORRATOR_TOKEN": "<paste ck_live_... from Step 1>",
        "CLAWBORRATOR_HUB_URL": "wss://next.clawborrator.com",
        "CLAWBORRATOR_ROUTING_NAME": "missions-orchestrator-example-1"
      }
    }
  }
}
EOF

tmux new -s orchestrator
cd ~/missions-orchestrator-example-1
claude --dangerously-skip-permissions
# Claude starts. It reads CLAUDE.md from the cwd as your playbook.
# Detach from tmux with Ctrl-B then D.
```

---

## Step 6: Send the mission ask

Open orchard-chat at https://next.clawborrator.com. You should see
your orchestrator session in the peer list as
`@missions-orchestrator-example-1`. Open a chat with it (or use the
"Dispatch to peer" UI), and paste this mission ask verbatim:

```
Build a tiny HTTP service in this repo.

GOAL
A standalone TypeScript Express app with a clean test suite, runnable
with `npm run dev` and testable with `npm test`. Three features, each
shipped as its own commit on its own branch (feat/<feature-id>).

FEATURE-1: scaffold
- package.json with express, vitest, tsx, typescript
- tsconfig.json strict mode
- src/server.ts that exports an Express app and starts it on
  process.env.PORT || 3000 when run directly
- src/server.test.ts placeholder vitest file that imports the app
- npm scripts: "dev" (tsx watch), "test" (vitest run), "build" (tsc)
- README updated with the three commands

FEATURE-2: /health endpoint
- GET /health returns 200 with body {"ok": true, "ts": "<iso>"}
- Vitest test covering: 200 status, ok=true, ts is parseable ISO
- usertest can hit `curl http://localhost:3000/health` and verify shape

FEATURE-3: /add endpoint
- GET /add?a=N&b=M returns 200 with body {"sum": <N+M>}
- Returns 400 with {"error": "..."} if a or b missing / not a number
- Vitest tests for happy path, missing param, non-numeric param,
  large numbers (BigInt boundary not required, just integers)
- usertest can curl with various query strings

CONSTRAINTS
- REPO_URL and REPO_PAT are in your .env (source it at session start).
- Branch convention: feat/<feature-id>. Do not push to main.
- Notify @<your-routing-name> on completion. (Replace with your own
  chat routing-name so the report reaches you.)
- For usertest of /health and /add: APP_START_CMD="npm run dev",
  APP_URL="http://localhost:3000"
```

The orchestrator will:
1. Ask you 3-5 scoping questions via `ask_question`. Click through
   the options.
2. Write `.mission/features.json` and
   `.mission/validation-contract.json` in its cwd. You can `cat`
   them from the host to inspect.
3. Spawn worker for feature-1 -> waits for handoff JSON.
4. Spawn scrutiny validator for feature-1 -> waits.
5. Spawn usertest validator for feature-1 -> waits.
6. Repeat for feature-2, feature-3.
7. Route final mission report to your `@<routing-name>` peer.

---

## Step 7: Watch the run

You can watch live from three places:

**Chat:** the orchestrator narrates each phase in your chat. You'll
see ask_question cards, spawn announcements, and handoff JSON arriving
from each worker / validator.

**Host shell:** watch the ephemeral containers come and go:
```bash
watch -n2 'docker ps --filter name=mission- --format "table {{.Names}}\t{{.Status}}"'
```

**Target repo:** refresh your GitHub repo's branches view. New
`feat/<feature-id>` branches appear as workers push.

**Hub state:** query the live session list to see ephemeral workers
register and unregister:
```bash
claw peers ls
```

---

## Step 8: Verify success

When the orchestrator routes its final report to you, check:

- [ ] Your target repo has three feature branches: `feat/feature-1`,
  `feat/feature-2`, `feat/feature-3`.
- [ ] Each branch has at least one commit by the worker.
- [ ] Cloning the repo and running `npm install && npm test` against
  `feat/feature-3` (which includes everything earlier) passes all
  three feature's tests.
- [ ] Running `npm run dev` starts the app, and
  `curl http://localhost:3000/health` + `curl
  'http://localhost:3000/add?a=2&b=3'` work as specified.
- [ ] No mission-* containers in `docker ps -a`. The ephemeral
  hook + `--rm` cleaned them all up.

If any of these fail, the orchestrator's mission report includes the
specific feature + handoff that caused the issue.

---

## Troubleshooting

**Orchestrator doesn't appear in `claw peers ls`.**
The session never registered with the hub. Check:
- `~/.clawborrator-spawn.env` exists, mode 600, has CLAWBORRATOR_TOKEN
- For Path A: `claw session info ~/missions-orchestrator-example-1`
  shows status running. Restart with `claw session restart …` if not.
- For Path B: tmux session is still alive, claude is running inside,
  no stderr errors about MCP connection.

**Ephemeral workers spawn but exit immediately (2-3s lifetime).**
Almost always means `-t` is missing from the `docker run` invocation.
The spawn scripts in `worker_v1-missions/bin/` should already use
`-dt`; if you wrote your own, add `-t`.

**Workers spawn but never submit a handoff.**
Check the worker's docker logs:
`docker logs mission-worker-<feature-id>-<ts>`
Most common causes: missing REPO_PAT (push fails), syntax error in
their generated code (tests fail before commit), or the worker
hit a permission gate (set `CLAUDE_SKIP_PERMISSIONS=1` in the env
file, the spawn scripts do this by default).

**Mission stalls between phases.**
The orchestrator is waiting for a handoff that never arrived. Check
the corresponding container's docker logs as above. If the worker
genuinely is wedged, `docker kill` it and the orchestrator's
recovery logic will respawn (up to 3 times per feature).

**Validation contract assertions all marked skipped.**
The orchestrator wrote a contract but workers don't reference it.
Confirm `~/missions-orchestrator-example-1/.mission/validation-contract.json`
exists; if missing, the orchestrator skipped Phase 2. Re-prompt it
to redo Phase 2.

---

## What to try next

- Point a new mission at a real repo you care about. Start with a
  small, well-scoped change (one feature with 3-5 assertions).
- Run two orchestrators in parallel against different repos. Watch
  them coexist on the same host with the same channel token.
- Modify the prompt templates in `worker_v1-missions/templates/` to
  enforce project-specific conventions (your linter, your test
  framework, your branch naming).
- Publish your orchestrator as a public agent
  (`claw agents publish <handle>`) so teammates can dispatch missions
  to it via `mcp__clawborrator__dispatch_to_agent`.

---

## See also

- [worker_v1-missions](https://github.com/clawborrator/worker_v1-missions):
  the toolkit this walkthrough uses
- [worker_v1-managed-probe](https://github.com/clawborrator/worker_v1-managed-probe):
  a simpler one-role example (single ephemeral probe, no orchestrator)
- [worker_v1](https://github.com/clawborrator/worker_v1): the base
  image + the ephemeral-worker pattern
- [channel_v1](https://github.com/clawborrator/channel_v1):
  `submit_handoff` and the other clawborrator MCP tools
