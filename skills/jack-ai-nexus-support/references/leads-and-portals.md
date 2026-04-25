# Leads & Portals

How leads work in Nexus and how to organize teams into focused portal workspaces.

---

## What Is a Lead?

A lead is a potential customer. Nexus auto-creates a lead the moment a customer sends their first message on any channel (WhatsApp, Messenger, Instagram, Web Chat).

- One lead can have many conversations across channels (omni-channel view).
- Leads are auto-merged across platforms when phone numbers match.
- Each lead has: name, email, phone (normalized), status, score, AI summary, custom fields, notes.

---

## Lead Profile

Click any conversation to open the lead. The profile shows:

- **Basic info** — name, email, phone, status, score.
- **Lead score (0–100)** — AI-generated, updates after every customer message.
- **AI summary & interests** — products/services mentioned, problems they're solving, objections.
- **Custom fields** — e.g., company, budget, industry (defined by your admin).
- **Notes** — agent-added observations with timestamp.

### Score bands

| Range | Meaning |
|---|---|
| 0–20 | Very low engagement / negative signals |
| 21–40 | Mild interest, not actively considering |
| 41–60 | Moderate interest, asking detailed questions |
| 61–80 | High interest, comparing options, asking pricing |
| 81–100 | Very high intent, ready to buy |

The AI weighs message frequency, intent keywords (pricing/discount/timeline/how much), question depth, emotional tone, and response patterns.

---

## Lead Statuses

Statuses track where a lead is in your funnel. Defaults:

| Status | Action | AI Behavior | Terminal |
|---|---|---|---|
| New | None | Continue | No |
| Interested | Notify agent | Continue | No |
| Scouting | Notify agent | Continue (may suggest escalation) | No |
| Follow Up | Notify or auto-assign | Pause | No |
| Not Interested | None | Pause permanently | Yes |
| Converted | None | Continue (post-sale support) | Yes |

### Three independent fields per status

When creating a custom status (`Settings → Lead Statuses → Create Status`), you set three orthogonal fields:

1. **Action** — what happens on the human side:
   - **None** — no action.
   - **Auto-assign** — round-robin to next available agent + notify.
   - **Notify assigned agent** — in-app + push to current owner (skipped on terminal/no-change).

2. **AI Behavior** — what the AI does going forward:
   - **Continue responding** — AI keeps replying.
   - **Pause temporarily** — AI pauses, auto-resumes after configured window (default 60 min).
   - **Pause permanently** — AI pauses indefinitely; human must re-enable.

3. **Terminal** — analytics flag only. Counts the lead as closed in dashboard stats and skips AI summary generation. **Does not stop AI replies** on its own — use AI Behavior for that.

These three are independent — any combination is valid.

### Example custom statuses

| Name | Action | AI Behavior | Terminal | Why |
|---|---|---|---|---|
| Demo Scheduled | Auto-assign | Continue | No | Hand off, AI keeps answering prep questions |
| Hot — Ready to Buy | Notify agent | Pause temporarily | No | Alert agent, give 60 min, AI resumes if silent |
| Unsubscribed | None | Pause permanently | Yes | Respect opt-out — no more automated messages |

---

## Assigning Leads

**Manual:** open the lead → **Assign** → pick agent → save.

**Automatic:** statuses with **Auto-assign** action route the lead to the next available agent (logged in, has capacity, role permits).

**Bulk:** Leads page → check boxes → **Bulk Assign** → pick agent → confirm. Useful for offboarding, reassignments.

---

## Notes on Leads

Categories: General, Qualification, Follow-up, Objection, Positive Signal.

1. Open lead → **Add Note**.
2. Pick category, type the note, save.
3. Notes are timestamped and show the author — handy for hand-offs.

---

## Cross-Channel Lead Merging

When a customer messages from multiple channels with the same phone number, Nexus auto-merges them into one lead.

- Phone numbers are stored in normalized form (digits only, no `+` or `00`).
- For Messenger/Instagram/Webchat (channels that don't natively send phone), the AI uses **phone collection** — tactfully asks for the phone, then merges if a match exists.
- Result: full customer journey under one lead profile, regardless of channel.

---

## Custom Fields

Configure in `Settings → Custom Fields`. Types: Text, Number, Dropdown, Date, etc. Use for: company name, budget, industry, decision timeline, source, product interest.

**Note:** custom fields help organize info but **don't** automatically affect AI lead scoring. To make the AI consider them, mention them in the system prompt.

---

## Filtering, Searching, Exporting

**Filters** — status, score range, assigned agent, date range, channel/platform.

**Search** — by name, email, phone, company.

**Export** — Leads page → **Export** → CSV. Includes name, email, phone, score, status, agent, dates, custom fields. Apply filters first to export a subset.

---

## Portals

Optional sub-workspaces within an org. Useful when teams (Sales, Support, Arabic team, etc.) need separate dashboards, conversations, leads, metrics.

A default "Sales Portal" is created when the org is created — rename or add more.

### Portal Roles

| Role | What they see |
|---|---|
| **Employee** | Conversations & leads assigned to them; can reply; toggle their own availability. |
| **Manager** | All conversations & leads in their portal; team stats; toggle teammates' availability. |

A user can be an **Agent** at the org level but a **Manager** in one portal and **Employee** in another.

### Creating a Portal (admin)

1. Main dashboard → **Portals** → **Create Portal**.
2. Name it (e.g., "Support Portal").
3. Add team members from the portal settings.

### Portal Features

- **Portal Dashboard** — your assigned leads, active conversations, team availability.
- **Conversations & Leads** — only items in this portal.
- **Team Management** — see who's available; managers toggle availability.
- **Notifications** — in-app bell + **push to phone/desktop** even with the tab closed.
- **Availability toggle** — mark yourself available/unavailable.

### PWA & Push Notifications

The portal is a Progressive Web App.

- **Android / desktop Chrome:** tap "Enable Notifications" in the portal banner, accept the prompt.
- **iPhone / iPad:** open portal in Safari → **Share → Add to Home Screen** → open from home screen → tap "Enable Notifications".
- Manage anytime via `Portal → Settings → Notifications`.
- Signing out auto-unsubscribes that device — shared phones won't leak notifications to the next user.

### Admin Oversight

Admins (without being a portal member) can still see all portals' stats, team availability, and toggle availability from `Portals` in the main dashboard.

### Portal vs. Dashboard

- **Dashboard (admin)** — full org view, all conversations, all settings, integrations, AI config.
- **Portal (member)** — focused team workspace, only what's in this portal.
- **Admin who isn't a portal member** — sees portal stats from main dashboard for oversight.

---

## Common Lead Scenarios

- **Nurture low-score lead (25)** — let AI continue, monitor for score change, agent steps in past 50.
- **Hot lead (95)** — AI sets "Follow Up" → auto-assigns → agent contacts within an hour.
- **Bouncing across channels** — phone collected → auto-merge → unified profile across Messenger/WhatsApp.
- **Bulk reassignment** — agent leaves; bulk-assign their leads to a teammate.

---

## Best Practices

1. Review high-score leads daily.
2. Always add notes on every interaction.
3. Set sensible auto-resume timers (Pause temporarily → 60 min default).
4. Keep knowledge base updated — better KB = better scoring.
5. Customize statuses to match your sales process.
6. Use exports regularly to spot best-performing channels/sources.

For configuration questions on lead statuses, custom fields, or portals, point the user to `Settings` and the matching admin section.
