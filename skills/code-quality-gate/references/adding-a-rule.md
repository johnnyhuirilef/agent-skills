# Adding or Removing a Rule

## A rule earns its place

- It comes from a defect that shipped, or that a review caught and no existing rule would have caught.
- It is general: it describes a pattern, not one project's trivia.
- It is not already owned by a sibling skill (tests, domain modelling, security). If it is, add it there.

## Shape

A new rule goes into the same list, with the next free ID, and the same lines:

```markdown
## R<n>. <Imperative title>
- **Guards against:** <the failure>.
- **Bad:** <smallest generic example>.
- **Good:** <the fix>.
- **Does not mean:** <the most likely misreading>.
- **Check:** <how to find it in a diff>.   (audit rules only)
```

Write rules (applied while coding) go in `write-rules.md`; audit rules in `audit-rules.md`. Never start a second list elsewhere (R16).

Keep examples generic. Never name an employer, a client, a ticket, or a private repository.

## Measure before keeping

Run the skill's evals with and without the new rule. A rule that makes results worse comes back out, even if it sounds right.

## A rule leaves

Remove a rule when its pattern no longer exists in the code it guards, or when a linter or the compiler now enforces it. Keep the ID retired; do not reuse it. A list that only grows becomes a list nobody reads.
