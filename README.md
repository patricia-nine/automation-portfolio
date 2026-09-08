# n8n-ai-automations

Two AI automation systems (three workflows) that I built and run in production for my own business — I work as a DJ/producer under the name [Patricia Nine](https://www.patricianine.com), and my own operation is my first client.

Both systems are built with **n8n** (self-hosted) and **Claude** (Anthropic API), and have been live in production since August 2026.

| System | What it does | Workflow |
|---|---|---|
| Content agent | Telegram agent that writes on-brand social captions and archives them to an editorial calendar | [`content-agent.json`](workflows/content-agent.json) |
| Daily reminder | Scheduled check of the editorial calendar with a morning Telegram digest of pending posts | [`daily-reminder.json`](workflows/daily-reminder.json) |
| Lead intake | Public booking form → AI qualification → CRM row → instant notification with a drafted reply | [`lead-intake.json`](workflows/lead-intake.json) |

## System 1 — Content agent + daily reminder

![Content agent workflow](images/content-agent.png)

**Problem.** As a self-managed artist, social media was the task that always got postponed: ~1 hour per post, inconsistent voice.

**Solution.** I message a Telegram bot ("gig on Saturday at X, prepare the post"). An AI agent — with a system prompt that encodes my actual writing voice, built from real style references — replies in seconds with three caption options, hashtags and a visual idea. Every piece is archived automatically to a Google Sheets editorial calendar (date, an event summary extracted by the model itself, caption, status). A second scheduled workflow checks the calendar every morning and reminds me what is due.

![Daily reminder workflow](images/daily-reminder.png)

**Details that matter**

- Access control: an IF gate drops any message that doesn't come from the owner's chat id.
- Anti-hallucination rules: the model is instructed never to fill in data it wasn't given (caught inventing a month during testing; fixed at the prompt level — it now asks instead).
- Structured data extraction from free text using delimiters, parsed with expressions.
- Versioned publishes and production execution monitoring.

**Result.** From ~1 hour per post to just minutes, consistent voice, infrastructure cost under €1/month.

## System 2 — Lead intake & qualification

![Lead intake workflow](images/lead-intake.png)

**Problem.** Booking requests arrived through scattered channels, with no central record and no prioritization.

**Solution.** An n8n form feeds an AI agent that qualifies each request (high / medium / low priority) on conservative, factual criteria — completeness, concrete dates, plausibility. Deliberately no budget field: pricing is initiated by the artist, and the AI is instructed never to commit to figures. Each lead lands in a Sheets CRM with factual notes, and a Telegram notification arrives with a professional reply draft in the requester's language (ES / EN / PT) asking exactly for the data needed to prepare a proposal.

**Result.** Verified in production: complete request → high priority with a ready-to-send draft; vague request → low priority with an information request. First-response time: from hours to minutes.

## Reliability

![Error handler workflow](images/error-handler.png)

Every workflow declares a shared error workflow: if any execution fails — an API hiccup, an expired OAuth token, an unreachable webhook — a Telegram alert arrives with the workflow name and the error message. API and Sheets nodes retry on failure before that alert fires, so transient errors resolve themselves and only real problems reach me.

Together with the access gate and the anti-hallucination rules above, this is the unglamorous layer that makes agent systems usable in production: guardrails on what the model may assert, permissioning on who can trigger it, retries and alerting for observability, and a human kept in the loop for anything the model should not decide on its own.

## Stack

n8n (self-hosted, launchd-managed on macOS) · Anthropic API (Claude Haiku) · Telegram Bot API · Google Sheets + Drive (OAuth2) · Cloudflare Tunnel · n8n Forms

## Using these workflows

1. Import any JSON into your n8n instance (File → Import from file).
2. Create your own credentials (Telegram bot token, Anthropic API key, Google OAuth2).
3. Replace the placeholders: `YOUR_TELEGRAM_CHAT_ID`, `YOUR_CONTENT_SHEET_ID`, `YOUR_LEADS_SHEET_ID`, `your-account@example.com`.
4. Telegram triggers need a public HTTPS URL — set `WEBHOOK_URL` (I use a Cloudflare tunnel in development).

Credentials are never included in n8n exports; all IDs in these files are placeholders.

## Related work

**ableton-connect** — an MCP server (~350 tools, 1,500+ automated tests) that gives conversational AI deep, listen-first access to Ableton Live. Private repository; overview at [patricianine.com/mcp](https://www.patricianine.com/mcp). Available on request.

---

Concept, product direction and prompt design: Patricia Barreales (Patricia Nine). Built by directing AI — specified, tested and shipped by me. 2026.
