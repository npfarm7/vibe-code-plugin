# Deploy recipe — Static HTML on Cloudflare Pages

## Why git push works

Cloudflare Pages' GitHub integration is generally reliable for static sites (unlike Vercel's for Next.js). A push to `main` triggers a rebuild in ~10-20 seconds, and the build completes in 30-90 seconds depending on site size.

## The recipe (when there are no pending local edits)

A "deploy" on this stack usually means "verify the current main is already live" — because CF Pages already rebuilt when the last commit pushed.

```bash
set -euo pipefail

SLUG="<SLUG>"
CF_NICKNAME="<CF_ACCT>"
CF_PAGES_NAME="<CF_PAGES_PROJECT>"    # from registry

source $HOME/mnt/.claude/secrets/accounts/cloudflare-$CF_NICKNAME.env

# Get the latest deployment
curl -s "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/pages/projects/$CF_PAGES_NAME/deployments?page=1&per_page=1" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  | python3 -c "
import json,sys
d=json.load(sys.stdin).get('result',[{}])[0]
print('id:    ', d.get('id',''))
print('status:', d.get('latest_stage',{}).get('status',''))
print('commit:', d.get('deployment_trigger',{}).get('metadata',{}).get('commit_hash','')[:12])
print('branch:', d.get('deployment_trigger',{}).get('metadata',{}).get('branch',''))
print('url:   ', d.get('url',''))"
```

## The recipe (when forcing a rebuild)

Empty commit to trigger CF Pages:

```bash
set -euo pipefail
source $HOME/mnt/.claude/secrets/accounts/github-<GH_NICKNAME>.env
git config --global credential.helper "$HOME/mnt/.claude/secrets/git-credential-helper.sh"

cd $HOME/mnt/.claude/work
rm -rf <REPO_NAME>
git clone https://github.com/<REPO>.git
cd <REPO_NAME>

git commit --allow-empty -m "$(cat <<EOF
Force rebuild $(date -u +%Y-%m-%dT%H:%M:%SZ)

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
EOF
)"
git push origin main
```

Then poll the CF Pages deployments API every ~20 seconds until the new deployment reaches `success`.

## Verification

```bash
curl -s -o /dev/null -w "HTTP %{http_code} | %{size_download} bytes\n" "https://<DOMAIN>"
```

Expect HTTP 200. Cloudflare edge caches propagate in seconds.

## Common failure modes

**Deployment stuck in "queued":**
Another deployment is ahead in queue. CF Pages processes serially per project. Wait 1-2 minutes.

**Deployment fails at "build" stage:**
A build step in the repo errored. Pull the build log from the deployment detail endpoint:
```bash
curl -s "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/pages/projects/$CF_PAGES_NAME/deployments/<DEPLOY_ID>/history/logs" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

**Live site shows old content after successful deploy:**
CF edge cache purge — usually automatic, but you can force via the Cache Rules or by adding `?cb=<timestamp>` to a request. Also check that `_headers` isn't setting excessive `cache-control`.

**404 on custom domain:**
The custom domain isn't attached to the Pages project. Check the project's "Custom domains" tab in CF dashboard, or via API:
```bash
curl -s "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/pages/projects/$CF_PAGES_NAME" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" | python3 -c "import json,sys;print(json.load(sys.stdin).get('result',{}).get('domains',[]))"
```
