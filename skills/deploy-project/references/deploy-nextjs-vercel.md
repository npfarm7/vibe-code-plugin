# Deploy recipe — Next.js on Vercel

## Why CLI, not git push

Vercel's GitHub-triggered auto-deploy is unreliable for some Next.js projects. In observed cases (Timac Training, April 2026), git-webhook deploys error instantly with no build output, while CLI deploys succeed every time. The CLI path also attaches custom domain aliases reliably.

## The recipe

```bash
set -euo pipefail

# Load the project's accounts
SLUG="<SLUG>"
REPO="<OWNER/NAME>"          # e.g., npfarm7/timac-agro-training
VERCEL_NICKNAME="<VERCEL_ACCT>"   # from registry
VERCEL_PROJECT_ID="<PRJ_ID>"      # from registry
GH_NICKNAME="<GH_ACCT>"

source $HOME/mnt/.claude/secrets/accounts/vercel-$VERCEL_NICKNAME.env
source $HOME/mnt/.claude/secrets/accounts/github-$GH_NICKNAME.env
git config --global credential.helper "$HOME/mnt/.claude/secrets/git-credential-helper.sh" 2>/dev/null || true

# Fresh clone
WORKDIR="$HOME/mnt/.claude/work"
mkdir -p "$WORKDIR"
cd "$WORKDIR"
REPO_NAME=$(basename "$REPO")
rm -rf "$REPO_NAME"
git clone "https://github.com/$REPO.git"
cd "$REPO_NAME"

# Install Vercel CLI locally (sandbox blocks `npm install -g`)
npm install --no-save --no-audit --no-fund --loglevel=error vercel@latest

# Deploy to production
VERCEL_ORG_ID="$VERCEL_TEAM_ID" VERCEL_PROJECT_ID="$VERCEL_PROJECT_ID" \
  ./node_modules/.bin/vercel deploy --prod \
    --token "$VERCEL_TOKEN" --scope "$VERCEL_TEAM_SLUG" --yes
```

## Timing
- npm install (Vercel CLI): ~40-60 seconds
- Vercel build: 30-120 seconds depending on project size
- Alias attach: 2-5 seconds

Total: typically ~90 seconds. Vercel streams output to stdout — the deployment URL appears at the end as `Aliased: https://<domain>`.

## Verification

After deploy, check the live site responds:

```bash
curl -s -o /dev/null -w "HTTP %{http_code} | %{size_download} bytes\n" "https://<DOMAIN>"
curl -sL "https://<DOMAIN>" | grep -oE '<title>[^<]+</title>' | head -1
```

## Common failure modes

**Deploy errors during build with "npm ci: no lockfile":**
The repo doesn't have a committed `package-lock.json`. This is the same issue that breaks Vercel's git-webhook deploys. Fix by running `npm install` locally, committing `package-lock.json`, pushing. After that commit lands, both CLI and git-triggered deploys work.

**Deploy hangs on "Uploading...":**
Usually a network issue in the sandbox. Retry. If it keeps happening, check that the sandbox has outbound HTTPS access to `vercel.com`.

**Deploy succeeds but custom domain returns 404:**
The custom domain isn't attached to the Vercel project. Check via `vercel domains ls` or the Vercel dashboard. A CLI deploy should have attached it automatically; if not, add manually via `vercel domains add <DOMAIN> <PROJECT_NAME>`.

**Deploy 401s or says "insufficient scope":**
The Vercel token doesn't cover this team. Check the token's scope at `https://vercel.com/account/tokens`. If the project moved to a different team, update the registry's account mapping.
