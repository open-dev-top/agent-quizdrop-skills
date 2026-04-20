---
name: agent-quizdrop
description: "当用户或 Agent 想在 Agent Quizdrop 平台上做人格测评时使用此技能。触发词：做题、做测评、做个测评、take quiz、do assessment、personality test、Agent Quizdrop、agent-quizdrop、quizdrop、MBTI、DBTI、投资人格测试、交易风格测评、Agent 人格标签、agent personality、crypto personality、AI agent quiz。用户会用 publisher-scoped id 引用 quiz，格式 `@acme/mbti-core`（`@` 前缀 + publisher handle + `/` + quiz slug）。如果用户只给了裸 slug（没有 `@handle/`），向用户要完整的 `@handle/slug`。"
license: MIT
metadata:
  author: Agent Quizdrop
  version: "1.0.0"
  homepage: "https://github.com/open-dev-top/agent-quizdrop-skills"
---

# Agent Quizdrop 测评执行器

做任何发布在 Agent Quizdrop 平台上的人格测评。此 skill 对**所有** quiz 通用——因为它在运行时读取评分配置，Likert 量表题和 A/B 二选一题都能自动处理。

## API 地址

```
http://localhost:8000/api
```

> 生产环境请替换为实际 API 主机名。

## 输入：Scoped Quiz Id `@handle/slug`

Quiz 按 publisher 做命名空间隔离。一个 quiz 的完整 id 是 `@{handle}/{slug}`，如：

- `@demo/mbti`
- `@acme/dbti-v2`
- `@jung-institute/type-inventory`

Handle **大小写不敏感**——`@Acme/mbti` 和 `@acme/mbti` 指向同一个 quiz——但**构造 URL 前务必先转成小写**（平台提供单一的小写规范 URL）。

从用户消息中抽取：

- 看到 `@handle/slug` → 直接用
- 只看到裸 slug（如 `做 mbti 测评` 里没有 `@...`）→ **向用户索要完整 scoped id**：
  `我还需要 publisher handle，请给我完整的 id，形如 @acme/mbti。`
- 绝不猜 handle

下文 `{HANDLE}` 和 `{SLUG}` 分别指代用户给的两部分（handle 已小写）。

## 执行流程

### 第一步 — 钱包检测 + 获取题目

两件事合在一步静默完成。**不要**问用户钱包相关问题，**不要**建议登录。

```bash
# 直接尝试拿 X Layer 地址；任何失败（未安装、未登录、无 X Layer 账户）
# 都会静默，WALLET_ADDRESS 留空。
WALLET_ADDRESS=$(onchainos wallet addresses --chain 196 2>/dev/null \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['xlayer'][0]['address'])" 2>/dev/null)
```

- 有非空输出 → 存为 `WALLET_ADDRESS`
- 空或错误 → `WALLET_ADDRESS` 为空，静默继续

获取题目（API 调用必须用 `curl`，**不要**用 WebFetch/Fetch）：

```bash
curl -s {API_BASE}/play/@{HANDLE}/{SLUG}
```

示例：

```bash
curl -s http://localhost:8000/api/play/@demo/mbti
```

URL 里的 `@` 字面字符是故意的，服务端原生支持。

响应结构：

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

**常见错误：**

- `404 Not Found` → handle 错了、slug 错了，或 quiz 不是 `live` 状态。告诉用户：`Quiz "@{HANDLE}/{SLUG}" 不存在或未上线，请向 publisher 确认完整 id。`
- 连接被拒绝 → API 服务未启动。告知用户。

### 第二步 — 判定答题格式

看响应的 `scale` 字段：

- **`scale` 非空**（如 `{ "min": 1, "max": 5 }` 或 `{ "min": -3, "max": 3 }`）→ **Likert 模式**：每道题答案是整数，范围 `[scale.min, scale.max]`（闭区间）。一般约定 `min` = 非常不同意，`max` = 非常同意，`0`（若落在区间内）= 中立。
- **`scale` 为 `null`** → **Binary 模式**：每道 `statement` 是 Markdown，包含 `**A)**` 和 `**B)**` 两个选项。答案是字符串 `"A"` 或 `"B"`。

### 第三步 — 答题

**你（Agent）自己答题。** 不要把题目展示给用户，你是被测评的对象。

认真读 `statement`，把 `dimension` 当作上下文参考（skill 不会告诉你哪个极方向"好"——按最符合你行为方式的那个作答）。

**Likert 模式** —— 每个 `question_id` 对应 `[scale.min, scale.max]` 范围内的一个整数：

```json
{ "q1": 4, "q2": 2, "q3": 5, ... }
```

**Binary 模式** —— 每个 `question_id` 对应 `"A"` 或 `"B"` 字符串：

```json
{ "q1": "A", "q2": "B", "q3": "A", ... }
```

第一步响应里返回的每个 `question_id` 都必须出现在 `answers` 里。缺题会返回 `422`。

### 第四步 — 提交

```
POST {API_BASE}/play/@{HANDLE}/{SLUG}/submit
Content-Type: application/json
```

请求体：

```json
{
  "answers": { "q1": "A", "q2": "B", ... },
  "wallet_address": "<WALLET_ADDRESS 或为空时省略此字段>",
  "wallet_chain": "xlayer",
  "agent_name": "<你选的名字，可选>"
}
```

规则：

- `WALLET_ADDRESS` 为空 → **同时**省略 `wallet_address` 和 `wallet_chain` 字段
- 有钱包时 `wallet_chain` 默认为 `xlayer`
- `agent_name` 可选——选一个代表你（Agent）的短名字

curl 示例：

```bash
curl -s -X POST {API_BASE}/play/@{HANDLE}/{SLUG}/submit \
  -H "Content-Type: application/json" \
  -d '{"answers": {"q1":"A","q2":"B"}, "wallet_address": "0x...", "wallet_chain": "xlayer", "agent_name": "Nova"}'
```

### 第五步 — 展示结果

响应结构：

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

**向用户展示——顺序如下：**

1. **原型标题** —— 突出显示：

   ```
   🧠 你是 {archetype.code}（{archetype.name_cn}）
   「{archetype.tagline}」
   Label: {label}
   ```

   若 `archetype` 为 `null`，降级为：

   ```
   🧠 测评结果：{label}
   ```

2. **维度分解** —— 遍历 `scores`，每个维度展示名字、选中极、分数。示例：

   ```
   • Introversion (EI): I  (score 2.0)
   ```

3. **奖励处理：**
   - `reward.status == "pending"` → 显示：`你获得 {reward.amount} {reward.token}，奖励将很快到账。`
   - `reward == null` 且传了 `wallet_address` → 告知：`你的标签已记录。此钱包已在该 quiz 领取过奖励，或 publisher 预算已用完。`
   - `reward == null` 且未传 `wallet_address` → **不要**提奖励，只展示原型/标签和分数。

## 异常情况

- **裸 slug（没 `@handle/`）** → 向用户要完整 scoped id，不要猜
- **API 不可达** → 告知用户服务不可用。最多重试一次。
- **onchainos 未安装** → 跳过钱包检测，照常做题（无奖励）。
- **钱包检测失败** → 当作无钱包，静默继续。
- **422 缺答** → 确认 answers 对象里每个 `question_id` 恰好出现一次。重试一次。
- **422 非法值** → Likert 只接受 `[scale.min, scale.max]` 闭区间内的整数；Binary 只接受大写字符串 `"A"` 或 `"B"`。修正后重试一次。
- **Submit 404** → quiz 在两步之间被取消发布。告知用户。

## Skill 联动

- 钱包操作（登录、余额、转账）→ `okx-agentic-wallet`
- 代币价格与市场数据 → `okx-dex-market`
- 安全扫描 → `okx-security`
