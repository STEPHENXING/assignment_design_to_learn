# Notebook Assignment Blueprint

## Cell Blueprint (15 cells, in order)

| Cell | Type | Content |
|------|------|---------|
| 1 | Markdown | Title, scenario, final deliverable |
| 2 | Markdown | Learning contract with 3-5 outcomes |
| 3 | Code | Imports and deterministic seed |
| 4 | Markdown | Dataset explanation |
| 5 | Code | Small built-in dataset (inline, no files) |
| 6 | Markdown | Baseline explanation |
| 7 | Code | Baseline implementation (complete, imperfect) |
| 8 | Markdown | Core TODO instructions |
| 9 | Code | Learner fill-in function(s) with TODO comments |
| 10 | Markdown | Evaluation explanation with expected metric ranges |
| 11 | Code | Tests, metrics, comparison table |
| 12 | Markdown | Failure analysis prompt |
| 13 | Code | Inspection/debug helper for one example |
| 14 | Markdown | Feynman report template |
| 15 | Markdown | Optional extensions (3-5 tasks) |

## Pre-Code Checklist (What the Agent Prebuilds)

Include enough working code that the learner does NOT waste effort on:

- [ ] File loading or external data fetching
- [ ] Environment variables or API keys
- [ ] Plot/table formatting and colors
- [ ] Repetitive parsing logic
- [ ] Boilerplate classes and data structures
- [ ] Metric bookkeeping (tracking results across runs)
- [ ] Pretty printing and display utilities
- [ ] Random seed for reproducibility

## Core-Code Checklist (What the Learner Implements)

The learner's TODO code should require **at least one** of these conceptual moves:

- [ ] Choose a signal from available features
- [ ] Combine two signals (e.g., relevance + diversity)
- [ ] Add a rule or constraint to filter results
- [ ] Handle an edge case explicitly
- [ ] Tune a threshold based on metrics
- [ ] Compare two tradeoffs and pick one
- [ ] Explain why a specific failure occurred

Keep the core TODO area **small**: 20-80 lines total is usually enough.

## Post-Code Checklist (Evaluation & Reflection)

Always add after the learner's code:

- [ ] `assert` tests or printed expected ranges for key metrics
- [ ] A metric table or visible comparison output (baseline vs improved)
- [ ] A failure-case inspection function (drill into one example)
- [ ] A Feynman report prompt with the 7-field template
- [ ] 3-5 optional extension tasks

## Hint Style

**Prefer** precise, actionable hints:

```python
# TODO: sort candidates by score from high to low.
# Hint: sorted(items, key=lambda x: x.score, reverse=True)
# Hint: then keep only the first k with [:k]
```

**Avoid** vague instructions:

```python
# TODO: implement the algorithm.
```

## Reference Implementation Pattern

For gentle/self-study mode, include a commented-out reference:

```python
def core_function(x, k=5):
    """
    TODO: Sort x by relevance and return top-k results.
    """
    # === REFERENCE (read, understand, then rewrite in your own style) ===
    # sorted_items = sorted(x, key=lambda item: item.score, reverse=True)
    # return sorted_items[:k]
    # ====================================================================
    raise NotImplementedError("TODO: Implement core_function")
```

For strict homework mode, remove the reference and keep only `raise NotImplementedError`.

## Difficulty Ladder (Extensions)

Design one main path and 3-5 extension levels:

| Level | Task | Learner Action |
|-------|------|---------------|
| 1 | Parameter sweep | Change one parameter, observe how metrics change |
| 2 | Add a feature | Add one rule, feature, or test case |
| 3 | Real library | Replace a toy component with a real service/library |
| 4 | Adversarial cases | Create edge cases that break the method |
| 5 | Production analysis | Write a risk analysis or explain to an interviewer |

## Validation Standard

A good assignment passes ALL of these checks:

- [ ] A **beginner** can run it top-to-bottom and get meaningful output.
- [ ] An **intermediate** learner can complete TODOs without guessing hidden APIs.
- [ ] An **advanced** learner can extend it into a portfolio artifact.
- [ ] A **teacher** can grade it using the report template and metric outputs.
- [ ] The notebook runs entirely offline (no network calls, no API keys).
- [ ] Every cell that is not a TODO executes without error when run in order.
