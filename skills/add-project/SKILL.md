---
name: add-project
description: Register a new website or app so it can be vibe-coded (edited and deployed from Cowork via plain English). Trigger when the user says "add a new project", "set up vibe-coding for [domain]", "register this repo", "I want to edit [site] from Cowork", "wire up [project]", "add [name] to my vibe-code registry", or any variation of onboarding a fresh site/app into the plugin's registry. Walks the user through naming the project, linking its GitHub repo, picking which service accounts it uses from the existing registry (or adding new ones), auto-pulling secondary credentials like Supabase keys from Vercel env vars when available, writing a protocol entry to the user's CLAUDE.md, and running end-to-end smoke tests. Supports two stacks on first install — Next.js on Vercel (plus Supabase), and static HTML on Cloudflare Pages (plus Supabase).
---

# Add Project

Onboard a new site/app so future chats can edit and deploy it naturally.

## Pre-flight

Ensure the registry exists by running the bootstrap block from the `add-account` skill first. If `~/mnt/.claude/vibe-code-registry.json` doesn't exist, run:

```bash
set -euo pipefail
umask 077
mkdir -p "$HOME/mnt/.claude/secrets/accounts" "$HOME/mnt/.claude/secrets/projects"
REGISTRY="$HOME/mnt/.claude/vibe-code-registry.json"
if [ ! -f "$REGISTRY" ]; then
  echo '{"version":"1.0","accounts":{"github":{},"vercel":{},"cloudflare":{},"supabase":{}},"projects":{}}' > "$REGISTRY"
  chmod 600 "$REGISTRY"
fi
```

## Workflow

Use AskUserQuestion for every prompt.

### Step 1 — Basic project info

Ask in a single AskUserQuestion call (up to 4 questions per call):

1. **Slug** (kebab-case, unique): e.g., `timac`, `rc`, `listinggenius`, `pog`. This is what the user will type to reference the project later.
2. **Display name**: human-friendly name (e.g., "Timac Training", "Rooster Capital").
3. **Domain**: the live URL (e.g., `timactraining.com`, `roostercapital.land`). Can be blank if not yet registered.
4. **Stack**: one of:
   - `nextjs-vercel` — Next.js app hosted on Vercel (usually + Supabase). CLI deploy flow.
   - `static-cloudflare` — static HTML/CSS/JS on Cloudflare Pages (may or may not have a Supabase backend). Git-push-to-main auto-deploys.

If the slug already exists in the registry, ask whether the user wants to overwrite (ask specifically — don't assume) or pick a different slug.

### Step 2 — GitHub repo

Ask: "What's the GitHub repo?" (format: `owner/name`, e.g., `npfarm7/timac-agro-training`).

Verify the repo exists and is accessible with the registered GitHub accounts:

```bash
# Try each registered GitHub account until one has push access
python3 <<'PY'
import json, os, subprocess, sys
reg = json.load(open(os.path.expanduser("~/mnt/.claude/vibe-code-registry.json")))
gh_accounts = reg.get("accounts",{}).get("github",{})
repo = "<OWNER/NAME>"   # replace
matched = None
for nick, acct in gh_accounts.items():
    token_file = os.path.expanduser("~/mnt/.claude/" + acct["token_file"])
    with open(token_file) as f:
        for line in f:
            if line.startswith("GITHUB_TOKEN="):
                tok = line.strip().split("=",1)[1]
                break
    r = subprocess.run(["curl","-s","-H",f"Authorization: Bearer {tok}",
                        f"https://api.github.com/repos/{repo}"], capture_output=True, text=True)
    try:
        d = json.loads(r.stdout)
        if d.get("permissions",{}).get("push"):
            matched = nick
            print(f"Push access via GitHub account: {nick}")
            break
    except Exception:
        pass
if not matched:
    print("No registered GitHub account has push access. Run add-account first.")
    sys.exit(1)
PY
```

If no registered GH account has push access, STOP and suggest the user run `add-account` for the right GitHub identity, then resume `add-project`.

### Step 3 — Pick hosting account

Based on the stack:

**For `nextjs-vercel`:**

List all Vercel accounts in the registry (`accounts.vercel.*`). Use AskUserQuestion with:
- One option per registered Vercel account (label: the nickname)
- One option: "Add a new Vercel account" → if chosen, invoke `add-account` mid-flow, then resume here

After picking, try to find the Vercel project that matches the repo. Either:
- Ask the user for the Vercel project slug/ID directly
- OR list all projects on that Vercel team and let them pick

```bash
source $HOME/mnt/.claude/secrets/accounts/vercel-<NICKNAME>.env
curl -s -H "Authorization: Bearer $VERCEL_TOKEN" \
  "https://api.vercel.com/v9/projects?teamId=$VERCEL_TEAM_ID" \
  | python3 -c "
import json,sys
for p in json.load(sys.stdin).get('projects',[]):
    print(p['id'], '|', p['name'])"
```

**For `static-cloudflare`:**

List all Cloudflare accounts in the registry. Let the user pick. Then list Pages projects on that account:

```bash
source $HOME/mnt/.claude/secrets/accounts/cloudflare-<NICKNAME>.env
curl -s "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/pages/projects" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  | python3 -c "
import json,sys
for p in json.load(sys.stdin).get('result',[]):
    print(p['name'], '|', 'prod_branch:', p.get('production_branch','-'), '| domains:', p.get('domains',[]))"
```

Let the user pick the matching project. If none exists yet, note that the user will need to create the Cloudflare Pages project via the dashboard first, pointing at the GitHub repo. Come back to this skill after.

### Step 4 — Supabase (optional)

Ask: "Does this project have a Supabase backend?" (Yes / No).

**If No**: skip to Step 5.

**If Yes**, and stack is `nextjs-vercel`: auto-pull the Supabase URL/keys from the Vercel project's env vars so the user doesn't have to copy-paste them.

```bash
source $HOME/mnt/.claude/secrets/accounts/vercel-<NICKNAME>.env
cd $HOME/mnt/.claude/work
rm -rf <SLUG>-scratch
mkdir -p <SLUG>-scratch && cd <SLUG>-scratch
cat > .vercel/project.json <<EOF
{"projectId":"<VERCEL_PROJECT_ID>","orgId":"$VERCEL_TEAM_ID","projectName":"<VERCEL_PROJECT_NAME>"}
EOF
mkdir -p .vercel && mv project.json .vercel/ 2>/dev/null || true
npm install --no-save --no-audit --no-fund --loglevel=error vercel@latest >/dev/null 2>&1
./node_modules/.bin/vercel env pull /tmp/<SLUG>-env.tmp \
  --environment=production --token "$VERCEL_TOKEN" --scope "$VERCEL_TEAM_SLUG" --yes >/dev/null 2>&1
URL=$(grep -E '^NEXT_PUBLIC_SUPABASE_URL=' /tmp/<SLUG>-env.tmp | cut -d'=' -f2- | tr -d '"')
ANON=$(grep -E '^NEXT_PUBLIC_SUPABASE_ANON_KEY=' /tmp/<SLUG>-env.tmp | cut -d'=' -f2- | tr -d '"')
SR=$(grep -E '^SUPABASE_SERVICE_ROLE_KEY=' /tmp/<SLUG>-env.tmp | cut -d'=' -f2- | tr -d '"')
rm -f /tmp/<SLUG>-env.tmp
```

**If Yes**, and stack is `static-cloudflare`: ask the user to paste the Supabase URL and service_role key. (These live in the Supabase project dashboard → Settings → API.)

Also ask: "Which registered Supabase org owns this project, or 'None' if no Management PAT is needed?" — if they pick an org, the Supabase Management API (schema migrations, edge function deploys) can use that PAT for this project. If "None", only read/write operations are available via the service_role key.

Write project-scoped Supabase creds to a siloed file (per-project, never shared):

```bash
mkdir -p $HOME/mnt/.claude/secrets/projects/<SLUG>
cat > $HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env <<EOF
SUPABASE_<SLUG_UPPER>_URL=$URL
SUPABASE_<SLUG_UPPER>_PROJECT_REF=$(echo "$URL" | sed -E 's|https?://||' | cut -d'.' -f1)
SUPABASE_<SLUG_UPPER>_ANON_KEY=$ANON
SUPABASE_<SLUG_UPPER>_SERVICE_ROLE_KEY=$SR
SUPABASE_<SLUG_UPPER>_ACCESS_TOKEN=<org_pat_or_blank>
EOF
chmod 600 $HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env
```

Verify the service_role key works:

```bash
source $HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env
# Use indirect var expansion
URL_VAR="SUPABASE_${SLUG_UPPER}_URL"
KEY_VAR="SUPABASE_${SLUG_UPPER}_SERVICE_ROLE_KEY"
URL="${!URL_VAR}"; KEY="${!KEY_VAR}"
PATHS=$(curl -s "$URL/rest/v1/?apikey=$KEY" -H "Authorization: Bearer $KEY" \
  | python3 -c "import json,sys;print(len(json.load(sys.stdin).get('paths',{})))")
echo "Supabase PostgREST paths reachable: $PATHS"
```

### Step 5 — Update registry

Add the project to `~/mnt/.claude/vibe-code-registry.json` under `projects.<slug>`:

```bash
python3 <<PY
import json, os, time
reg = json.load(open(os.path.expanduser("~/mnt/.claude/vibe-code-registry.json")))
reg["projects"]["<SLUG>"] = {
    "display_name": "<DISPLAY_NAME>",
    "domain": "<DOMAIN>",
    "repo": "<OWNER/NAME>",
    "stack": "<STACK>",
    "accounts": {
        "github": "<GH_NICKNAME>",
        # one of:
        "vercel": "<VERCEL_NICKNAME>",
        "vercel_project_id": "<PRJ_ID>",
        # or:
        "cloudflare": "<CF_NICKNAME>",
        "cloudflare_pages_project": "<CF_PAGES_NAME>",
        # if has supabase:
        "supabase": "<SUPABASE_ORG_NICKNAME_OR_NULL>",
    },
    "supabase_project_ref": "<REF_OR_NULL>",
    "added": time.strftime("%Y-%m-%d"),
}
json.dump(reg, open(os.path.expanduser("~/mnt/.claude/vibe-code-registry.json"),"w"), indent=2)
print("Registered project <SLUG>.")
PY
```

### Step 6 — Write protocol to CLAUDE.md

Append a per-project protocol section to `~/mnt/.claude/CLAUDE.md` so future sessions load the context automatically. Use the template matching the stack:

- For `nextjs-vercel`: see `references/stack-nextjs-vercel.md`
- For `static-cloudflare`: see `references/stack-static-cloudflare.md`

Substitute placeholders (`<SLUG>`, `<DISPLAY_NAME>`, `<DOMAIN>`, `<REPO>`, account nicknames, Vercel project ID, etc.) with actual values. Append (do not overwrite) to `CLAUDE.md`.

### Step 7 — End-to-end smoke test

Verify every piece is reachable:

```bash
echo "═══ Vibe-code smoke test for <SLUG> ═══"
# GitHub
python3 <<'PY'
import json, os
reg = json.load(open(os.path.expanduser("~/mnt/.claude/vibe-code-registry.json")))
p = reg["projects"]["<SLUG>"]
print(f"Project: {p['display_name']} ({p['domain']})")
print(f"Repo:    {p['repo']}")
print(f"Stack:   {p['stack']}")
print(f"Accounts used:")
for k, v in p["accounts"].items(): print(f"  - {k}: {v}")
PY

# Verify clone works with the project's GitHub account
# Verify Vercel list_projects returns the right project id (or Cloudflare get Pages project)
# Verify Supabase service_role hits the right PostgREST paths
```

Print ✓ for each of the four checks (GitHub push, hosting, Supabase if applicable, clone).

### Step 8 — Confirm

Tell the user the project is registered. Suggest trigger phrases:

- "Deploy <SLUG>" → invokes `deploy-project`
- "Edit <SLUG>: <describe change>" → invokes `edit-project`
- "Show me my projects" → invokes `list-projects`

## Rules

- Never delete a project from the registry without specific user confirmation.
- Never rotate existing credentials (service_role keys, Vercel tokens) during project add — these are shared with other users and other projects. Read-only operations only.
- If any smoke test fails, STOP and tell the user which check failed. Do not leave the registry in a partial state — remove the project entry before exiting.
- If the project appears to be OWEC or contains OWEC data, refuse to register it here. OWEC has its own silo rule in `~/mnt/.claude/CLAUDE.md`.
- The `next.config.js` of Next.js projects should be checked for `ignoreBuildErrors: true` — if present, warn the user that TypeScript errors won't fail builds, so runtime bugs can slip through.
