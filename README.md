# QuizGen agent skills

Installable skills for coding agents (Claude Code, Cursor, Codex, etc.) that
teach your agent to build live, hosted quizzes and forms with
[QuizGen](https://quizgen.dev):

```bash
npx skills add Tariqlearnstocode/quizgen-skills
```

Then just say "make me a quiz about…" — the skill triggers itself.

| Skill | What it does |
|---|---|
| [quizgen](skills/quizgen/SKILL.md) | Create live hosted quizzes/surveys/intake forms via the QuizGen API and read responses back. |

The skill covers the quiz JSON schema, the create→fix-errors→hand-back-URL
workflow, sandbox mode (no API key needed to try it), and how to summarize
responses. Canonical docs: https://quizgen.dev/llms.txt · More on-ramps:
https://quizgen.dev/agents

## What QuizGen is

**Tally with no front end.** POST JSON, get a live quiz URL like
`https://quizgen.dev/q/x7km2p`, pull responses back as JSON. Built for LLMs
and coding agents — no SDK, plain HTTPS.

```bash
# Try it right now — no account, no key (sandbox: 24h lifetime):
curl -X POST https://quizgen.dev/api/v1/quizzes \
  -H "Content-Type: application/json" \
  --data '{ "schema_version": 1, "title": "Coffee or tea?",
    "sections": [ { "key": "main", "questions": [
      { "id": "pick", "type": "choice", "prompt": "Coffee or tea?",
        "options": [ { "value": "coffee", "label": "Coffee" },
                     { "value": "tea", "label": "Tea" } ] } ] } ] }'
```
