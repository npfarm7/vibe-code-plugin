# CLAUDE.md template — Static HTML on Cloudflare Pages

When `add-project` is run with stack `static-cloudflare`, append this block to `~/mnt/.claude/CLAUDE.md`. Substitute all `<PLACEHOLDERS>`.

---

```markdown
---

## Vibe-Code Project: <DISPLAY_NAME> (slug: <SLUG>)

**Trigger on anything <SLUG>- or <DOMAIN>-related:** "update <DOMAIN>", "edit <SLUG>'s [page/copy]", "fix [something] on <DOMAIN>", "push a change to <SLUG>", "ship <SLUG>", "run [SQL] on <SLUG>'s database", or any mention of the repo `<REPO>`.

### Infra
- **Repo:** `<REPO>` (Static HTML/CSS/JS<IF_SUPABASE_THEN: + Supabase>)
- **Host:** Cloudflare Pages — account `<CF_NICKNAME>` (id `<CF_ACCOUNT_ID>`), Pages project `<CF_PAGES_NAME>`
- **Auto-deploy:** git push to `main` → Cloudflare Pages rebuilds automatically (usually works reliably, unlike Vercel's git webhook for Next.js)
- **Supabase:** <IF_SUPABASE_THEN: project `<SUPABASE_PROJECT_REF>` — creds at `$HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env`><ELSE: none>
- **Domain:** `<DOMAIN>` (DNS: `<DNS_PROVIDER>` — typically also Cloudflare for this stack)
- **GitHub account:** `<GH_NICKNAME>` — token at `$HOME/mnt/.claude/secrets/accounts/github-<GH_NICKNAME>.env`

### Deploy recipe (git push triggers auto-deploy)

```bash
set -euo pipefail
source $HOME/mnt/.claude/secrets/accounts/github-<GH_NICKNAME>.env
git config --global user.name "<USER_NAME>"
git config --global user.email "<USER_EMAIL>"
git config --global credential.helper "$HOME/mnt/.claude/secrets/git-credential-helper.sh"

cd $HOME/mnt/.claude/work
rm -rf <REPO_NAME>
git clone https://github.com/<REPO>.git
cd <REPO_NAME>

# Make edits here, then:
git checkout -b claude/<short-desc>-$(date +%Y-%m-%d)
# ... git add / git commit with Co-Authored-By footer ...
git push origin main   # or push the branch and open PR
```

Cloudflare Pages picks up the push within seconds and rebuilds.

### Monitor the deploy

```bash
source $HOME/mnt/.claude/secrets/accounts/cloudflare-<CF_NICKNAME>.env
curl -s "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/pages/projects/<CF_PAGES_NAME>/deployments?page=1&per_page=5" \
  -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  | python3 -c "
import json,sys
for d in json.load(sys.stdin).get('result',[]):
    print(d['id'][:10], '|', d.get('latest_stage',{}).get('status','?'), '|', d.get('source',{}).get('config',{}).get('production_branch',''))"
```

### Database access (if Supabase)

<IF_SUPABASE_THEN:>
```bash
source $HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env
export SB_URL="$SUPABASE_<SLUG_UPPER>_URL"
export SB_KEY="$SUPABASE_<SLUG_UPPER>_SERVICE_ROLE_KEY"
# Schema changes: write to supabase/migrations/NNN_*.sql in the repo — Supabase GitHub integration auto-applies on push to main (if configured).
```
</IF_SUPABASE_THEN>

### Hard rules for this project
- Never delete files, DB rows, or git branches without specific user confirmation.
- Never force-push to main.
- Commit style: `Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>` footer.
- If schema changes are needed, add a new migration file (`supabase/migrations/NNN_<description>.sql`) and let the GitHub integration auto-apply. Don't run destructive SQL (DROP, DELETE without WHERE) without asking.
- Preserve the existing design system — don't introduce new colors or fonts without asking.
```

---

**Notes for the skill:**
- Strip the `<IF_SUPABASE_THEN: ...>` / `<ELSE: ...>` markers when substituting, keeping only the relevant branch based on the user's Step 4 answer.
- `<REPO_NAME>` is the second half of `<REPO>`.
- Cloudflare Pages generally has more reliable git-triggered deploys than Vercel for static sites — don't preemptively set up a CLI fallback unless the user reports issues.
- `<USER_NAME>` and `<USER_EMAIL>` should be the running user's git identity (e.g., "Nathan Poole (via Claude)" and `nate@fabrhana.com`). Read from `git config --global --get user.email` if already set, otherwise ask the user.
