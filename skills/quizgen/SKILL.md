---
name: quizgen
description: >
  Create live, hosted quizzes, surveys, and intake forms by POSTing JSON to
  the QuizGen API (quizgen.dev), and read the responses back as JSON. Use
  whenever the user wants to "make a quiz", "make a survey", "make an intake
  form", "collect signups/RSVPs/feedback", "qualify leads", or asks how an
  existing QuizGen quiz is doing. No SDK — plain HTTPS + JSON.
---

# QuizGen: quizzes & forms from a sentence

QuizGen is a headless quiz/form service. You build the quiz JSON, POST it,
and hand the user a live link like `https://quizgen.dev/q/x7km2p` — hosted,
mobile-friendly, autosaving. Later you read responses back and summarize them.

## Workflow

1. Clarify what the user wants to ask people (only if unclear — don't
   interrogate; sensible defaults beat questions).
2. Build the quiz JSON (cheat sheet below; full schema in
   [reference.md](reference.md) or https://quizgen.dev/llms.txt).
3. `POST https://quizgen.dev/api/v1/quizzes` with
   `Authorization: Bearer <key>` and the JSON body.
   - **No key?** Omit the `Authorization` header entirely → a **sandbox**
     quiz: live immediately, expires in 24h, max 10 responses, can't be
     updated or read back. Give the user the link plus: "temporary preview —
     create a free account at https://quizgen.dev/login and give me an API
     key to keep it."
4. On HTTP 422, fix exactly the fields in `validation_errors` and resend the
   whole body. Never retry unchanged.
5. Hand back the `url`. Mention answers appear at
   https://quizgen.dev/dashboard.
6. When asked "how's my quiz doing?":
   `GET /api/v1/quizzes/:id/responses` (`?complete=true` for finished only,
   `?format=csv` for CSV). Lead with counts (started/finished), then choice
   distributions, then free-text patterns.

## Quiz JSON cheat sheet

```json
{
  "schema_version": 1,
  "title": "New Client Intake",
  "sections": [
    { "key": "basics", "title": "Basics", "questions": [
      { "id": "name", "type": "short_text", "prompt": "Your name?", "required": true },
      { "id": "budget", "type": "choice", "prompt": "Budget?",
        "options": [
          { "value": "under_1k", "label": "Under $1,000" },
          { "value": "1k_5k", "label": "$1,000–$5,000" },
          { "value": "over_5k", "label": "Over $5,000", "detail": "Priority onboarding" }
        ] }
    ] }
  ]
}
```

**Types (only these 8):** `short_text`, `long_text` (`rows`, `examples`),
`choice` (`options`, optional `follow_up` free-text), `multi_choice`
(`options`, `min`, `max`), `scale` (`min` 0–1, `max` 2–10, `min_label`,
`max_label`), `email`, `number` (`min`, `max`, `unit`), `statement`
(`title` + `body` paragraphs, collects nothing). No dropdown/date/file/rating.

**Hard rules:** snake_case `id`s unique across the whole quiz; snake_case
option `value`s; no unknown fields; sections don't nest; `show_if` only
references earlier questions.

**Optional powers:** `show_if` branching
(`{ "question": "id", "op": "eq|neq|in|gte|lte|answered", "value": ... }`),
`outcomes` scoring (points per option → buckets with `min`/`max` score,
shown on completion), `settings` (`collect_respondent`, `close_at`,
`max_responses`, `completion.message`/`redirect_url`), `theme`
(`accent` hex, `mode`).

## Conventions

- 5–10 questions unless asked for more; prefer `choice`/`scale` over free
  text when the user will want to aggregate.
- Group related questions into sections; use a `statement` to give
  respondents context.
- `collect_respondent: "email_optional"` unless every respondent must be
  contactable.
- Never put an API key in a quiz, a URL, or anywhere public.

## Endpoints

Base `https://quizgen.dev/api/v1` — `POST /quizzes` (create),
`GET /quizzes` (list), `GET /quizzes/:id` (fetch + definition),
`PUT /quizzes/:id` (replace definition), `DELETE /quizzes/:id` (soft-delete),
`GET /quizzes/:id/responses` (read answers).

Full docs, worked error examples, and plan limits:
https://quizgen.dev/llms.txt
