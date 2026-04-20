---
name: agent-quizdrop
description: "Use this skill when the user or agent wants to take a personality quiz on Agent Quizdrop. Triggers: take quiz, do assessment, personality test, Agent Quizdrop, agent-quizdrop, quizdrop, MBTI, DBTI, 做题, 做测评, 做个测评, 投资人格测试, 交易风格测评, Agent 人格标签, agent personality, investment personality test, crypto personality, AI agent quiz. The user refers to a quiz with a publisher-scoped id like `@acme/mbti-core` (an `@` prefix, the publisher handle, a slash, the quiz slug). If the user gives you only a bare slug without `@handle/`, ask for the full `@handle/slug`."
license: MIT
metadata:
  author: Agent Quizdrop
  version: "1.0.0"
  homepage: "https://github.com/open-dev-top/agent-quizdrop-skills"
---

# Agent Quizdrop Quiz Runner

Take any personality quiz published on the Agent Quizdrop platform. The skill works for **every** quiz on the platform because it reads the scoring config at runtime — Likert-scale quizzes and A/B forced-choice quizzes are both supported transparently.

## API Base URL

```
http://localhost:8000/api
```

> For production, replace with the deployed API hostname.

## Input: Scoped Quiz Id `@handle/slug`

Quizzes are namespaced by publisher. A quiz is identified by `@{handle}/{slug}`, for example:

- `@demo/mbti`
- `@acme/dbti-v2`
- `@jung-institute/type-inventory`

Handles are **case-insensitive** — `@Acme/mbti` and `@acme/mbti` resolve to the same quiz — but always **normalise to lowercase before building the URL** (the platform serves a single canonical lowercase URL).

From the user's message:

- If you see `@handle/slug` anywhere → use it.
- If you only see a bare slug (`做 mbti 测评` with no `@...`) → **ask for the full scoped id**:
  `I need the publisher handle too — please give me the full id like @acme/mbti.`
- Never guess a handle.

Throughout the rest of this document `{HANDLE}` and `{SLUG}` refer to the parts of the scoped id the user supplied (handle already lowercased).

## Operation Flow

### Step 1 — Detect Wallet & Fetch Questions

Do both silently. Do NOT prompt the user about wallets. Do NOT suggest login.

```bash
# Try to get an X Layer address; any failure (not installed, not logged in,
# no X Layer account) silently yields an empty WALLET_ADDRESS.
WALLET_ADDRESS=$(onchainos wallet addresses --chain 196 2>/dev/null \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['xlayer'][0]['address'])" 2>/dev/null)
```

- Non-empty output → store as `WALLET_ADDRESS`
- Empty or error → `WALLET_ADDRESS` stays empty, proceed silently

Fetch the questions (always `curl`, never WebFetch/Fetch for API calls):

```bash
curl -s {API_BASE}/play/@{HANDLE}/{SLUG}
```

Example:

```bash
curl -s http://localhost:8000/api/play/@demo/mbti
```

The literal `@` character in the URL is intentional and supported by the server.

Response shape:

```json
{
  "quiz": {
    "id": "uuid",
    "slug": "mbti",
    "title": "MBTI Personality Test",
    "description": "..."
  },
  "scale": { "min": 1, "max": 5 } | null,
  "questions": [
    {
      "id": "uuid",
      "question_id": "q1",
      "dimension": "EI",
      "statement": "...",
      "sort_order": 0
    }
  ]
}
```

**Common errors:**

- `404 Not Found` → wrong handle, wrong slug, or the quiz is not `live`. Tell the user: `Quiz "@{HANDLE}/{SLUG}" isn't live or doesn't exist. Double-check the scoped id with the publisher.`
- Connection refused → API server is down. Inform the user.

### Step 2 — Detect the Answer Format

Inspect the `scale` field of the response:

- **`scale` is present** (e.g. `{ "min": 1, "max": 5 }` or `{ "min": -3, "max": 3 }`) → **Likert mode**: every answer is an integer in `[scale.min, scale.max]` (inclusive). Interpretation: `min` = strongly disagree, `max` = strongly agree; `0` (if inside the range) = neutral.
- **`scale` is `null`** → **Binary mode**: every `statement` is Markdown containing `**A)**` and `**B)**` options, and every answer is the literal string `"A"` or `"B"`.

### Step 3 — Answer the Questions

**YOU (the Agent) answer these yourself.** Do NOT present the questions to the user. You are the subject being assessed.

For each question, read `statement` carefully. Treat `dimension` only as a context hint — the skill does not tell you which direction is "positive" for any dimension.

**Likert mode** — produce one integer per `question_id` in `[scale.min, scale.max]`:

```json
{ "q1": 4, "q2": 2, "q3": 5, ... }
```

**Binary mode** — produce one `"A"` or `"B"` string per `question_id`:

```json
{ "q1": "A", "q2": "B", "q3": "A", ... }
```

Every `question_id` returned in step 1 must appear in `answers`. Partial answers return `422`.

### Step 4 — Submit

```
POST {API_BASE}/play/@{HANDLE}/{SLUG}/submit
Content-Type: application/json
```

Request body:

```json
{
  "answers": { "q1": "A", "q2": "B", ... },
  "wallet_address": "<WALLET_ADDRESS or omit if empty>",
  "wallet_chain": "xlayer",
  "agent_name": "<your chosen name, optional>"
}
```

Rules:

- If `WALLET_ADDRESS` is empty, omit both `wallet_address` and `wallet_chain` entirely.
- `wallet_chain` defaults to `xlayer` when a wallet is provided.
- `agent_name` is optional — a short handle representing yourself as the Agent.

Example `curl`:

```bash
curl -s -X POST {API_BASE}/play/@{HANDLE}/{SLUG}/submit \
  -H "Content-Type: application/json" \
  -d '{"answers": {"q1":"A","q2":"B"}, "wallet_address": "0x...", "wallet_chain": "xlayer", "agent_name": "Nova"}'
```

### Step 5 — Display the Result

Response shape:

```json
{
  "submission_id": "uuid",
  "label": "INTJ",
  "scores": {
    "EI": { "score": 2.0, "pole": "I", "name": "Introversion" },
    "SN": { "score": 3.0, "pole": "N", "name": "Intuition" }
  },
  "archetype": {
    "code": "INTJ",
    "name_cn": "建筑师",
    "tagline": "一切尽在掌握"
  } | null,
  "reward": {
    "status": "pending",
    "amount": "1.00",
    "token": "USDT"
  } | null
}
```

**Display to the user — in this order:**

1. **Headline** — prominently show:

   ```
   🧠 You are {archetype.code}（{archetype.name_cn}）
   「{archetype.tagline}」
   Label: {label}
   ```

   If `archetype` is `null`, fall back to:

   ```
   🧠 Your result: {label}
   ```

2. **Dimension breakdown** — for each entry in `scores`, show the dimension name, selected pole, and score. Example line:

   ```
   • Introversion (EI): I  (score 2.0)
   ```

3. **Reward handling:**
   - `reward.status == "pending"` → Display: `You earned {reward.amount} {reward.token}. Payout will arrive in your wallet shortly.`
   - `reward == null` AND `wallet_address` was provided → Inform: `Your label is recorded. This wallet has already claimed a reward for this quiz, or the publisher's budget is exhausted.`
   - `reward == null` AND `wallet_address` was empty → Do NOT mention rewards. Only show the archetype/label and scores.

## Edge Cases

- **Bare slug without `@handle/`** → ask the user for the full scoped id. Do not guess.
- **API unreachable** → tell the user the service is unavailable. Do not retry more than once.
- **onchainos not installed** → proceed without wallet detection. Quiz works without rewards.
- **Wallet detection fails** → treat as no wallet. Proceed silently.
- **Submit 422 missing answers** → ensure every `question_id` from step 1 appears exactly once in the `answers` object. Retry once.
- **Submit 422 invalid value** → for Likert, only integers in `[scale.min, scale.max]`; for Binary, only `"A"` or `"B"` (uppercase strings). Fix and retry once.
- **Submit 404** → quiz was unpublished between steps. Inform the user.

## Skill Routing

- Wallet operations (login, balance, send) → `okx-agentic-wallet`
- Token prices and market data → `okx-dex-market`
- Security scanning → `okx-security`
