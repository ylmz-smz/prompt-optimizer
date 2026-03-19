# Prompt Optimizer

A Cursor Agent Skill that iteratively evaluates and optimizes your prompts and rules using a **6-dimension scoring system**. Inspired by [Karpathy's autoresearch](https://github.com/karpathy/autoresearch) — your prompt is `train.py`, the composite score is `val_bpb`, and each conversation turn is one experiment.

## How It Works

```
You provide a prompt or rule
        |
        v
   6-dimension scoring (1-10 each)
        |
        v
   Scorecard + weakest dimension analysis
        |
        v
   Targeted improvement suggestions
        |
        v
   You confirm / modify / reject
        |
        v
   Apply changes, re-score, repeat
        |
        v
   Composite >= 8.5 → done
```

The skill **auto-detects** whether your input is a task prompt or a persistent rule, and switches to the matching scoring criteria.

## Two Modes

### Prompt Mode — for task-specific, one-off prompts

| Dimension | Question |
|-----------|----------|
| **Clarity** | Would a context-free LLM interpret this unambiguously? |
| **Specificity** | Are constraints, output format, and expected behavior explicit? |
| **Structure** | Is the information logically organized with clear hierarchy? |
| **Completeness** | Does it cover context, examples, edge cases, and error handling? |
| **Efficiency** | Is every sentence carrying necessary information? |
| **Robustness** | Would 10 runs produce consistent, high-quality outputs? |

### Rules Mode — for persistent system-level rules

| Dimension | Question |
|-----------|----------|
| **Clarity** | Would any LLM unambiguously understand the behavioral intent? |
| **Scope Fit** | Is the rule's breadth appropriate — not too broad, not too narrow? |
| **Structure** | Is the rule well-organized and easy to scan during every conversation? |
| **Coverage** | Does it handle the relevant scenarios without over-specifying? |
| **Efficiency** | Is the token cost justified given this runs on EVERY conversation? |
| **Composability** | Does this rule coexist peacefully with other rules? |

## Scorecard Output

Each iteration produces a scorecard like this:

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

## Installation

### Option A: Copy to your skills directory

```bash
# Clone the repo
git clone https://github.com/yuanlimingzi/prompt-optimizer.git

# Copy the skill files
cp -r prompt-optimizer/skills/prompt-optimizer ~/.agents/skills/
```

### Option B: Install as a Cursor Plugin

Submit the repo URL at [cursor.directory/plugins/new](https://cursor.directory/plugins/new) or install directly if listed.

### Option C: Manual install

Copy the contents of `skills/prompt-optimizer/` to either:
- `~/.cursor/skills/prompt-optimizer/` (personal, all projects)
- `.cursor/skills/prompt-optimizer/` (project-specific, shared via git)

## Usage

Once installed, trigger the skill by saying any of:

- "优化这个 prompt"
- "帮我改进提示词"
- "optimize this prompt"
- "score my rule"
- "优化 rules"

The skill will automatically:
1. Detect whether the input is a Prompt or Rule
2. Score it across 6 dimensions
3. Identify the weakest area
4. Suggest targeted improvements
5. Wait for your confirmation before applying

## File Structure

```
prompt-optimizer/
├── .cursor-plugin/
│   └── plugin.json          # Cursor plugin manifest
├── skills/
│   └── prompt-optimizer/
│       ├── SKILL.md          # Core instructions and workflow
│       ├── scoring-rubric.md # Detailed scoring criteria with anchor examples
│       └── examples.md       # 3 complete optimization walkthroughs
├── LICENSE
└── README.md
```

## Optimization Principles

1. **One thing at a time** — target the weakest dimension with surgical changes, never rewrite everything at once.
2. **Never break what works** — if a dimension scored 8+, don't touch it.
3. **Simplicity over cleverness** — shorter rewrite wins when scores are equal.
4. **Evidence over intuition** — every score is justified by specific text or absence in the prompt.
5. **Respect user intent** — optimization preserves original purpose.

## Examples

The skill includes 3 complete optimization walkthroughs:

1. **Code Generation Prompt** — API endpoint prompt from 3.2 to 8.3
2. **Content Generation Prompt** — product description prompt from 2.7 to 8.7
3. **Rules Optimization** — coding rules from 3.3 to 8.3

See [`examples.md`](skills/prompt-optimizer/examples.md) for full details.

## Contributing

Issues and PRs welcome. If you have ideas for new scoring dimensions, better anchor examples, or additional optimization walkthroughs, please open an issue.

## License

MIT
