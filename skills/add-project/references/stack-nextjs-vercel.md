# CLAUDE.md template — Next.js on Vercel

When `add-project` is run with stack `nextjs-vercel`, append this block to `~/mnt/.claude/CLAUDE.md`. Substitute all `<PLACEHOLDERS>` with the actual values from the project + registry.

---

```markdown
---

## Vibe-Code Project: <DISPLAY_NAME> (slug: <SLUG>)

**Trigger on anything <SLUG>- or <DOMAIN>-related:** "update <DOMAIN>", "deploy <SLUG>", "fix <SLUG>'s [thing]", "edit <SLUG>'s [page/table]", "push a change to <SLUG>", "ship <SLUG>", "run [SQL] on <SLUG>", or any mention of the repo `<REPO>`.

### Infra
- **Repo:** `<REPO>` (Next.js 14 + Supabase)
- **Host:** Vercel — account `<VERCEL_NICKNAME>`, project `<VERCEL_PROJECT_NAME>` (id `<VERCEL_PROJECT_ID>`), team `<VERCEL_TEAM_ID>` (slug `<VERCEL_TEAM_SLUG>`)
- **Supabase:** project `<SUPABASE_PROJECT_REF>` — creds at `$HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env`
- **Domain:** `<DOMAIN>` (DNS: `<DNS_PROVIDER>`)
- **GitHub account:** `<GH_NICKNAME>` — token at `$HOME/mnt/.claude/secrets/accounts/github-<GH_NICKNAME>.env`

### Deploy recipe (CLI — bypasses git-webhook flakiness)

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
    --token "$VERCEL_TOKEN" --scope "$VERCEL_TEAM_SLUG" --yes
```

### Database access (service_role — bypasses RLS, use with care)

```bash
source $HOME/mnt/.claude/secrets/projects/<SLUG>/supabase.env
# Expose clean variable names for this session
export SB_URL="$SUPABASE_<SLUG_UPPER>_URL"
export SB_KEY="$SUPABASE_<SLUG_UPPER>_SERVICE_ROLE_KEY"

# Example: query leads count
curl -s "$SB_URL/rest/v1/leads?select=count" \
  -H "apikey: $SB_KEY" -H "Authorization: Bearer $SB_KEY" -H "Prefer: count=exact" -H "Range: 0-0"
```

### Hard rules for this project
- Never delete rows, tables, files, or git branches without specific user confirmation.
- Never force-push to main.
- Never rotate the Supabase service_role key without asking — it's shared with Vercel production env vars and all local dev environments.
- `next.config.js` may have `ignoreBuildErrors: true` — TypeScript/lint errors won't fail builds. Test manually.
- If there's a cron endpoint (`/api/emails/*`, `/api/cron/*`), it's firing against real users — edit with care.
```

---

**Notes for the skill:**
- Replace `<SLUG_UPPER>` with the uppercase, underscore-normalized version of `<SLUG>` (e.g., `timac` → `TIMAC`, `listing-genius` → `LISTING_GENIUS`).
- `<REPO_NAME>` is the second half of `<REPO>` (the part after `/`).
- `<DNS_PROVIDER>` is optional; if known, include (e.g., "GoDaddy", "Cloudflare", "Namecheap"). If unknown, leave as "TBD".
- This template uses the proven CLI deploy path because Vercel's git-webhook auto-deploy sometimes silently fails for Next.js projects (observed with Timac, April 2026). CLI deploy always works.
