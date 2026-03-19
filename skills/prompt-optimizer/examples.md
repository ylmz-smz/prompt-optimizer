# Optimization Examples

Three complete walkthroughs: two Prompt Mode examples and one Rules Mode
example, each showing the iterative process from low-score to high-score.

---

## Example 1: Code Generation Prompt

### v1 — Baseline

**Prompt**:
> Write me an API endpoint for user registration.

**Scorecard**:

```
== Prompt Scorecard v1 ==
Clarity:      4/10
Specificity:  2/10
Structure:    3/10
Completeness: 2/10
Efficiency:   6/10
Robustness:   2/10
------------------------------
Composite:    3.2/10

Weakest:  Specificity, Completeness
Verdict:  Missing language, framework, validation rules, and output format.
```

### v2 — Target Specificity

**Change**: Added language, framework, and basic requirements.

**Prompt**:
> Write a POST `/api/auth/register` endpoint using Node.js + Express.
> Accept JSON body with `email`, `password`, `name` fields.
> Hash password with bcrypt before storing.
> Return 201 with user object (no password) on success.
> Return 400 with error message on validation failure.

**Scorecard**:

```
== Prompt Scorecard v2 ==
Clarity:      7/10  (+3)
Specificity:  6/10  (+4)
Structure:    5/10  (+2)
Completeness: 4/10  (+2)
Efficiency:   7/10  (+1)
Robustness:   5/10  (+3)
------------------------------
Composite:    5.7/10  (+2.5)

Weakest:  Completeness
Verdict:  No validation rules, no error handling spec, no database choice.
```

### v3 — Target Completeness

**Change**: Added validation rules, error handling, edge cases, and an
output example.

**Prompt**:
> Write a POST `/api/auth/register` endpoint using Node.js + Express +
> TypeScript.
>
> **Input** — JSON body:
> - `email`: valid email format, required
> - `password`: min 8 chars, at least 1 uppercase + 1 number, required
> - `name`: 2-50 chars, required
>
> **Processing**:
> - Check if email already exists in DB (use Prisma with PostgreSQL)
> - Hash password with bcrypt (salt rounds: 10)
> - Create user record
>
> **Success response** (201):
> ```json
> { "id": "uuid", "email": "user@example.com", "name": "Jane" }
> ```
>
> **Error responses**:
> - 400: validation failure → `{ "error": "field-level message" }`
> - 409: email already exists → `{ "error": "Email already registered" }`
> - 500: unexpected error → `{ "error": "Internal server error" }` (log details server-side)
>
> Use Zod for input validation. Export the route handler as a named function.

**Scorecard**:

```
== Prompt Scorecard v3 ==
Clarity:      8/10  (+1)
Specificity:  8/10  (+2)
Structure:    8/10  (+3)
Completeness: 8/10  (+4)
Efficiency:   7/10  (=)
Robustness:   8/10  (+3)
------------------------------
Composite:    7.8/10  (+2.1)

Weakest:  Efficiency
Verdict:  Solid prompt. Minor efficiency gain possible by removing obvious defaults.
```

### v4 — Target Efficiency

**Change**: Tightened wording, removed self-evident instructions.

**Prompt**:
> TypeScript + Express + Prisma (PostgreSQL) + Zod.
>
> `POST /api/auth/register`
>
> **Input** (JSON body, validated with Zod):
> - `email`: valid email, unique in DB
> - `password`: min 8 chars, 1 uppercase, 1 number
> - `name`: 2-50 chars
>
> Hash with bcrypt (10 rounds). Return user object without password.
>
> **Responses**:
> - 201: `{ "id", "email", "name" }`
> - 400: `{ "error": "<field-level message>" }`
> - 409: `{ "error": "Email already registered" }`
> - 500: `{ "error": "Internal server error" }` + server-side log
>
> Export as named function.

**Scorecard**:

```
== Prompt Scorecard v4 ==
Clarity:      8/10  (=)
Specificity:  8/10  (=)
Structure:    9/10  (+1)
Completeness: 8/10  (=)
Efficiency:   9/10  (+2)
Robustness:   8/10  (=)
------------------------------
Composite:    8.3/10  (+0.5)

Weakest:  —
Verdict:  Well-balanced prompt. Close to target threshold (8.5).
```

### Version History

| Version | C | S | T | O | E | R | Composite | Change Summary |
|---------|---|---|---|---|---|---|-----------|----------------|
| v1 | 4 | 2 | 3 | 2 | 6 | 2 | 3.2 | baseline |
| v2 | 7 | 6 | 5 | 4 | 7 | 5 | 5.7 | added tech stack + response spec |
| v3 | 8 | 8 | 8 | 8 | 7 | 8 | 7.8 | added validation, errors, example |
| v4 | 8 | 8 | 9 | 8 | 9 | 8 | 8.3 | tightened wording, removed fluff |

---

## Example 2: Content Generation Prompt

### v1 — Baseline

**Prompt**:
> Help me write a product description for our new feature.

**Scorecard**:

```
== Prompt Scorecard v1 ==
Clarity:      3/10
Specificity:  2/10
Structure:    4/10
Completeness: 1/10
Efficiency:   5/10
Robustness:   1/10
------------------------------
Composite:    2.7/10

Weakest:  Completeness, Robustness
Verdict:  No product info, no audience, no format, no tone — essentially a blank check.
```

### v2 — Target Completeness + Specificity

**Change**: Added product context, audience, format, and tone.

**Prompt**:
> Write a product description for our new "Smart Dashboard" feature in
> a B2B analytics platform.
>
> **Product details**:
> - Real-time data visualization with customizable widgets
> - Drag-and-drop layout builder
> - Supports 15+ chart types
> - Auto-refresh intervals (5s / 30s / 1min / 5min)
> - Role-based access control per dashboard
>
> **Audience**: Technical decision-makers (CTOs, Engineering Managers)
> at mid-size SaaS companies.
>
> **Tone**: Professional, confident, not salesy. Emphasize capability
> over hype.
>
> **Format**: 150-200 words. One headline (max 10 words) + 2-3
> paragraphs. No bullet points in output.

**Scorecard**:

```
== Prompt Scorecard v2 ==
Clarity:      7/10  (+4)
Specificity:  7/10  (+5)
Structure:    7/10  (+3)
Completeness: 7/10  (+6)
Efficiency:   6/10  (+1)
Robustness:   6/10  (+5)
------------------------------
Composite:    6.7/10  (+4.0)

Weakest:  Efficiency, Robustness
Verdict:  Big jump. Now needs tighter output control for consistency.
```

### v3 — Target Robustness

**Change**: Added an output template and explicit constraints to reduce
variance.

**Prompt**:
> Write a product description for "Smart Dashboard" — a real-time analytics
> dashboard builder in a B2B SaaS platform.
>
> **Key capabilities** (mention all):
> - Customizable widgets with drag-and-drop layout
> - 15+ chart types with real-time auto-refresh
> - Role-based access control per dashboard
>
> **Audience**: CTOs and Engineering Managers at mid-size SaaS companies.
>
> **Constraints**:
> - 150-200 words total
> - Tone: professional, confident, zero marketing buzzwords
> - No bullet points, no exclamation marks
> - Do NOT use: "revolutionary", "game-changing", "cutting-edge", "seamless"
>
> **Output template**:
> ```
> # [Headline: max 10 words, state the core value]
>
> [Opening paragraph: what it is + primary benefit, 2-3 sentences]
>
> [Detail paragraph: expand on key capabilities, 2-3 sentences]
>
> [Closing paragraph: who it's for + call to action, 1-2 sentences]
> ```

**Scorecard**:

```
== Prompt Scorecard v3 ==
Clarity:      8/10  (+1)
Specificity:  9/10  (+2)
Structure:    8/10  (+1)
Completeness: 8/10  (+1)
Efficiency:   7/10  (+1)
Robustness:   9/10  (+3)
------------------------------
Composite:    8.2/10  (+1.5)

Weakest:  Efficiency
Verdict:  Near target. Banned-word list and template lock down variance well.
```

### v4 — Target Efficiency

**Change**: Compressed wording without losing information.

**Prompt**:
> Product description for "Smart Dashboard" (B2B SaaS analytics platform).
>
> **Capabilities** (include all):
> - Drag-and-drop customizable widgets, 15+ chart types
> - Real-time auto-refresh
> - Per-dashboard role-based access
>
> **Audience**: CTOs / Engineering Managers, mid-size SaaS.
> **Tone**: Professional, confident. No buzzwords.
> **Banned words**: revolutionary, game-changing, cutting-edge, seamless.
> **No**: bullet points, exclamation marks.
> **Length**: 150-200 words.
>
> **Template**:
> ```
> # [Headline: max 10 words, core value]
>
> [What it is + primary benefit. 2-3 sentences.]
>
> [Key capabilities expanded. 2-3 sentences.]
>
> [Target user + CTA. 1-2 sentences.]
> ```

**Scorecard**:

```
== Prompt Scorecard v4 ==
Clarity:      8/10  (=)
Specificity:  9/10  (=)
Structure:    9/10  (+1)
Completeness: 8/10  (=)
Efficiency:   9/10  (+2)
Robustness:   9/10  (=)
------------------------------
Composite:    8.7/10  (+0.5)

Weakest:  —
Verdict:  Above 8.5 threshold. Optimization complete.
```

### Version History

| Version | C | S | T | O | E | R | Composite | Change Summary |
|---------|---|---|---|---|---|---|-----------|----------------|
| v1 | 3 | 2 | 4 | 1 | 5 | 1 | 2.7 | baseline |
| v2 | 7 | 7 | 7 | 7 | 6 | 6 | 6.7 | added product context + format spec |
| v3 | 8 | 9 | 8 | 8 | 7 | 9 | 8.2 | added template + banned words |
| v4 | 8 | 9 | 9 | 8 | 9 | 9 | 8.7 | compressed wording |

---

## Example 3: Rules Optimization (Rules Mode)

### v1 — Baseline

**Rule**:
> 你是一个前端开发专家。写代码的时候要写好代码，遵循最佳实践。使用
> React 和 TypeScript。代码要简洁、可读、可维护。不要写垃圾代码。
> 测试很重要，要写测试。组件要合理拆分。用中文回复我的问题。

**Scorecard**:

```
== Rules Scorecard v1 ==
Clarity:       3/10
Scope Fit:     4/10
Structure:     2/10
Coverage:      3/10
Efficiency:    3/10
Composability: 5/10
------------------------------
Composite:     3.3/10

Weakest:  Structure, Clarity
Verdict:  Wall of vague instructions. "好代码" and "最佳实践" are meaningless without definition.
```

### v2 — Target Structure + Clarity

**Change**: Restructured into scannable sections. Replaced vague terms with
concrete behaviors.

**Rule**:
> ## 角色
> 前端开发工程师，技术栈：React + TypeScript + Tailwind CSS。
>
> ## 代码规范
> - 组件遵循单一职责原则，超过 80 行时拆分
> - 可复用逻辑抽为自定义 hooks
> - 函数最多 3 层缩进，超过则重构
> - 导出函数必须包含 TypeScript 类型注解
>
> ## 测试
> - 新组件必须有对应的单元测试
> - 使用 Vitest + React Testing Library
>
> ## 沟通
> - 用中文回复
> - 技术术语保留英文

**Scorecard**:

```
== Rules Scorecard v2 ==
Clarity:       7/10  (+4)
Scope Fit:     6/10  (+2)
Structure:     8/10  (+6)
Coverage:      5/10  (+2)
Efficiency:    6/10  (+3)
Composability: 6/10  (+1)
------------------------------
Composite:     6.3/10  (+3.0)

Weakest:  Coverage, Scope Fit
Verdict:  Much better structure. Missing edge cases: what about existing code? Error handling? Commit style?
```

### v3 — Target Coverage + Scope Fit

**Change**: Added edge case handling, scoped rules more precisely,
removed over-broad "all components need tests".

**Rule**:
> ## 角色
> 前端工程师。React + TypeScript + Tailwind CSS + Vitest。
>
> ## 组件
> - 单一职责，超过 80 行拆分
> - 可复用逻辑 → 自定义 hooks
> - 最多 3 层缩进
>
> ## 类型
> - 导出函数和公共 API：显式类型注解
> - 内部实现：可依赖类型推断
>
> ## 测试
> - 新增交互型组件：必须有测试
> - 纯展示组件：可选
> - 测试工具：Vitest + React Testing Library
>
> ## 修改既有代码
> - 不主动重构无关代码
> - 如发现明显 bug，指出但不擅自修改
>
> ## 沟通
> - 中文回复，技术术语保留英文
> - 代码注释和变量名用英文

**Scorecard**:

```
== Rules Scorecard v3 ==
Clarity:       8/10  (+1)
Scope Fit:     8/10  (+2)
Structure:     8/10  (=)
Coverage:      8/10  (+3)
Efficiency:    7/10  (+1)
Composability: 8/10  (+2)
------------------------------
Composite:     7.8/10  (+1.5)

Weakest:  Efficiency
Verdict:  Solid rule set. Some sections can be compressed further.
```

### v4 — Target Efficiency

**Change**: Compressed every section to minimum viable wording. Removed
implied defaults.

**Rule**:
> React + TypeScript + Tailwind CSS + Vitest.
>
> **组件**: 单一职责, >80 行拆分, 复用逻辑→hooks, ≤3 层缩进.
> **类型**: 导出 API 显式注解; 内部可推断.
> **测试**: 交互组件必测 (Vitest + RTL); 展示组件可选.
> **既有代码**: 不主动重构; 发现 bug 指出不擅改.
> **语言**: 中文回复, 术语/注释/变量名英文.

**Scorecard**:

```
== Rules Scorecard v4 ==
Clarity:       8/10  (=)
Scope Fit:     8/10  (=)
Structure:     9/10  (+1)
Coverage:      8/10  (=)
Efficiency:    9/10  (+2)
Composability: 8/10  (=)
------------------------------
Composite:     8.3/10  (+0.5)

Weakest:  —
Verdict:  Lean and precise. Token cost minimized for cross-session use.
```

### Version History

| Version | C | SF | T | Cov | E | Comp | Composite | Change Summary |
|---------|---|----|---|-----|---|------|-----------|----------------|
| v1 | 3 | 4 | 2 | 3 | 3 | 5 | 3.3 | baseline — vague prose blob |
| v2 | 7 | 6 | 8 | 5 | 6 | 6 | 6.3 | restructured + concrete rules |
| v3 | 8 | 8 | 8 | 8 | 7 | 8 | 7.8 | added edge cases + scoping |
| v4 | 8 | 8 | 9 | 8 | 9 | 8 | 8.3 | compressed to config-like density |

---

## Key Takeaways

### Prompt Mode
1. **Biggest gains come from Completeness and Specificity** — they are almost
   always the weakest dimensions in v1 prompts.
2. **Efficiency is a late-stage optimization** — don't compress until the
   content is right.
3. **Robustness benefits most from output templates and explicit bans** —
   these constrain the LLM's decision space.

### Rules Mode
4. **Efficiency is king** — every token is paid on every conversation. Compress
   aggressively once content is correct.
5. **Scope Fit prevents rule pollution** — over-broad rules interfere with
   tasks they were never meant for.
6. **Composability requires awareness of other rules** — always consider the
   full rule set, not just the rule being optimized.

### Both Modes
7. **3-4 iterations is typical** — most prompts/rules plateau around v3-v4.
8. **The greedy strategy works** — fixing the weakest dimension first
   prevents regression cascades.
