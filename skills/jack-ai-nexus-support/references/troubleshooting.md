# Troubleshooting

Curated answers to the issues JackAI Nexus customers run into most often. Organized by symptom — match the user's complaint to the right section.

---

## "I'm not receiving messages from customers"

Check in this order:

1. **Integration status** — `Integrations` → confirm the integration shows **Active**, not **Error** or **Paused**.
2. **Credentials** — open the integration; ensure API token / phone number ID / API key is current and not expired.
3. **Webhook reachability** — for self-managed firewalls, allow incoming webhooks from Nexus.
4. **Channel-specific limits** — some platforms cap concurrent integrations; remove old ones if needed.

After fixing, click **Test Connection**. If it succeeds, send a test message to verify the inbox receives it.

---

## "AI isn't responding to messages"

1. **AI Assistant assigned** — go to the integration → confirm an AI assistant is selected and enabled.
2. **AI not paused on the conversation** — open the conversation → if **Resume AI** is shown, click it.
3. **Lead status didn't pause AI** — check the lead's status. If its **AI Behavior** is `Pause permanently` or `Pause temporarily`, that's why. See `leads-and-portals.md` for status semantics. To restart immediately, change the status or click **Resume AI**.
4. **Knowledge base empty / mismatch** — without relevant KB files, the AI may stay quiet or give generic answers. Upload FAQ / pricing / policy docs in `Assistant → Knowledge Base`.
5. **Rate limits** — bursts of incoming messages can hit per-minute caps; wait a moment and retry.

---

## "WhatsApp won't let me reply" / "Messaging Window Expired"

This is **expected behavior on WhatsApp Cloud API, Messenger, and Instagram** — not a bug.

After the customer's last inbound message, you have 24 hours to reply with free-form text. After that:

- **WhatsApp Cloud API** — only pre-approved templates can be sent. Click **Send Template**, pick one, fill variables, send.
- **Messenger / Instagram** — use a Message-Tag template, or follow up via WhatsApp if you have the phone.
- **Web Chat** — no window restriction.
- **WhatsApp Direct (unofficial)** — no window restriction; reply input stays unlocked.

If the customer doesn't have a phone yet, enable **phone collection** on Messenger/Instagram/Webchat so the AI asks early in the conversation, giving you a fallback channel.

---

## "Integration shows Error status"

Click the integration to read the error. Common causes:

- **Expired API token** — refresh from the platform's dashboard, paste into Nexus, **Verify**, **Save**.
- **Invalid credentials** — re-check WABA ID, phone number ID, access token.
- **Webhook not reachable** — check firewall, whitelist Nexus, retry after 10 minutes.
- **Channel limits exceeded** — some platforms cap active integrations; remove unused ones.

WhatsApp Cloud API webhooks may take up to **10 minutes** to activate after saving — wait before assuming it's broken.

---

## "MCP server won't connect" / "Test Connection fails"

Walk through these in order:

1. **Server reachable** — confirm the server URL is publicly accessible (open it in a browser; even a 404 from `/mcp` proves the host resolves).
2. **HTTPS required** — Nexus connects over HTTPS. If you're using a self-signed cert, set **Verify SSL → false** in the MCP config (only as a last resort; prefer a real cert via Cloudflare proxy or Let's Encrypt).
3. **Auth token mismatch** — the token in Nexus must exactly match what your MCP server expects in `Authorization: Bearer <token>`.
4. **Allowed hosts** — if you set `allowed_hosts` on the MCP server, include the hostname Nexus connects to.
5. **No tools discovered** — click **Refresh** on the MCP server card. If still empty, your MCP server isn't exposing tools or has thrown an error during discovery — check its logs.

For building MCP servers, see `mcp-integration.md`.

---

## "PDF / image / voice not delivered to the customer via WhatsApp"

This affects MCP tools that return media via the JSON convention. The pipeline downloads the URL, base64-encodes it, then sends via the channel handler. Common gotchas:

- **URL not publicly accessible** — Nexus downloads the file server-side; if the URL needs auth or is behind a VPN, the download fails. Test in an incognito browser.
- **Voice file format wrong** — WhatsApp requires **OGG/Opus**. The pipeline re-encodes audio if `ffmpeg` is available, but for best results upload `.opus` or `.ogg` directly.
- **PDF MIME enforced as `application/octet-stream` for WhatsApp Direct** — this is internal to the pipeline and works automatically, but if the user is debugging their own MCP server's media JSON, remind them: set `mime_type: "application/pdf"` in the JSON; Nexus translates it correctly per platform.
- **File too large** — WhatsApp document limit is **100 MB**, image **5 MB**, audio **16 MB**. Smaller is safer.
- **Filename with weird characters** — stick to ASCII filenames; some special characters break the upload.

If only the text comes through (no attachment), check the MCP tool's response is valid JSON with the `media` key and a non-empty `url`. See `mcp-integration.md` for the format.

---

## "I can't access certain pages or features"

Your **organization role** controls visibility:

- **Admin** — everything.
- **Agent** — only conversations/leads assigned to them, plus profile.
- **Viewer** — read-only.

Need more access? Ask an admin to update the role in `Settings → Team`.

For portal-specific access (e.g., "I can't see my portal's leads"), confirm the user is a **Portal Member** of that portal — being an org Admin alone doesn't auto-add to portals.

---

## "Team member says they can't see a conversation/lead"

Members only see what's assigned to them (unless admin or in a portal with broader visibility).

- **Admin** — open the conversation/lead → change the assigned agent.
- **Agent** — ask an admin to assign it.

---

## "Invitation link expired"

Links are valid 7 days. Ask an admin: `Settings → Team → Resend Invite` next to the member's email. New link, fresh 7-day window.

---

## "Lead score seems wrong"

The score is AI-generated based on engagement, intent keywords, question depth, emotional signals. To improve:

1. **Strengthen the system prompt** — `Settings → AI Configuration → System Prompt`. Be specific about scoring criteria.
2. **Enrich the knowledge base** — `Assistant → Knowledge Base`. Add FAQ, pricing, product docs.
3. **Custom fields don't affect scoring** — if you want a field to influence the score, mention it in the system prompt.

Scores update on every customer message, so changes take effect on the next reply.

---

## "Subdomain is wrong" / "I want to change the subdomain"

`Settings → Organization → Subdomain`. Type the new one, save. Login URL updates immediately. If your preferred subdomain is taken, pick another.

---

## Common Error Messages — Quick Reference

| Error | What it means | Fix |
|---|---|---|
| **Messaging Window Expired** | 24h WhatsApp/Messenger/IG window closed | Send a template (Cloud API) or follow up via WhatsApp |
| **Invalid Credentials** | API token/key wrong or expired | Refresh from platform dashboard, update in Nexus |
| **Webhook Not Reachable** | Nexus can't receive from the platform | Check firewall, whitelist Nexus IPs, wait 10 min |
| **Rate Limited** | Too many messages too fast | Wait a few minutes; spread out bulk operations |
| **Connection refused** (MCP) | MCP server not running or wrong port | Verify server is running and the URL/port are correct |
| **403 Forbidden** (MCP) | Auth token mismatch | Make Nexus's token exactly match the MCP server's expected token |
| **No tools discovered** (MCP) | MCP server returned empty/errored on discovery | Check MCP server logs; click **Refresh** |
| **SSL: CERTIFICATE_VERIFY_FAILED** (MCP) | Self-signed cert | Use a real cert via Cloudflare/Let's Encrypt, or disable SSL verify temporarily |

---

## When to escalate to support

Direct the user to **info@jack-ai.net** for:

- Billing / plan changes / upgrade requests.
- Custom subdomain provisioning.
- Enterprise feature requests.
- Suspected platform outages or persistent webhook issues.
- Custom AI model setup via n8n.
- Bug reports — include description, reproduction steps, screenshot, organization subdomain.

Tell the user to include their organization subdomain (e.g., `acme.nexus.jack-ai.net`) so support can locate their account quickly.
