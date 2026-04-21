---
name: deploy-project
description: Deploy a registered project to production. Trigger when the user says "deploy [project name or slug]", "push [domain] to prod", "ship the latest main to [project]", "update [project] live", "redeploy [project]", "promote [project] to production", or any variation of shipping the current main branch of a project that's been registered via add-project. Auto-detects the project's stack (Next.js on Vercel vs static on Cloudflare Pages) and runs the right deploy path — Vercel CLI for Next.js (reliable, bypasses the git-webhook flakiness), or git push to main for static CF Pages sites.
---

# Deploy Project

Ship the latest `main` branch of a registered project to production.

## Pre-flight

1. Confirm the registry exists. If `~/mnt/.claude/vibe-code-registry.json` doesn't exist, tell the user to run `add-project` first and stop.
2. Identify which project the user is referring to. Match by slug, display name, domain, or repo. If ambiguous, use AskUserQuestion to let them pick.
3. Load the project's entry from the registry and resolve all account references.

```bash
python3 <<'PY'
import json, os, sys
reg = json.load(open(os.path.expanduser("~/mnt/.claude/vibe-code-registry.json")))
slug = "<SLUG_FROM_USER>"
if slug not in reg["projects"]:
    # Fuzzy match over display_name, domain, repo
    candidates = [k for k,v in reg["projects"].items() if slug.lower() in (v.get("display_name","") + v.get("domain","") + v.get("repo","")).lower()]
    if len(candidates)==1: slug=candidates[0]
    else: print("AMBIGUOUS:", candidates); sys.exit(1)
print("Matched:", slug)
print(json.dumps(reg["projects"][slug], indent=2))
PY
```

## Branch decision

Use AskUserQuestion before deploying: "Ship the latest `main` to production, or a specific branch/tag?" Default is `main`. If the user has uncommitted local edits from `edit-project`, deploy those first — otherwise freshly clone `main`.

## Stack routing

Read `stack` from the project entry:

- `nextjs-vercel` → run the Vercel CLI deploy path below
- `static-cloudflare` → run the git-push-to-main path below

### Vercel CLI deploy (nextjs-vercel)

```bash
set -euo pipefail
source $HOME/mnt/.claude/secrets/accounts/vercel-<VERCEL_NICKNAME>.env
source $HOME/mnt/.claude/secrets/accounts/github-<GH_NICKNAME>.env
git config --global credential.helper "$HOME/mnt/.claude/secrets/git-credential-helper.sh" 2>/dev/null || true

cd $HOME/mnt/.claude/work
rm -rf <REPO_NAME>
git clone https://github.com/<REPO>.git
cd <REPO_NAME>

npm install --no-save --no-audit --no-fund --loglevel=error vercel@latest

VERCEL_ORG_ID="$VERCEL_TEAM_ID" VERCEL_PROJECT_ID="<VERCEL_PROJECT_ID>" \
  ./node_modules/.bin/vercel deploy --prod \
    --token "$VERCEL_TOKEN" --scope "$VERCEL_TEAM_SLUG" --yes \
    2>&1 | tee /tmp/vibe-deploy.log | tail -40
```

After the deploy completes, extract the deployment URL from the output and verify with a curl:

```bash
DEPLOY_URL=$(grep -oE 'https://[a-z0-9-]+-<VERCEL_TEAM_SLUG>\.vercel\.app' /tmp/vibe-deploy.log | tail -1)
echo "Deploy URL: $DEPLOY_URL"
curl -s -o /dev/null -w "HTTP %{http_code} | %{size_download} bytes\n" "https://<DOMAIN>"
```

Expected: HTTP 200 or a 307 redirect (www). Report both the vercel.app URL and the custom domain response to the user.

### Git-push-to-main (static-cloudflare)

```bash
set -euo pipefail
source $HOME/mnt/.claude/secrets/accounts/github-<GH_NICKNAME>.env
source $HOME/mnt/.claude/secrets/accounts/cloudflare-<CF_NICKNAME>.env
git config --global credential.helper "$HOME/mnt/.claude/secrets/git-credential-helper.sh"

cd $HOME/mnt/.claude/work
rm -rf <REPO_NAME>
git clone https://github.com/<REPO>.git
cd <REPO_NAME>
```

If there are no pending local edits to ship, this skill's job on a static project is essentially "verify the current main is the same as what's deployed" — because Cloudflare Pages auto-deploys on every push. Check the latest deployment status:

```bash
curl -s "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/pages/projects/<CF_PAGES_NAME>/deployments?page=1&per_page=1" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  | python3 -c "
import json,sys
d=json.load(sys.stdin).get('result',[{}])[0]
print('latest deploy id:', d.get('id',''))
print('status:', d.get('latest_stage',{}).get('status',''))
print('commit:', d.get('deployment_trigger',{}).get('metadata',{}).get('commit_hash','')[:12])
print('url:', d.get('url',''))"
```

If the user asked to force-rebuild (their commit isn't showing), trigger an empty commit to push:

```bash
git commit --allow-empty -m "Force rebuild $(date -u +%Y-%m-%dT%H:%M:%SZ)

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>"
git push origin main
```

Then poll the Cloudflare deployments API every ~20 seconds until the new deploy reaches `success`. Report the live URL to the user.

## Report format

After deploy completes, tell the user:

- ✓ Deploy state: READY / success
- Deploy URL (unique per deploy)
- Domain response (HTTP status, title tag from the live page if reachable)
- Commit SHA that shipped
- Approximate duration

If the deploy errored, fetch the build logs (`get_deployment_build_logs` for Vercel, deployment detail endpoint for CF Pages) and summarize the failure. Don't retry automatically — tell the user what failed and ask if they want to investigate.

## Rules

- Never deploy to production without user confirmation on the branch/tag.
- If the latest production deploy is in ERROR state AND the user is deploying a new commit, warn them the current live site may be serving stale code — suggest fixing the broken deploy first.
- Never skip git hooks (`--no-verify`) unless the user explicitly asks.
- Never force-push to main.
- If the deploy requires env vars the project doesn't have, list the missing vars and stop — don't silently deploy with incomplete config.
