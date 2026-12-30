# muse-personal-space — A Personal Operations Dashboard for Muse

[简体中文](README.md) | English

Manage your Muse assistant like a computer: **storage, tasks, and functions** are the machine itself; **external assets, available compute, content pipeline, and scheduling rules** are the peripherals and job system. Personal Space is a dashboard (Space) that shows at a glance: what you have, what is running, what expires soon, and what to do next.

> Sanitized screenshot coming soon

## The five blocks

### 1. Internal platform
- Storage: disk used / total, major directories
- Task manager: scheduled tasks, frequency, busiest task, stop-list
- Functions: agent entries, custom skills and their status
- **Quota snapshot**: free weekly quota used (progress bar) + reset countdown, extra quota remaining, scheduled-task load (runs/day)

### 2. External assets
Everything you have linked outside: domains and sites, code repositories, cloud drives, mail channels, membership platforms, other Spaces. Each item records only name, type, status, and expiry — **never any secret**.

### 3. Available compute
One card per registered compute service you can dispatch work to:

| Field | Meaning |
|---|---|
| Name | Service name (or your alias) |
| Type | CPU / GPU / API / sandbox / automation |
| Quota | Free allowance and unit |
| Expiry | Free-tier end date; items expiring within 30 days turn red with days left |
| Status | Available / card required / login pending / expired / unverified |
| Access | API / web shell / client / manual |
| Best for | Image generation / video / bulk triage / scheduled automation… |
| Last verified | Last time it really ran; never tested = "unverified" |

Free compute rotates out — that is normal. Red expiry flags plus a renewal list make the rotation visible.

### 4. Content pipeline
Ordered by production chain: column/topics → image library → director-role video. Each stage shows status (running / building / planned) and dependencies; generation work prefers external compute.

### 5. Scheduling rules
Written into the dashboard and into the assistant's rules:
- Generation tasks **prefer external free compute**; the assistant's own quota is for orchestration, verification, and review — last resort only
- Untested compute is marked "unverified", never pretended available
- Publishing, spending, and card binding need the owner's approval first
- Estimates must be labeled; never invent per-task token numbers

## Layout and intake rules

- **Collapsible structure**: uniform across all five blocks — the first group of each block is shown in full; later subcategories are collapsed by default (title and item count only), expand on click and collapse on click again. Search/filter auto-expands everything so matches are never hidden.
- **Long-name layout**: the name column keeps a minimum width and wraps; long names wrap on narrow phone screens instead of squeezing other columns or truncating into unreadability. Verify with the longest name at phone width.
- **Prompt intake of new assets**: a newly registered asset or compute service is added to its block as soon as it is verified — do not wait for the next full inventory. Mark the row as pinned so full inventories and lightweight refreshes never delete or rename it, preventing a stale inventory from rolling it back.

## Hybrid refresh (4×/day, near-zero quota)

| When | Type | Scope |
|---|---|---|
| Once each morning | Full inventory | Re-measure all five blocks |
| 3 more times | Lightweight refresh | Quota snapshot, disk, task status only (script-written, no model reasoning) |

Manual "refresh quota" and "re-inventory" buttons included. One full inventory a day is enough — most data does not change intraday, and four full runs would just burn quota.

## Quick start

1. Install `SKILL.md` as a custom skill in your Muse
2. Tell your assistant: "Build my dashboard following the Personal Space skill"
3. The assistant inventories your storage / tasks / functions / external assets / compute, fills the `template/` structure, and generates your Space
4. Schedule the hybrid refresh rhythm

## Sanitization red lines (check before sharing)

- ❌ Real domains, account names, emails, private repo names
- ❌ Real quota numbers, expiry dates, asset lists
- ❌ Any key, token, password, or cookie
- ✅ Structure, field definitions, and fictional example data only

## Layout

```
README.md          Chinese readme
README.en.md       This file
SKILL.md           Replication instructions (for Muse to read)
LICENSE            MIT
template/
  example-data.json  Fictional example data
docs/
  screenshot-placeholder.png  Sanitized screenshot placeholder
```

## License

[MIT](LICENSE)
