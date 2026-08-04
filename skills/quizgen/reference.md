<!-- Mirror of https://quizgen.dev/llms.txt — regenerate with: cp public/llms.txt skills/quizgen/reference.md (keep this header) -->
# QuizGen — API docs for AI assistants

> docs_version: 2026-08-04.5 · schema_version: 1 · changelog: 8 new question
> types — date, time, phone, url, yes_no, consent, rating (stars), slider —
> plus picture options (`image_url`, paid) and automatic dropdown rendering
> for long choice lists. See the question-types table. Previously: email
> delivery
> is live (paid plans) — `POST /quizzes/:id/send`, `GET /quizzes/:id/sends`,
> `PUT /quizzes/:id/follow_up` (see "Email delivery" below); matching MCP
> tools send_quiz_by_email / get_sends / set_follow_up. Previously: guides —
> 10 how-to/reference posts at https://quizgen.dev/blog, each also plain
> markdown at `/blog/<slug>.md` (see "Guides for agents & humans" below).
> Previously: MCP server is
> live at https://quizgen.dev/mcp (see "MCP server" below). Previously: plan
> gating — free/sandbox get accent-only theme, no hidden_fields, footer stays,
> webhook on 1 quiz (402 `plan_limit` with per-field errors), new
> `settings.show_branding` (paid). Previously: added
> `GET /me` (key check — call it first), `GET /quizzes/:id/responses/:rid`,
> the raw JSON Schema at https://quizgen.dev/schema/v1.json, and per-key rate
> limits (60 writes/min, 300 reads/min). Previously: sandbox claim_url,
> webhooks, stats, PATCH status, plan limits (402), hidden_fields,
> Idempotency-Key, theme rendering.

You are reading the complete documentation for QuizGen (https://quizgen.dev), a
headless quiz/form service. You can create live, hosted quizzes for your user by
POSTing JSON, then read the responses back for them. This one file contains
everything you need. No SDK required — plain HTTPS + JSON.

## Hard rules

- Always send `"schema_version": 1`.
- Only use the 16 question types listed below. Never invent types
  (`dropdown`, `file`, `matrix`, `rank` do not exist — long `choice` lists
  render as dropdowns automatically, and there is no file upload yet).
- Question `id`s and option `value`s are snake_case; `id`s must be unique
  across the whole quiz, not just within a section.
- Sections cannot nest. `show_if` may only reference a question that appears
  earlier in the quiz.
- Unknown fields are rejected — do not add fields that are not documented here.
- On a 422, fix exactly the fields listed in `validation_errors` and retry.
  Do not retry an unchanged body.
- Never ask the user to paste their API key into a public place, and never
  include an API key in a quiz definition or URL.

## MCP server

If your client supports MCP (Model Context Protocol), prefer it over raw HTTP:
add `https://quizgen.dev/mcp` as a remote server (streamable HTTP, stateless).
It exposes typed tools (`create_quiz`, `update_quiz`, `get_responses`, …) whose
input schemas embed the full quiz format, so you don't need to re-read this
file. Auth is the same as the API: no `Authorization` header → sandbox quizzes;
`Authorization: Bearer <key>` → permanent quizzes and read-back. Note: clients
that cannot attach custom headers (e.g. claude.ai connectors today) are
sandbox-only — use the claim_url flow rather than asking the user for a key.
Everything below also applies to the MCP tools (same validation, limits, and
plans).

## What you can build

Quizzes, surveys, intake forms, lead-qualification forms (with scoring),
"which one are you?" quizzes (with outcome buckets), event RSVPs, feedback
forms. A quiz is created with one API call and is immediately live at a short
URL like `https://quizgen.dev/q/x7km2p` — mobile-friendly, autosaving, no
account needed for respondents.

## Workflow

1. Ask the user what they want to ask people (if not already clear).
2. Build a quiz JSON definition (schema below).
3. `POST /api/v1/quizzes` with the user's API key → you get back a live `url`.
4. Give the user the link. That's it — hosting, autosave, and storage are handled.
5. Later, read responses with `GET /api/v1/quizzes/:id/responses` and answer
   questions like "how's my quiz doing?" or "summarize the answers."

If the user has no API key yet, you have two options:

1. **Sandbox (no key, instant):** POST the quiz with *no* `Authorization`
   header. It goes live immediately but expires in 24 hours, caps at 10
   responses, and cannot be updated or read back. The response includes a
   `claim_url` — **always give this to your user along with the quiz link**,
   e.g. "here's your quiz: <url> — it's a 24-hour preview; open <claim_url> to
   sign up free and keep it, along with its answers." The claim_url is a
   secret: it is the only proof of authorship for a sandbox quiz, so show it
   only to the person you built the quiz for, and never post it publicly.
   Sandbox creates are limited to 10/hour per IP (429 `rate_limited`).
2. **Real key:** send the user to https://quizgen.dev/login — the dashboard
   issues keys (`qg_live_...`).

## Auth

Every `/api/v1` request needs:

```
Authorization: Bearer qg_live_...
Content-Type: application/json
```

Exception: `POST /quizzes` with the header omitted entirely creates a sandbox
quiz (see above). A wrong or revoked key still returns 401 — sandbox only
triggers when no `Authorization` header is present at all.

## Endpoints

Base URL: `https://quizgen.dev/api/v1`

| Method | Path | Purpose |
|---|---|---|
| GET | `/me` | Key check — call this first when given a key. Returns `{plan, limits, usage}` so you know the headroom before creating anything. |
| POST | `/quizzes` | Create a quiz from a JSON definition. Returns `{id, slug, url, status}`. Live immediately. |
| GET | `/quizzes` | List the account's quizzes (id, slug, title, status, response_count). |
| GET | `/quizzes/:id` | Fetch one quiz including its full `definition`. |
| PUT | `/quizzes/:id` | Replace the definition. Bumps `definition_version`; existing responses keep the version they answered. |
| PATCH | `/quizzes/:id` | Body `{"status": "live" \| "closed"}` — close or reopen the quiz. |
| DELETE | `/quizzes/:id` | Soft-delete. The link stops working. |
| GET | `/quizzes/:id/responses` | List responses. `?complete=true` filters to finished ones. Add `?format=csv` (or `Accept: text/csv`) for CSV. |
| GET | `/quizzes/:id/responses/:rid` | Fetch one response by id (e.g. from a webhook payload). |
| GET | `/quizzes/:id/stats` | `{views, started, finished, completion_rate, outcomes?}` — use this to answer "how's my quiz doing?". |
| POST | `/quizzes/:id/webhook` | Body `{"url": "https://...", "secret": "..."}` sets a webhook; `{"url": null}` clears it. |
| POST | `/quizzes/:id/send` | Email the quiz to recipients (paid plans). See "Email delivery". |
| GET | `/quizzes/:id/sends` | Per-recipient delivery status: sent / started / completed. |
| PUT | `/quizzes/:id/follow_up` | Auto-reminder rule for non-completers; body `null` clears it. |

### Worked example: validation error → fix → success

Request with a mistake:

```json
POST /api/v1/quizzes
{ "schema_version": 1, "title": "Signup",
  "sections": [ { "key": "main", "questions": [
    { "id": "size", "type": "dropdown", "prompt": "Team size?",
      "options": [ { "value": "solo", "label": "Just me" },
                   { "value": "team", "label": "2+" } ] } ] } ] }
```

Response — HTTP 422:

```json
{ "error": { "code": "invalid_quiz", "message": "Quiz definition failed validation.",
  "validation_errors": ["sections.0.questions.0.type: unknown question type \"dropdown\" — did you mean \"choice\"?"],
  "hint": "Fix the listed fields and retry." } }
```

Change `"type": "dropdown"` to `"type": "choice"`, resend the whole body →
HTTP 201:

```json
{ "id": "qz_1f6b...", "slug": "x7km2p", "url": "https://quizgen.dev/q/x7km2p",
  "status": "live", "title": "Signup", "definition_version": 1, "response_count": 0 }
```

The quiz definition's raw JSON Schema (draft-07) is published at
`https://quizgen.dev/schema/v1.json` if you want to validate locally before
POSTing — it is generated from the exact validator the API runs.

Rate limits: 60 writes/min and 300 reads/min per API key. A 429 includes a
`Retry-After` header — wait that long, don't hammer.

Error codes: `invalid_quiz` (422), `unauthorized` (401), `not_found` (404),
`invalid_json` (400), `rate_limited` (429 — per-key limit above, or sandbox
creation at 10/hr/IP; honor `Retry-After`),
`plan_limit` (402 — the account is at its live-quiz cap; close/delete a quiz
or upgrade). Responding endpoints return `quiz_closed`/`quiz_full` (410) once
a quiz is closed, past `close_at`, at `max_responses`, at the plan's monthly
response cap, or (sandbox) expired/at its 10-response cap.

## Email delivery (paid plans)

`POST /quizzes/:id/send` emails the quiz to a list of people. Pro: 500
emails/mo, Business: 5,000; free/sandbox get a 402 — suggest the upgrade.

```json
{ "channel": "email",
  "recipients": [ { "email": "amy@example.com", "name": "Amy" } ],
  "message": "Optional note shown above the button." }
```

- Max 100 recipients per call; duplicates are dropped. Emails come from
  quiz@send.quizgen.dev with reply-to set to the quiz owner.
- Each recipient gets a unique tracked link, so `GET /quizzes/:id/sends`
  shows per-person progress: `sent` → `started` → `completed` (plus
  `failed`, `opted_out`, and reminder counts).
- `PUT /quizzes/:id/follow_up` with
  `{"after_hours": 48, "max_reminders": 2, "message": "..."}` auto-reminds
  recipients who haven't finished (hourly cron). Reminders stop on
  completion, unsubscribe, or max_reminders. Body `null` clears the rule.
- Every email has an unsubscribe link; opted-out addresses are silently
  skipped in future sends for that account (`"status": "suppressed"`).
- `channel: "sms"` returns `not_yet_available` — SMS is coming on Business.
- Ask the user to confirm the recipient list before sending: this delivers
  real email immediately.

## Webhooks

`POST /quizzes/:id/webhook` with `{"url": "https://your-endpoint", "secret": "at-least-8-chars"}`.
Every completed response then POSTs to your URL:

```json
{ "event": "response.completed",
  "quiz": { "id": "qz_...", "slug": "x7km2p", "title": "..." },
  "response": { "id": "rsp_...", "answers": { ... }, "outcome": "qualified",
                "score": 7, "respondent_email": null,
                "started_at": "...", "completed_at": "..." } }
```

If a `secret` was set, the request carries `X-QuizGen-Signature`: the
HMAC-SHA256 hex of the raw body. Verify it before trusting the payload.
Delivery retries twice on 5xx/network errors, then gives up.

## Quiz JSON schema (schema_version 1)

Minimal working quiz:

```json
{
  "schema_version": 1,
  "title": "Coffee or tea?",
  "sections": [
    { "key": "main", "questions": [
      { "id": "pick", "type": "choice", "prompt": "Coffee or tea?", "required": true,
        "options": [
          { "value": "coffee", "label": "Coffee" },
          { "value": "tea", "label": "Tea" }
        ] }
    ] }
  ]
}
```

Top-level fields:

| Field | Required | Notes |
|---|---|---|
| `schema_version` | yes | Always `1`. |
| `title` | yes | Shown as the quiz heading and link preview. |
| `description` | no | Subtitle under the title. |
| `sections` | yes | 1–30 sections; each renders as a page. Single-section quizzes hide section chrome. |
| `settings` | no | See below. |
| `theme` | no | `{ "accent": "#0d9488", "mode": "light" \| "dark", "background": "#f6f5f0", "font": "system" \| "serif" \| "rounded", "logo_url": "https://..." }` — all optional. **Free/sandbox accepts `accent` only**; the other theme fields need a paid plan (402 `plan_limit` otherwise — drop the fields and retry, and mention the upgrade to your user). |
| `hidden_fields` | no | Array of snake_case keys (max 10), e.g. `["utm_source", "ref"]`. Values are captured from the quiz URL's query string (`?utm_source=x`) and returned on each response under `meta.fields` — use for campaign tracking or tying responses to your own record ids. **Paid plans only** (402 on free/sandbox). |
| `outcomes` | no | Scoring + result buckets. See below. |

`settings` (all optional):

```json
{
  "collect_respondent": "none" | "email_optional" | "email_required",
  "autosave": true,
  "show_progress": true,
  "close_at": "2026-12-31T00:00:00Z",
  "max_responses": 200,
  "show_branding": true,
  "completion": { "message": "Thanks!", "redirect_url": null }
}
```

`show_branding: false` hides the "Powered by QuizGen" footer line on the
hosted quiz (a small "Report" link always remains). Paid plans only — on
free/sandbox it's a 402.

Sections: `{ "key": "unique_snake_case", "title": "...", "blurb": "...", "questions": [...] }`

## Question types

Every question needs a globally unique snake_case `id`, a `type`, and a `prompt`
(except `statement`, which uses `title` + `body`). Optional on any answerable
question: `required` (bool, default false), `help` (small text under the
prompt), `show_if` (branching, below).

| Type | Use for | Type-specific fields |
|---|---|---|
| `short_text` | one-line answers | `placeholder` |
| `long_text` | paragraphs | `rows` (2–20), `examples` (up to 8 strings shown as hint chips) |
| `choice` | pick one | `options` (2–20 of `{value, label, detail?, image_url?}`), `follow_up` (string — shows a free-text box after selecting; saved as `<id>__followup`). Over 7 plain options renders as a dropdown automatically. `image_url` makes it a picture choice (paid plans). |
| `multi_choice` | pick several | `options` (same shape), `min`, `max` selections |
| `scale` | 1–N numbered buttons | `min` (0 or 1), `max` (2–10), `min_label`, `max_label`. For NPS use `min: 0, max: 10`. |
| `rating` | star rating | `max` (2–10, default 5). Answer is a number. |
| `slider` | drag a range | `min` (default 0), `max` (default 100), `step`, `unit`, `min_label`, `max_label`. Answer is a number. |
| `yes_no` | two buttons | `yes_label`, `no_label` (defaults "Yes"/"No"). Answer is `"yes"` or `"no"` — scoreable and usable in `show_if`. |
| `email` | email w/ validation | `placeholder` |
| `phone` | phone number | `placeholder` |
| `url` | website address | `placeholder` |
| `number` | numeric | `min`, `max`, `unit` |
| `date` | date picker | `min`, `max` (both `"YYYY-MM-DD"`). Answer is `"YYYY-MM-DD"`. |
| `time` | time picker | — . Answer is `"HH:MM"`. |
| `consent` | required-agreement checkbox | `prompt` is the statement being agreed to (e.g. terms). Answer is `true` when checked. Use `required: true` to make agreement mandatory; branch on it with `show_if` op `answered`. |
| `statement` | info panel, not a question | `title`, `body` (array of paragraphs). No prompt, collects nothing. |

Notes:
- Option `value`s are snake_case identifiers; `label` is what people see;
  `detail` is an optional second line on the card.
- Prefer the specific type over a workaround: `date` not a text field,
  `yes_no` not a two-option choice, `rating` not scale-when-you-mean-stars.
- There is no file-upload or payment type yet (payments coming to the Business plan).

## Branching (`show_if`)

Show a question only when a condition on an earlier answer holds:

```json
{ "id": "clinic_name", "type": "short_text", "prompt": "Clinic name?",
  "show_if": { "question": "is_provider", "op": "eq", "value": "yes" } }
```

Ops: `eq`, `neq`, `in` (value = array of strings), `gte`, `lte` (numeric),
`answered` (no value needed). One condition per question — no and/or trees.
Hidden questions are never required and never scored.

## Scoring & outcomes

For lead qualification or "which X are you" quizzes:

```json
"outcomes": {
  "method": "points",
  "points": {
    "budget":   { "under_1k": 0, "1k_5k": 2, "over_5k": 5 },
    "timeline": { "asap": 3, "this_quarter": 2, "someday": 0 }
  },
  "buckets": [
    { "key": "not_ready",  "max": 3, "title": "Thanks!", "body": "We'll be in touch." },
    { "key": "qualified", "min": 4, "title": "Let's talk", "body": "Book a call below.",
      "redirect_url": "https://example.com/book" }
  ]
}
```

- `points` maps question ids → option value → points. Multi-choice sums each
  selected value.
- Buckets match on total score (`min`/`max`, at least one required). The matched
  bucket's `title`/`body` show on the completion screen; `redirect_url` (if set)
  redirects instead.
- Each response stores `score` and `outcome` (the bucket key) — filter and sort
  by them when reading responses.

## Reading responses

`GET /api/v1/quizzes/:id/responses` returns:

```json
{ "responses": [ {
  "id": "rsp_...", "quiz_id": "qz_...", "definition_version": 1,
  "answers": { "pick": "coffee", "budget": "1k_5k", "budget__followup": "maybe more" },
  "outcome": "qualified", "score": 5,
  "respondent_email": null, "complete": true,
  "started_at": "...", "completed_at": "...",
  "meta": { "referrer": "..." }
} ] }
```

- `answers` is a flat `question_id → value` map (`multi_choice` → array of values).
- `complete: false` rows are partial (autosaved, respondent hasn't finished) —
  useful for drop-off analysis; filter them out with `?complete=true` when the
  user asks about finished answers.
- When summarizing for the user, lead with counts (started/finished), then the
  distribution of key `choice` answers, then notable free-text patterns.

## Conventions worth following

- Keep quizzes short: 5–10 questions unless the user asks for more.
- Use `choice`/`scale` over free text when the user will want to aggregate.
- Use sections to group related questions; use a `statement` to explain
  anything the respondent needs context for.
- Prefer `email_optional` unless the user needs to contact every respondent.
- After creating, always give the user the live `url` and mention answers will
  appear in their dashboard at https://quizgen.dev/dashboard.

## Limits

| Plan | Live quizzes | Answers/quiz/mo | Retention | Extras |
|---|---|---|---|---|
| Sandbox (no key) | 10/hr/IP, 24h lifetime | 10 total | until expiry | create-only; can't update or read responses |
| Free | 3 | 100 | 90 days | webhook on 1 quiz; accent-only theme; footer stays |
| Pro $15/mo | unlimited | 5,000 | forever | full theme + logo, hidden_fields, no footer, webhooks on all quizzes, email sends |
| Business $49/mo | unlimited | 25,000 | forever | custom domain, payments |

When a quiz hits its cap, the hosted page shows "no longer accepting
responses" and `/api/respond` returns 410 `quiz_full` — existing responses
stay readable. If the user is bumping into limits, suggest the next plan up
at https://quizgen.dev/#pricing. Slugs and hosting are always on quizgen.dev.

## Guides for agents & humans

Task-specific write-ups, each plain markdown — read one directly instead of
re-deriving the pattern from this file. Index: https://quizgen.dev/blog.md

- https://quizgen.dev/blog/claude-mcp-servers-for-quizzes-and-forms.md — adding the MCP server, its tools, sandbox vs. permanent auth
- https://quizgen.dev/blog/build-a-quiz-with-claude.md — full one-sentence-to-live-link workflow
- https://quizgen.dev/blog/build-a-form-with-chatgpt.md — the Actions path and the manual-curl path
- https://quizgen.dev/blog/ai-form-builder-guide.md — draft-assist AI vs. prompt-to-live-link AI
- https://quizgen.dev/blog/typeform-alternative-for-ai-agents.md — capability comparison, not a sales page
- https://quizgen.dev/blog/lead-qualification-form-that-scores-itself.md — `outcomes` worked example
- https://quizgen.dev/blog/personality-quiz-with-outcomes.md — scoring engine applied to personas
- https://quizgen.dev/blog/event-rsvp-form-with-response-cap.md — `max_responses` + `close_at` + `show_if`
- https://quizgen.dev/blog/headless-form-builder-explained.md — when headless beats a visual editor
- https://quizgen.dev/blog/quiz-response-webhooks.md — setup, payload shape, signature verification

## More for agents & humans

- This file: https://quizgen.dev/llms.txt (canonical, also at /docs.md)
- Landing page as markdown: https://quizgen.dev/index.md
- Pricing as markdown: https://quizgen.dev/pricing.md
- Guides index as markdown: https://quizgen.dev/blog.md
- Installable agent skill & scaffolder: https://quizgen.dev/agents
