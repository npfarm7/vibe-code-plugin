---
name: edit-project
description: Edit code, copy, styling, database schema, or data on a registered project. Trigger when the user says "update [project]: [change]", "fix [something] on [project]", "edit [project]'s [page or table]", "change [thing] on [domain]", "add a column to [table] in [project]", "update [project] to [do something]", "tweak [project]", or any variation of making a change to a project that's been registered via add-project. Loads the right credentials for the project, clones a fresh copy of main, applies the edit (whether code or SQL), commits with the standard footer, and either pushes for auto-deploy or invokes the deploy-project skill depending on the stack.
---

# Edit Project

Apply a change to a registered project, end-to-end.

## Pre-flight

1. Identify the project (same matching logic as `deploy-project`). Load its registry entry.
2. Restate the requested change back to the user in 1-2 sentences using AskUserQuestion to confirm before any code or SQL is written. Don't proceed without explicit confirmation.

## Workflow

### Step 1 — Fresh clone

Always start from a clean clone of the latest `main` to avoid stacking on stale local edits.

```bash
set -euo pipefail
source $HOME/mnt/.claude/secrets/accounts/github-<GH_NICKNAME>.env
git config --global credential.helper "$HOME/mnt/.claude/secrets/git-credential-helper.sh"

cd $HOME/mnt/.claude/work
rm -rf <REPO_NAME>
git clone https://github.com/<REPO>.git
cd <REPO_NAME>
git status   # confirm clean and on main
```

### Step 2 — Branch decision

Use AskUserQuestion: "Push directly to main or create a branch + PR?"

- Default for low-risk changes (copy, styling, single-file fixes): direct to main.
- Default for higher-risk (schema changes, refactors, anything touching auth/deploy): branch + PR.
- The user can always override.

If branching: `git checkout -b claude/<short-desc>-$(date +%Y-%m-%d)`

### Step 3 — Apply the edit

Use the right tool for the change type:

**Code/copy/styling change** — read the relevant file with `Read`, make the edit with `Edit` or `Write`. For multi-file changes, do them in a single batch where possible. Respect the project's existing patterns (framework conventions, design tokens, naming).

**SQL/data change** — load Supabase creds for the project:

```bash
source $HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env
SLUG_UPPER=$(echo "<SLUG>" | tr '[:lower:]-' '[:upper:]_')
URL_VAR="SUPABASE_${SLUG_UPPER}_URL"; KEY_VAR="SUPABASE_${SLUG_UPPER}_SERVICE_ROLE_KEY"
SB_URL="${!URL_VAR}"; SB_KEY="${!KEY_VAR}"
```

For schema changes (DDL), prefer writing a migration file:

- For projects with a `supabase/migrations/` folder: create `supabase/migrations/NNN_<description>.sql` (next N = highest existing + 1). Don't apply via API — let the GitHub integration auto-apply on push to main.
- For projects without a migrations folder: STOP and ask the user how they want to apply the change (paste into Supabase SQL Editor, vs apply directly via service_role + PostgREST RPC).

For data changes (DML — insert/update/delete rows), use the PostgREST API directly:

```bash
# Example: update a single row
curl -s -X PATCH "$SB_URL/rest/v1/profiles?id=eq.<UUID>" \
  -H "apikey: $SB_KEY" -H "Authorization: Bearer $SB_KEY" \
  -H "Content-Type: application/json" -H "Prefer: return=representation" \
  -d '{"role":"manager"}'
```

For anything destructive (DELETE without WHERE, DROP TABLE, TRUNCATE), STOP and ask the user explicitly per the user's standing "never delete without asking" rule.

### Step 4 — Local sanity check

If the project is `nextjs-vercel`, attempt a local build to catch errors before pushing (especially since `next.config.js` may have `ignoreBuildErrors: true`, hiding TS errors from the deploy):

```bash
cd $HOME/mnt/.claude/work/<REPO_NAME>
npm install --no-audit --no-fund --loglevel=error
# Stub env vars for build only
cat > .env.local <<EOF
NEXT_PUBLIC_SUPABASE_URL=https://placeholder.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=placeholder
SUPABASE_SERVICE_ROLE_KEY=placeholder
EOF
npm run build 2>&1 | tail -30
rm -f .env.local
```

If the build fails, STOP, show the user the error, and ask whether to fix or abort. Don't push broken code.

### Step 5 — Commit

```bash
git add <SPECIFIC_FILES>   # never `git add -A` or `git add .`
git -c commit.gpgsign=false commit -m "$(cat <<'EOF'
<short imperative summary, ≤72 chars>

<optional 1-3 line body explaining why>

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
```

### Step 6 — Push

- If on main: `git push origin main`
- If on branch: `git push -u origin <branch>` and either open a PR via the GitHub API (using the registered GH account's token) or report the branch URL to the user for manual PR creation.

### Step 7 — Trigger deploy

- For `static-cloudflare`: the push to main is the deploy. Wait ~30 seconds, then check the Cloudflare deployments endpoint for status (see `deploy-project` skill).
- For `nextjs-vercel`: push to main does NOT reliably auto-deploy (known Vercel git-webhook flake). Invoke `deploy-project` to run the CLI deploy path. This guarantees the change reaches production.
- For branch pushes: report the preview URL but do not promote to prod.

### Step 8 — Report

- ✓ Files changed
- ✓ Commit SHA
- ✓ Branch (or main)
- ✓ Deploy status + URL
- Any warnings (e.g., schema migration created but won't apply until next CF Pages build)

## Rules

- Never `git add -A` or `git add .` — always specify files. Prevents accidental commits of secrets, lockfiles, build outputs.
- Never commit `.env.local`, `.env.production`, or any file matching `*.pem`, `*.key`, `**/secrets/**`.
- Never run `git reset --hard`, `git clean -fd`, `git push --force` without explicit user OK.
- Never delete files, rows, tables, or branches without specific user confirmation.
- If the user's request is ambiguous, ask a single clarifying question via AskUserQuestion before writing code. Don't guess.
- For Supabase schema changes, prefer migrations over direct API edits — keeps the source of truth in git.
- If the project's `next.config.js` has `ignoreBuildErrors: true`, run the local build check (Step 4) — don't trust the deploy alone.
