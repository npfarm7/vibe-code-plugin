# vibe-code

**Vibe-code any website from Cowork.** Register projects once (GitHub repo + hosting account + database), then edit and deploy them end-to-end via plain English.

Built for teams running multiple projects across different accounts — your Vercel team, a client's Cloudflare account, your personal Supabase org. Accounts are separate from projects, so one Cloudflare token powers 10 projects, one Vercel token powers another 8, and you never re-enter the same credential twice.

---

## What it does

After installing this plugin, you can say things like:

- **"Add a new project: roostercapital.land, npfarm7/rooster-capital, static Cloudflare"** → walks through registering the project, picking accounts, pulling creds.
- **"Deploy timactraining.com"** → runs the right deploy recipe (Vercel CLI for Next.js, git push for static Cloudflare) and reports the live URL.
- **"Edit Rooster Capital: change the headline on the homepage to 'Fund the Next 1,000 Land Deals'"** → clones fresh main, makes the edit, commits, pushes, triggers deploy, reports the result.
- **"Add a 'commission_rate' column to the leads table on Timac"** → writes a migration file (or direct SQL), pushes, waits for auto-apply.
- **"Show my projects"** → prints a table of every project + which accounts each one uses.
- **"Add a new Cloudflare account for Drew Haney's team"** → walks through the token creation flow, smoke-tests it, registers it.

---

## The skills

| Skill | What triggers it |
|---|---|
| `add-account` | "add a new Vercel team", "connect a Cloudflare token", "register a Supabase org" |
| `add-project` | "add a new project", "set up vibe-coding for [domain]", "register [repo]" |
| `deploy-project` | "deploy [slug]", "push [domain] to prod", "ship [slug]" |
| `edit-project` | "update [slug]", "fix [thing] on [slug]", "add a column to [table] on [slug]" |
| `list-projects` | "show my projects", "list my accounts", "what's in my registry" |

Each skill has its own trigger descriptions so Cowork auto-invokes the right one based on what you say. You rarely have to name the skill explicitly.

---

## Supported stacks (v0.1)

| Stack | Hosting | Database | Deploy path |
|---|---|---|---|
| `nextjs-vercel` | Vercel | Supabase (optional) | Vercel CLI (bypasses git-webhook flakiness) |
| `static-cloudflare` | Cloudflare Pages | Supabase (optional) | Git push to main (auto-deploy) |

More stacks (Astro on Netlify, Flutter to TestFlight, etc.) are straightforward to add — contribute via PR to this repo.

---

## Installation

1. Receive the `.plugin` file (from Nathan or whoever distributed it).
2. Open Cowork.
3. Drag the `.plugin` file into the chat, or use Cowork Settings → Plugins → Install from file.
4. Confirm the install.
5. In any new chat, start by registering your first account: **"add a new GitHub account"**.

The plugin's skills are now active. No further setup needed.

---

## How credentials are stored

All credentials live in **your** Cowork sandbox — never in the plugin, never uploaded anywhere:

```
~/mnt/.claude/
├── vibe-code-registry.json           # which accounts + projects you have
└── secrets/
    ├── accounts/                     # shared credentials (reused across projects)
    │   ├── github-npfarm7.env
    │   ├── vercel-listing-genius.env
    │   └── cloudflare-fabrhana.env
    └── projects/                     # per-project credentials
        ├── timac/
        │   └── supabase.env
        └── rc/
            └── supabase.env
```

Every file is `chmod 600` (owner read/write only). Directories are `chmod 700`.

### What's shared, what's per-project

- **Shared across projects:** GitHub PAT (one per GitHub identity), Vercel team token (one per team), Cloudflare account token (one per account), Supabase Management PAT (one per org).
- **Per project:** Supabase URL, anon key, service_role key (these are project-scoped in Supabase itself).

When you add a project, the skill asks "which existing Vercel/Cloudflare/GitHub account?" and reuses what's already there. You only register each token once.

---

## Multi-account support

A common real-world situation: Nathan runs a dozen projects, but some use his accounts and some use a client's accounts. Example:

- **Project:** `bookmarquesogden` → GitHub `npfarm7`, Cloudflare `fabrhana`, Supabase `none`
- **Project:** `client-acme-site` → GitHub `acme-dev`, Cloudflare `acme-corp`, Supabase `acme-org`

Each project picks from the account registry at setup. The skill never assumes "use Nathan's token" — it asks every time.

---

## Known issues this plugin works around

- **Vercel git-webhook deploys fail silently for some Next.js projects.** The CLI deploy path is used instead, which is faster and more reliable anyway. The permanent fix on the repo side is to commit a `package-lock.json` — see the `deploy-nextjs-vercel.md` reference for details.

- **Supabase MCP authenticates to one org at a time.** This plugin works around it by storing per-project Supabase creds in siloed files, accessed via direct PostgREST calls rather than the MCP.

---

## Updating the plugin

The canonical source lives at `https://github.com/npfarm7/vibe-code-plugin`. To update:

1. Edit files in that repo (add a new skill, update a reference, change a workflow).
2. Re-export by running the zip recipe at the bottom of `.claude-plugin/plugin.json`'s folder:
   ```bash
   cd /path/to/vibe-code-plugin && zip -r /tmp/vibe-code.plugin . -x "*.DS_Store" -x ".git/*"
   ```
3. Distribute the new `.plugin` file to your team.

Future versions may support auto-update via plugin marketplace URL — for now, manual redistribute.

---

## Hard rules baked into every skill

- **Never delete** files, rows, tables, or git branches without specific user confirmation.
- **Never force-push** to main.
- **Never rotate** shared credentials (Vercel tokens, Supabase service_role keys) during project setup — they might be in use by other projects and other team members.
- **Never commit secrets** — `.env*` files are gitignored by default, and `git add -A` / `git add .` are banned patterns.
- **Never skip hooks** (`--no-verify`, `--no-gpg-sign`) unless the user explicitly asks.

---

## Questions / issues

File an issue at `https://github.com/npfarm7/vibe-code-plugin/issues`.

Built for real-world multi-project teams. If a stack or workflow you need isn't supported, open a PR — the skills are small and readable.
