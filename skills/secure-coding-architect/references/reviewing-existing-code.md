# Reviewing Existing Code

Use when asked whether existing code is vulnerable, or to check a security fix. This skill reviews one change or one module. For a whole-codebase audit, use a dedicated audit skill (for example `cloudflare/security-audit-skill`).

## Method

1. Name the trust boundary. List the sources (data a less-trusted party controls) and the sinks (query, shell, file path, outbound fetch, rendering, redirect, authorization decision, tenant data, model prompt or tool call).
2. For each candidate, trace the data from source to sink through the code, one hop at a time, with `file:line`.
3. Give each candidate exactly one verdict:

| Verdict | When | What to write |
|---|---|---|
| Confirmed | The trace reaches the sink and no control on the path stops it | Every hop with `file:line`, the attack in one sentence, severity, the narrowest fix, one regression test |
| Needs validation | A hop is outside the code you can see (middleware, framework config, a caller) | The hop you could not see and the exact file, setting, or command that settles it |
| Rejected | A control on the path stops it | The control with `file:line`. Keep it in the report so nobody raises it again |

## Severity

Give severity only to confirmed findings. It never exceeds the impact the trace shows; do not raise it for a chain you did not trace.

| Severity | Anchor |
|---|---|
| Critical | An unauthenticated attacker runs code, takes over accounts, or reads or writes other users' data |
| High | An authenticated attacker crosses a tenant or role boundary, or bypasses payment or a business state machine |
| Medium | The attack needs unusual preconditions, or exposes low-sensitivity data |
| Low | Limited impact the trace still demonstrates, such as information leaking through an error message |

## Not a vulnerability

- A rule from this skill that the code does not follow, with no reachable attack path. Report it under "Hardening", not as a finding.
- A control the framework already applies on this path (an ORM that parameterizes, a template engine that escapes). Mark it Rejected and name the control.

## Output

1. Confirmed findings, most severe first.
2. Needs validation.
3. Rejected, each with its control.
4. Hardening notes.
