---
name: list-projects
description: Show the user's vibe-code registry — every project they've registered, every account stored, and what's wired to what. Trigger when the user says "show my projects", "list my projects", "what's in my vibe-code registry", "list my accounts", "what accounts do I have", "what can I deploy from here", "show my vibe-code setup", "what's connected", or any variation of inspecting the current state of the plugin's registry. Read-only — never modifies the registry.
---

# List Projects

Show the user what they have registered.

## Workflow

### Step 1 — Read the registry

```bash
REG="$HOME/mnt/.claude/vibe-code-registry.json"
if [ ! -f "$REG" ]; then
  echo "No registry yet. Run 'add-project' to register your first project."
  exit 0
fi
```

### Step 2 — Render

Use Python to print a clean two-section report:

```bash
python3 <<'PY'
import json, os
reg = json.load(open(os.path.expanduser("~/mnt/.claude/vibe-code-registry.json")))

# ── Accounts ──
accounts = reg.get("accounts", {})
total = sum(len(v) for v in accounts.values())
print(f"\n══════════ ACCOUNTS ({total} total) ══════════")
for service in ("github","vercel","cloudflare","supabase"):
    accts = accounts.get(service, {})
    if not accts: continue
    print(f"\n  {service.upper()}:")
    for nick, meta in accts.items():
        owner = meta.get("owner","?")
        extras = []
        for k in ("team_slug","account_id","org_slug","scope_note"):
            if meta.get(k): extras.append(f"{k}={meta[k]}")
        extra_str = " | ".join(extras)
        print(f"    • {nick:25s} owner: {owner}  {extra_str}")

# ── Projects ──
projects = reg.get("projects", {})
print(f"\n══════════ PROJECTS ({len(projects)} total) ══════════")
if not projects:
    print("  (none yet — run 'add-project' to register one)")
for slug, p in sorted(projects.items()):
    print(f"\n  ▸ {slug}  —  {p.get('display_name','')}")
    print(f"      Domain:  {p.get('domain','-')}")
    print(f"      Repo:    {p.get('repo','-')}")
    print(f"      Stack:   {p.get('stack','-')}")
    accts = p.get("accounts",{})
    print(f"      Uses:")
    for k, v in accts.items():
        print(f"        - {k:20s}: {v}")

print()
PY
```

### Step 3 — Suggest next actions

After printing, suggest based on what's there:

- If 0 projects: "Run `add-project` to register your first one."
- If 0 accounts: "Run `add-account` first to set up at least one GitHub account."
- If projects exist: "Try saying 'deploy <slug>' or 'edit <slug>: <change>'."

## Rules

- Read-only. Never modify the registry from this skill.
- Don't print credential values, even partially. Only nicknames and metadata.
- If the registry file is corrupted (invalid JSON), tell the user the file path and offer to help repair it — don't try to auto-fix without confirmation.
