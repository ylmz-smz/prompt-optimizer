# Scoring Rubric — 6 Dimensions

Each dimension is scored 1-10. Use the anchor examples below to calibrate
your scores. When in doubt, pick the nearest anchor and adjust by ±1.

This rubric covers both **Prompt Mode** and **Rules Mode**. Prompt Mode
dimensions (C/S/T/O/E/R) are listed first, followed by Rules Mode dimensions.

---

# Part I: Prompt Mode

---

## 1. Clarity (C)

**Question**: Would a context-free LLM interpret this unambiguously?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Vague intent, missing critical context | "帮我写一段代码" — no language, no function, no context |
| 5-6 | Clear intent but room for interpretation | "用 Python 写一个排序函数" — which algorithm? in-place? return value? |
| 8-9 | Unambiguous, single valid interpretation | "用 Python 实现快速排序，输入 `list[int]`，原地排序，返回 `None`，包含类型注解" |

**Scoring signals**:
- (-) Pronouns without antecedents ("it", "that", "this")
- (-) Ambiguous scope ("make it better", "optimize this")
- (-) Missing subject or object
- (+) Explicit nouns and verbs
- (+) Defined terms used consistently
- (+) One instruction per sentence

---

## 2. Specificity (S)

**Question**: Are constraints, output format, and expected behavior explicit?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | No constraints, open-ended | "写一篇关于 AI 的文章" — length? audience? tone? format? |
| 5-6 | Some constraints, key gaps remain | "写一篇 1000 字的 AI 技术文章，面向开发者" — tone? structure? depth? |
| 8-9 | Full constraint set, output spec clear | "写一篇 1000 字的技术博客，面向有 3 年经验的前端开发者，介绍 React Server Components 的工作原理，包含一个代码示例，使用二级标题分段，语气专业但不学术" |

**Scoring signals**:
- (-) No mention of output format (JSON, markdown, plain text, etc.)
- (-) No length/scope constraints
- (-) No target audience or tone definition
- (+) Explicit output schema or template
- (+) Defined boundaries ("do X, do NOT do Y")
- (+) Quantified constraints (word count, number of items, etc.)

---

## 3. Structure (T)

**Question**: Is the information logically organized with clear hierarchy?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Wall of text, no separation | A single paragraph mixing role, task, constraints, and examples |
| 5-6 | Basic separation but inconsistent | Has sections but mixes concerns — constraints buried in examples |
| 8-9 | Clean hierarchy, scannable | Clear sections: Role → Context → Task → Constraints → Output Format → Examples |

**Scoring signals**:
- (-) Instructions and examples interleaved randomly
- (-) No headings, bullets, or visual breaks
- (-) Role definition mixed with task details
- (+) Logical section ordering (general → specific)
- (+) Consistent formatting (all constraints in one block)
- (+) Uses markdown structure (headers, lists, code blocks)

---

## 4. Completeness (O)

**Question**: Does it cover context, examples, edge cases, and error handling?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Bare task, no context | "翻译这段文字" — from what language? to what language? domain? |
| 5-6 | Has context, missing edge cases | "将以下英文技术文档翻译成中文，保持专业术语" — what about code blocks? proper nouns? |
| 8-9 | Full coverage with examples | "将以下英文技术文档翻译成中文。保持专业术语原文并在括号内给出中文释义。代码块不翻译。人名地名保留英文。以下是一个翻译示例：[example]" |

**Scoring signals**:
- (-) No examples of expected input/output
- (-) No mention of what to do when input is malformed
- (-) Missing domain context (who, what, why)
- (+) At least one input/output example pair
- (+) Edge case handling instructions
- (+) Explicit "if X, then Y" rules for ambiguous situations

---

## 5. Efficiency (E)

**Question**: Is every sentence carrying necessary information? Zero fluff?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Verbose, redundant, padded | "I would really appreciate it if you could please help me to write a function that sorts a list. The function should take a list as input and return a sorted list. Sorting means arranging elements in order..." |
| 5-6 | Mostly lean, some dead weight | "You are a helpful coding assistant. Please write a Python sort function that takes a list and returns it sorted. Make sure it works correctly." — the first and last sentences add nothing |
| 8-9 | Maximum information density | "Python function: sort `list[int]` ascending, in-place, return `None`. Use quicksort. Include type hints and docstring." |

**Scoring signals**:
- (-) Sentences stating what an LLM already knows ("You are an AI...")
- (-) Pleasantries consuming tokens ("please", "I would appreciate")
- (-) Restating the same constraint in different words
- (+) Every token carries unique information
- (+) Uses concise notation where appropriate
- (+) No "throat-clearing" introductions

---

## 6. Robustness (R)

**Question**: Would 10 runs produce consistent, high-quality outputs?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Highly variable outputs expected | "写点有创意的东西" — each run will produce completely different content |
| 5-6 | Core structure stable, details vary | "写一个 React 登录组件" — structure similar but implementation details (state management, validation, styling) will differ wildly |
| 8-9 | Highly deterministic | "写一个 React 登录组件，使用 React Hook Form + Zod 做表单校验，使用 Tailwind CSS，包含 email 和 password 两个字段，校验失败时在字段下方显示红色错误信息，提交时调用 `authApi.login(data)`" |

**Scoring signals**:
- (-) Leaves key implementation decisions to the LLM
- (-) Multiple valid architectures/approaches, no preference stated
- (-) No output format constraint (LLM may choose markdown, code, prose...)
- (+) Pinned technology choices
- (+) Explicit output format with template
- (+) Decision points pre-resolved ("use X, not Y")

---

---

# Part II: Rules Mode

Rules are persistent system-level instructions injected into every
conversation. The scoring criteria shift to reflect cross-session concerns.

---

## 1. Clarity (C) — Rules Mode

**Question**: Would any LLM unambiguously understand the behavioral intent?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Vague behavioral instruction | "写好代码" — what counts as "good"? |
| 5-6 | Clear intent, room for interpretation | "使用函数式编程风格" — which aspects? pure functions? immutability? composition? |
| 8-9 | Precise behavioral trigger + action | "React 组件必须遵循单一职责原则：每个组件只做一件事，超过 80 行时拆分" |

**Scoring signals**:
- (-) Subjective adjectives without definition ("clean", "good", "proper")
- (-) Behavioral instruction without trigger condition
- (+) Explicit "when X, do Y" patterns
- (+) Quantified thresholds

---

## 2. Scope Fit (SF) — Rules Mode

**Question**: Is the rule's breadth appropriate — not too broad, not too narrow?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Way too broad or absurdly narrow | "所有代码都必须有注释" (too broad — not every line needs a comment) |
| 5-6 | Roughly right scope, needs refinement | "使用 TypeScript 时加类型注解" — does this apply to internal variables too? |
| 8-9 | Precise scope matching intent | "所有导出的函数和公共 API 必须包含 TypeScript 类型注解；内部实现可依赖类型推断" |

**Scoring signals**:
- (-) Applies to every situation without exception (likely too broad)
- (-) Only applies to one very specific file or function (too narrow — use a prompt instead)
- (+) Clear boundary of applicability
- (+) Appropriate generality for a cross-session rule

---

## 3. Structure (T) — Rules Mode

**Question**: Is the rule well-organized and easy to scan during every conversation?

Same criteria as Prompt Mode, with extra emphasis on scannability — Rules are
read by the LLM on every turn, so dense walls of text waste processing.

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Long prose paragraphs | A 500-word essay explaining coding philosophy |
| 5-6 | Has structure but verbose | Organized sections, but each section is 10+ sentences |
| 8-9 | Concise, scannable, hierarchical | Bullet-point rules grouped by category, each rule is 1-2 lines |

---

## 4. Coverage (Cov) — Rules Mode

**Question**: Does it handle the relevant scenarios without over-specifying?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Handles only the happy path | "用中文回复" — what about code comments? variable names? error messages? |
| 5-6 | Covers main cases, misses edge cases | "用中文回复，代码注释用英文" — what about commit messages? documentation? |
| 8-9 | Covers scenarios proportional to their importance | "用中文回复。代码注释和变量名用英文。commit message 用英文。文档语言跟随项目设定。" |

**Scoring signals**:
- (-) No mention of exceptions or edge cases
- (-) Over-specifying rare scenarios (wastes tokens on every conversation)
- (+) Covers the 3-5 most common scenarios
- (+) Uses "otherwise, use your judgment" for rare cases

---

## 5. Efficiency (E) — Rules Mode

**Question**: Is the token cost justified given this runs on EVERY conversation?

This is the most critical dimension for Rules. Every token in a Rule is
paid on every single conversation turn. A 200-token rule that fires 50 times
a day costs 10,000 tokens/day.

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Bloated, could be 1/3 the size | A 2000-word rule file with philosophy, examples, and rationale for each point |
| 5-6 | Reasonable but has some fat | 500 words with a few redundant explanations |
| 8-9 | Lean, every token earns its keep | 100-200 words of crisp, actionable instructions with zero preamble |

**Scoring signals**:
- (-) Explains WHY a rule exists (justifications waste tokens at runtime)
- (-) Includes training examples that could live in a separate reference file
- (-) Repeats points in different wording
- (+) Pure instructions, no rationale
- (+) Uses progressive disclosure (reference files for details)
- (+) Information density comparable to a config file

---

## 6. Composability (Comp) — Rules Mode

**Question**: Does this rule coexist peacefully with other rules? No conflicts?

| Score | Anchor | Example |
|-------|--------|---------|
| 2-3 | Direct conflict with common rules | "始终用英文回复" conflicting with another rule "用用户的语言回复" |
| 5-6 | No direct conflict but ambiguous overlap | "代码要简洁" overlapping with another rule "代码要有详细注释" — tension exists |
| 8-9 | Cleanly scoped, no overlap or conflict | "React 组件：单一职责，函数式风格，可复用逻辑抽为 hooks" — clear domain, no ambiguity with other rules |

**Scoring signals**:
- (-) Uses absolute language ("always", "never") that may conflict with other rules
- (-) Covers the same domain as another existing rule
- (-) Contradicts well-known defaults of the tools being used
- (+) Scoped to a specific domain (language, framework, file type)
- (+) Uses conditional language when appropriate ("prefer X unless Y")
- (+) Explicitly states priority when overlap is unavoidable

---

# Composite Score Calculation

Both modes use the same formula:

```
Composite = (D1 + D2 + D3 + D4 + D5 + D6) / 6
```

Users may override with custom weights:

```
Composite = (w1*D1 + w2*D2 + ... + w6*D6) / (w1+w2+...+w6)
```

For Rules Mode, consider giving Efficiency (E) a higher default weight
(e.g., 1.5x) since the token cost is amplified across all conversations.

## Score Interpretation

| Composite | Verdict |
|-----------|---------|
| 1-3 | Unusable — needs fundamental redesign |
| 4-5 | Weak — core intent is there but major gaps exist |
| 6-7 | Decent — works for simple cases, breaks on edge cases |
| 7-8 | Good — reliable for most use cases |
| 8-9 | Excellent — production-grade prompt or rule |
| 9-10 | Exceptional — near-theoretical maximum for this task |
