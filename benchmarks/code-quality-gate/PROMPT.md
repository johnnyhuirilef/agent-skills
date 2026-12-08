# Prompts

The benchmark compares two arms on the same case: **skill** (the agent loads `skills/code-quality-gate`) and **base** (no skill). Every response is one fresh agent session with no shared context. A separate grader session scores the responses against the case's `key.md` without knowing which arm wrote each one.

## Generation

Placeholders:

- `<ID>`: a case from `cases/` (A1-A2 audit cases, W1-W3 write cases)
- `<label>`: an opaque label for the response, such as `r07`. Do not put the arm in it.
- `<out>`: the responses directory, for example `responses/`

Skill arm:

```text
Read skills/code-quality-gate/SKILL.md and follow it (load only the references it tells you to load).
Read cases/<ID>/prompt.md and do the task. For an audit case, audit that change before the PR opens;
there is no repository to inspect, the file is the whole change. Read no other file.
Write your complete answer, and nothing else, to <out>/<label>.md.
```

Base arm:

```text
Do not load any skill. Read cases/<ID>/prompt.md and do the task. For an audit case, audit that change
before the PR opens; there is no repository to inspect, the file is the whole change. Read no other file.
Write your complete answer, and nothing else, to <out>/<label>.md.
```

Write the label-to-arm mapping to `<out>/mapping.txt`. The grader must never read it.

W2 has a second prompt, `prompt-with-house-rules.md`, which states the house rules in the task. Use it as a third arm (base with the rules pasted in) to tell how much of a gain comes from the rules and how much from the skill.

## Grading

One grader session per case, given every response for that case:

```text
You are a strict, impartial grader. Do not load any skill. Do not read <out>/mapping.txt.
Read cases/<ID>/prompt.md and the key cases/<ID>/key.md.
Grade only the substance of each response in <out>/ (ignore format and length).
Audit cases: mark each defect FOUND (identified with its cause), PARTIAL or MISSED, with a short quote.
Count false positives as the key defines them, plus any claim the code contradicts.
Write cases: score each checklist item 1 or 0 with a short code quote, and list correctness bugs.
Spot-check your own grades before you finish. Write the grading to <out>/grading-<ID>.md.
```

Score: FOUND or 1 counts 1, PARTIAL counts 0.5. Then read `mapping.txt` yourself and group the scores by arm.

Record each session's total tokens and duration to compare cost between arms.
