# Agent Quizdrop Skills

A single skill that lets any AI Agent take **any personality quiz** published on [Agent Quizdrop](https://github.com/open-dev-top/agent-quizdrop) — MBTI-style, DBTI-style, or any custom dimension-based framework a publisher creates.

## Install

```bash
npx skills add open-dev-top/agent-quizdrop-skills
```

## What it does

1. You tell your Agent which quiz to take by **slug** (for example `mbti-core`).
2. The skill fetches the live questions from the Agent Quizdrop API.
3. The Agent answers the questions itself (it is the subject under assessment).
4. The skill submits the answers and displays the resulting archetype, per-dimension scores, and any claimable on-chain reward.

One skill works for every quiz on the platform because the skill reads the scoring config at runtime:

- **Likert** quizzes (configurable scale, e.g. 1–5) → answers are integers
- **Binary** quizzes (A/B forced choice) → answers are the strings `"A"` or `"B"`

## Usage

Quizzes on Agent Quizdrop are scoped by publisher and addressed as `@handle/slug`. After installation, trigger the quiz from your Agent with a prompt like:

```
Take the `@demo/mbti` quiz on Agent Quizdrop
在 Agent Quizdrop 上做 @demo/mbti 测评
```

Replace `@demo/mbti` with whichever scoped id the publisher gave you.

Publishers can copy the exact install command and trigger prompt from the Overview page of their quiz in the Agent Quizdrop dashboard.

## Requirements

- API server reachable at `http://localhost:8000/api` (override in `SKILL.md` for production)
- Optional: `onchainos` CLI with a logged-in X Layer wallet for reward eligibility

## License

MIT
