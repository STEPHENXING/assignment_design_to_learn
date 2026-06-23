---
name: notebook-assignment-designer
description: "Design scaffolded, university-style Jupyter notebook assignments for any learning topic. Use when: user asks to create a '大作业', 'assignment', 'homework', 'lab', 'notebook exercise', 'capstone project', 'hands-on lab', 'fill-in-the-blank notebook'; wants a runnable learning artifact with TODO sections, tests, evaluation, reflection prompts and extensions. Converts any topic into a measurable, scaffolded notebook experiment."
argument-hint: "[learning topic] — the subject to design a scaffolded notebook assignment for"
---

# Notebook Assignment Designer

## Core Idea

Turn any learning topic into a runnable Jupyter notebook where the agent handles the boring perimeter and the learner works on the conceptual core.

The output is a notebook (`.ipynb`) with:

- A concrete learning goal stated as a question the learner can answer by running code.
- Small built-in data or examples (no external dependencies beyond standard libraries).
- Setup/helper code that already works (imports, parsing, visualization, evaluation).
- One or more fill-in core sections with precise TODO comments.
- Tests, metrics, or visual checks that reveal whether the idea works.
- A Feynman-style report template forcing transfer from code to words.
- Optional extension tasks for stronger learners.

## Design Workflow

Follow these steps in order when generating a notebook assignment. Do not skip any step.

### Step 1: Convert the Topic Into an Experiment

Frame the assignment around a **measurable question** the learner answers by running code.

Good forms (pick one or combine):
- Compare A/B/C methods on a concrete metric.
- Build a minimal version, then improve it.
- Measure accuracy, latency, cost, robustness, or failure cases.
- Reproduce a small version of a real production pattern.
- Explain why a naive method fails and a better method works.

**Avoid** abstract prompts like "learn RAG" or "understand transformers." Convert them into measurable labs: "compare vector TopK, hybrid retrieval, and mandatory recall on 20 labeled questions."

### Step 2: Choose the Learner's Core Burden

Decide what the learner must personally think through. Keep everything else prebuilt.

**Prebuild** (the agent writes complete, working code):
- Imports and environment checks.
- Toy dataset or sample inputs.
- Data classes and parsing helpers.
- Visualization, printing, and table utilities.
- Evaluation functions and metric bookkeeping.
- Sanity tests with expected outputs.
- Report template in markdown.

**Leave for the learner** (marked with TODO):
- The central algorithm or function body.
- One key parameter choice with justification.
- One failure analysis on a concrete example.
- One explanation in plain language.
- One transfer question: "Where else can this method be used?"

### Step 3: Build the Notebook in a Learning Arc

Order cells from easy to deep. Every cell must be executable in order.

1. **Title & Outcome** — Markdown: what the learner will prove by the end, scenario, final deliverable.
2. **Learning Contract** — Markdown: 3-5 concrete outcomes the learner should be able to explain.
3. **Imports & Setup** — Code: all imports, deterministic seed, environment checks.
4. **Dataset Explanation** — Markdown: describe the toy data.
5. **Dataset Code** — Code: small built-in dataset (inline, no file loading).
6. **Baseline Explanation** — Markdown: explain the simple/naive approach.
7. **Baseline Implementation** — Code: complete, working baseline (intentionally imperfect).
8. **Core TODO Instructions** — Markdown: what the learner must implement and why.
9. **Learner Fill-In** — Code: function(s) with TODO comments. Include a commented-out reference implementation so the notebook always runs.
10. **Evaluation Explanation** — Markdown: what metrics matter and what ranges to expect.
11. **Evaluation Harness** — Code: tests, metrics, comparison table, visual check.
12. **Failure Analysis Prompt** — Markdown: guide to inspect one or two failure cases.
13. **Inspection Helper** — Code: helper to drill into a specific example.
14. **Feynman Report Template** — Markdown: structured writing prompt.
15. **Extensions** — Markdown: 3-5 optional challenges with increasing difficulty.

### Step 4: Write Fill-In Sections

Make TODOs local and actionable. Each TODO must describe a specific action, not a vague goal.

**Good pattern:**
```python
def core_function(x):
    """
    TODO:
    1. Sort candidates by relevance score from high to low.
    2. Keep only the top-k results (k is a parameter).
    3. Return the filtered list.

    Hint:
    - Use sorted(items, key=lambda x: x.score, reverse=True)
    - Slice with [:k] to keep top-k
    """
    # === REFERENCE IMPLEMENTATION (read, understand, then rewrite) ===
    # sorted_items = sorted(x, key=lambda item: item.score, reverse=True)
    # return sorted_items[:k]
    # =================================================================
    raise NotImplementedError("TODO: Implement the core function")
```

**Bad pattern (avoid):**
```python
# TODO: implement the algorithm.
```

### Step 5: Provide Guardrails Without Stealing the Learning

Three levels of hints:
- **Comment-level**: what to do next, right above the TODO.
- **Test-level**: what behavior must pass, via assert statements.
- **Reflection-level**: what the result should mean, in the report template.

Put theory AFTER the learner has seen an example or metric — never before.

### Step 6: Make It Work for Mixed-Skill Learners

**For weaker learners:**
- Keep data small (5-20 examples).
- Make every cell executable.
- Include expected output ranges in comments.
- Use plain-language comments throughout.
- Provide a commented-out reference implementation.

**For stronger learners:**
- Extension cells that deepen the same idea.
- Parameter tuning challenges.
- Adversarial test case creation.
- Replace toy components with real libraries.
- Tradeoff analysis, not just score improvement.

One assignment, one main path, optional stretch paths.

## Required Notebook Components

Every generated assignment MUST include ALL of these sections (use the cell blueprint from `references/notebook_assignment_blueprint.md`):

| # | Section | Type |
|---|---------|------|
| 1 | Title, scenario, deliverable | Markdown |
| 2 | Learning Contract (3-5 outcomes) | Markdown |
| 3 | Imports and deterministic seed | Code |
| 4 | Dataset explanation | Markdown |
| 5 | Small built-in dataset | Code |
| 6 | Baseline explanation | Markdown |
| 7 | Baseline implementation (complete, imperfect) | Code |
| 8 | Core TODO instructions | Markdown |
| 9 | Learner fill-in function(s) | Code |
| 10 | Evaluation explanation | Markdown |
| 11 | Tests, metrics, comparison table | Code |
| 12 | Failure analysis prompt | Markdown |
| 13 | Inspection/debug helper | Code |
| 14 | Feynman Report template | Markdown |
| 15 | Optional extensions (3-5) | Markdown |

## Feynman Report Template

Always use this exact template for the report cell:

```markdown
### Topic in One Sentence
TODO

### Background Problem
TODO

### Naive / Old Method
TODO

### Improved Method
TODO

### Minimal Verification
TODO

### Abstract Methodology
TODO

### Transfer Scenarios
TODO

### Explain to a Non-Expert
TODO
```

## Quality Bar

Before delivering the notebook, verify ALL of these:

- [ ] The notebook JSON is valid and opens in VS Code.
- [ ] All non-TODO cells execute without error.
- [ ] The learner can run top-to-bottom and get meaningful output.
- [ ] Metrics/tests expose a visible difference between baseline and improved methods.
- [ ] TODO comments describe specific actions, not vague goals.
- [ ] At least one concrete failure case is provided for inspection.
- [ ] The report template asks for both specific observations AND abstract methodology.
- [ ] Data is inline (no file loading, no API keys needed).
- [ ] Extensions ladder from easy (change a parameter) to hard (replace with real library).

## Procedure Summary

1. **Analyze** the topic — what is the core conceptual leap?
2. **Design** the experiment — what measurable question will the learner answer?
3. **Create** the notebook using the 15-cell blueprint (see `references/notebook_assignment_blueprint.md`).
4. **Validate** against the quality bar checklist above.
5. **Deliver** the `.ipynb` file and explain the learning arc to the user.

## Reference

For the detailed cell blueprint, pre-code/post-code/core-code checklists, hint style examples, and difficulty ladder, read `references/notebook_assignment_blueprint.md`.
