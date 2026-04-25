# Account & Organization Setup

Everything a JackAI Nexus customer needs to get their account, organization, and team running.

---

## Creating an Account

1. Visit [nexus.jack-ai.net](https://nexus.jack-ai.net) and click **Sign Up**.
2. Enter email, a strong password, and your organization name.
3. The account is created instantly with a unique subdomain (e.g., `yourorg.nexus.jack-ai.net`).
4. Verify the email link (recommended for security).

---

## Onboarding Wizard (first login)

The wizard covers:

1. **Organization basics** — confirm name, set timezone, default language (English/Arabic).
2. **Team setup** — add a first member (skippable).
3. **Channel integration** — pick the first channel to connect (WhatsApp, Messenger, Instagram, Web Chat).
4. **AI configuration** — review default AI assistant settings and knowledge base.
5. **Done** — land on the main dashboard.

Skip anytime; return via **Settings → Onboarding**.

---

## Organization Settings (admin only)

`Settings → Organization`:

- **Organization Name** — displayed to team and in reports.
- **Subdomain** — unique URL (`yourorg.nexus.jack-ai.net`); changing it updates the login URL immediately.
- **Timezone** — affects timestamps, scheduled tasks, reports.
- **Default Language** — English or Arabic; users can override personally.
- **Logo & Branding** — uploaded logo appears in emails and portal pages.

Optional:
- Conversation labels and organization preferences.
- AI defaults (model, temperature, max tokens, message speed limits).
- Knowledge base files for the AI.

---

## Profile Settings (every user)

`Settings → Profile`:

- First/last name, email, avatar.
- Personal timezone (overrides org default for this user).
- Personal language preference.
- Optional bio.
- **Notifications** — toggle: new messages, lead assignments, status changes, team mentions, trial expiry.

---

## Account Security

`Settings → Security → Change Password`:

1. Enter current password.
2. Enter new password (min 8 chars).
3. Confirm and save.

If compromised: change password immediately and notify the org admin.

---

## Team Management

### Roles (organization-wide)

| Role | Access |
|---|---|
| **Admin** | Full access to everything: conversations, leads, integrations, AI config, settings, team management, portals. |
| **Agent** | View/manage conversations and leads assigned to them; add notes; cannot change settings or manage team. |
| **Viewer** | Read-only — view conversations and leads, no edits or replies. |

Admin: org owners, team leads, power users.
Agent: sales reps, support staff.
Viewer: managers, stakeholders, auditors.

### Inviting a Team Member

1. **Settings → Team** → **+ Invite Member**.
2. Enter email, pick role (Admin / Agent / Viewer).
3. **Send Invitation** — they get an email with a 7-day signup link.

Send several invites in one sitting; expired links can be resent from the same page.

### Managing Team Members

- **Change role** — click the member, pick new role, save.
- **Remove** — three-dot menu → **Remove**; access revokes immediately.
- **Resend invite** — same menu if their original link expired.

### Plan Limits on Team Size

| Plan | Max members |
|---|---|
| Trial | 3 |
| Basic | 5 |
| Business | 15 |
| Enterprise | Unlimited |

Upgrade plan to add more.

---

## Common Setup Issues

**Didn't receive the invitation email**
- Check spam folder.
- Ask an admin to resend from `Settings → Team`.
- Verify email address is correct.

**Can't log in**
- Use **Forgot Password** on the login page.
- Confirm the email is the right one for that org.
- Clear browser cache/cookies.

**Subdomain taken**
- Pick an alternative; you can change the subdomain later in `Settings → Organization`.

---

## Quick Setup Checklist

- [ ] Create account at [nexus.jack-ai.net](https://nexus.jack-ai.net).
- [ ] Walk through (or skip) onboarding wizard.
- [ ] Configure org name, timezone, language, branding.
- [ ] Connect first channel (see `channels.md` reference).
- [ ] Configure AI assistant (see `ai-assistant.md` reference).
- [ ] Invite team members with appropriate roles.
- [ ] Start receiving conversations.

For account/billing/plan-specific issues that aren't covered here, point the user to **info@jack-ai.net**.
