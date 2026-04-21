---
name: add-account
description: Register a new reusable service account (GitHub PAT, Vercel team token, Cloudflare token, Supabase Management PAT) that can be shared across multiple projects. Trigger when the user says "add a new account", "connect a new Vercel team", "add my Cloudflare token", "register a GitHub PAT", "add a Supabase org", "I need to add Drew's Cloudflare account", "add a new service account", or any variation of wiring up a fresh set of credentials for a service that one or more projects will use. Also trigger when another skill (add-project, deploy-project) asks the user to add a new account mid-flow.
---

# Add Account

Register a reusable service-level credential so multiple projects can share it.

## Concept — accounts vs. projects

- An **account** is one person's credentials for one service — e.g., "Nathan's Vercel team `listing-genius`," "Drew's Cloudflare account," "Nathan's GitHub classic PAT."
- A **project** is a specific app/site (e.g., `timac-training`, `rooster-capital`) that picks one of each kind of account it needs.
- One account can power many projects. One project uses at most one account per service.

## When this skill runs

Invoke this skill when:
- The user explicitly asks to add a new account.
- Another skill (usually `add-project`) needs an account that isn't in the registry yet — pause that flow, run this skill, then resume.

## Pre-flight: initialize the registry if missing

Before asking the user anything, ensure the registry and directory structure exist.

```bash
set -euo pipefail
umask 077
mkdir -p "$HOME/mnt/.claude/secrets/accounts" "$HOME/mnt/.claude/secrets/projects"
chmod 700 "$HOME/mnt/.claude/secrets"
REGISTRY="$HOME/mnt/.claude/vibe-code-registry.json"
if [ ! -f "$REGISTRY" ]; then
  cat > "$REGISTRY" <<'JSON'
{
  "version": "1.0",
  "accounts": {
    "github": {},
    "vercel": {},
    "cloudflare": {},
    "supabase": {}
  },
  "projects": {}
}
JSON
  chmod 600 "$REGISTRY"
fi
```

## Workflow

Use AskUserQuestion for every prompt — never ask in plain text.

### Step 1 — Which service?

Ask:

- GitHub (personal access token — covers all repos the user has access to under that GitHub identity)
- Vercel (team-scoped token — covers all projects on that Vercel team)
- Cloudflare (account-scoped API token — covers all Pages/Workers/DNS in that CF account)
- Supabase (Management PAT — org-scoped; plus project-level service_role keys that get captured per-project later)

### Step 2 — Pick a nickname

Ask the user for a short kebab-case nickname that uniquely identifies this account. Suggest defaults based on context:

- For GitHub: the GitHub username (e.g., `npfarm7`, `stephanie-fabrhana`)
- For Vercel: the team slug (e.g., `listing-genius`, `drew-acme`)
- For Cloudflare: a label for the account owner (e.g., `fabrhana`, `drew-haney`)
- For Supabase: the org slug (e.g., `rooster-capital`, `timac`)

Reject the nickname if it already exists in the registry for that service — ask for a different one.

### Step 3 — Collect credentials

**For GitHub:**
Ask for the classic personal access token (`ghp_...`). Required scopes: `repo`, `workflow`. Walk the user to `https://github.com/settings/tokens` if they don't have one. No expiration recommended.

Write to `$HOME/mnt/.claude/secrets/accounts/github-<nickname>.env`:

```
GITHUB_TOKEN=<value>
GITHUB_USERNAME=<nickname>
```

Smoke test:

```bash
TOKEN=$(grep -E '^GITHUB_TOKEN=' $HOME/mnt/.claude/secrets/accounts/github-<nickname>.env | cut -d'=' -f2-)
curl -s -H "Authorization: Bearer $TOKEN" "https://api.github.com/user" \
  | python3 -c "import json,sys;d=json.load(sys.stdin);print('OK, user:', d.get('login'))"
```

**For Vercel:**
Ask for the token (`vcp_...`) and the team slug. Walk the user to `https://vercel.com/account/tokens` → Create Token → scope to the right team. No expiration recommended.

Write to `$HOME/mnt/.claude/secrets/accounts/vercel-<nickname>.env`:

```
VERCEL_TOKEN=<value>
VERCEL_TEAM_SLUG=<slug>
VERCEL_TEAM_ID=<team_id>     # pulled via API below
```

Smoke test AND auto-fetch the team ID:

```bash
source $HOME/mnt/.claude/secrets/accounts/vercel-<nickname>.env
curl -s -H "Authorization: Bearer $VERCEL_TOKEN" \
  "https://api.vercel.com/v2/teams?slug=$VERCEL_TEAM_SLUG" \
  | python3 -c "
import json,sys
d=json.load(sys.stdin)
t=d.get('teams',[{}])[0] if d.get('teams') else d
print('team id:', t.get('id',''), '| name:', t.get('name',''))"
```

Append the resulting `team_id` back into the env file.

**For Cloudflare:**
Ask for the API token (`cfut_...` or similar). Walk the user to `https://dash.cloudflare.com/profile/api-tokens` → Create Token → template "Edit Cloudflare Workers" or custom with scopes: `Pages: Edit`, `Workers Scripts: Edit`, `Zone: Edit`, `DNS: Edit`, `Account: Read`.

Ask for the Cloudflare Account ID (visible on the Cloudflare dashboard's right sidebar — a 32-character hex string).

Write to `$HOME/mnt/.claude/secrets/accounts/cloudflare-<nickname>.env`:

```
CLOUDFLARE_API_TOKEN=<value>
CLOUDFLARE_ACCOUNT_ID=<id>
```

Smoke test + list zones the token can see:

```bash
source $HOME/mnt/.claude/secrets/accounts/cloudflare-<nickname>.env
curl -s "https://api.cloudflare.com/client/v4/user/tokens/verify" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  | python3 -c "import json,sys;print('token status:', json.load(sys.stdin).get('result',{}).get('status'))"
curl -s "https://api.cloudflare.com/client/v4/zones?account.id=$CLOUDFLARE_ACCOUNT_ID&per_page=50" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  | python3 -c "
import json,sys
d=json.load(sys.stdin)
zones=[z['name'] for z in d.get('result',[])]
print(f'zones visible ({len(zones)}):', ', '.join(zones[:20]))"
```

**For Supabase:**
Ask for the Management PAT (`sbp_...`). Walk the user to `https://supabase.com/dashboard/account/tokens` → Generate new token → scope it as narrowly as possible (ideally org-only if the user has multiple orgs).

Write to `$HOME/mnt/.claude/secrets/accounts/supabase-<nickname>.env`:

```
SUPABASE_ACCESS_TOKEN=<value>
SUPABASE_ORG_SLUG=<nickname>
```

Smoke test:

```bash
source $HOME/mnt/.claude/secrets/accounts/supabase-<nickname>.env
curl -s -A "Mozilla/5.0 supabase-cli" "https://api.supabase.com/v1/organizations" \
  -H "Authorization: Bearer $SUPABASE_ACCESS_TOKEN" \
  | python3 -c "
import json,sys
orgs=json.load(sys.stdin)
if isinstance(orgs,list):
    print(f'{len(orgs)} org(s) visible:')
    for o in orgs: print(' -', o.get('name'), '(', o.get('slug'), ')')
else:
    print('ERROR:', orgs)"
```

### Step 4 — Update registry

Append the new account to `~/mnt/.claude/vibe-code-registry.json` under `accounts.<service>.<nickname>`. Use Python for the JSON edit (safer than sed):

```bash
python3 <<PY
import json, os, time
reg_path = os.path.expanduser("~/mnt/.claude/vibe-code-registry.json")
with open(reg_path) as f:
    reg = json.load(f)
reg.setdefault("accounts", {}).setdefault("<SERVICE>", {})["<NICKNAME>"] = {
    "owner": "<HUMAN READABLE OWNER>",
    "token_file": "secrets/accounts/<SERVICE>-<NICKNAME>.env",
    "added": time.strftime("%Y-%m-%d"),
    # plus service-specific fields (team_id, account_id, org_slug, etc.)
}
with open(reg_path, "w") as f:
    json.dump(reg, f, indent=2)
print("Registry updated.")
PY
```

### Step 5 — Confirm

Tell the user the account is now registered with its nickname. Mention they can now reference this account by nickname when running `add-project`. If this skill was invoked mid-flow from another skill, return to that skill's next step.

## Rules

- File mode 600 on every credential file. Directory mode 700 on `accounts/`.
- Never print a token value back in chat — only print what service + nickname + smoke-test result.
- If the smoke test fails, STOP and tell the user which check failed. Do not write to the registry until smoke tests pass.
- Account nicknames are immutable once registered — to "rename," the user must add a new one and delete the old (with explicit confirmation per the `never delete without asking` rule).
- Never mix OWEC credentials with this skill — OWEC has its own silo rule documented in `~/mnt/.claude/CLAUDE.md`. Refuse to register an account nicknamed `owec` or similar.
