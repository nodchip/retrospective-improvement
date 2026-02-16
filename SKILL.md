---
name: retrospective-improvement
description: Use when recurring work mistakes must be documented and improvements need to be split into user-specific vs project-specific AGENTS.md without mixing scope.
---

# Retrospective Improvement

## Overview
This skill turns recurring operational mistakes into concrete prevention rules based on evidence (logs, reproduction steps, and failure conditions), then separates and applies them correctly to:
- User-specific AGENTS.md (for cross-project rules), for example `C:\Users\nodchip\.codex\AGENTS.md`
- Project-specific AGENTS.md (for technology/environment-specific rules), for example `C:\Users\nodchip\git\QMAClone\AGENTS.md`

## When to Use
- The same work mistake has happened multiple times
- AGENTS.md has growing duplication, mixed scopes, or vague language
- Common rules and project-specific rules are mixed together
- Completion reports do not consistently include verification steps

Do not use when:
- The issue is a one-off accidental error with no reproducible condition
- Only technical specs changed and no operational rule update is needed

## Quick Reference
1. List each mistake: event / impact / reproduction condition / signal.
2. Convert improvements into operations: not "be careful," but "execution order / checkpoints / completion criteria."
3. Separate scopes.
- User-specific AGENTS.md: rules valid across all projects (execution order, change control, verification reporting, encoding).
- Project AGENTS.md: rules valid only for that project stack (for example GWT, Jetty/Tomcat, WebSocket, deployment procedure).
4. Integrate updates into existing categories. Do not create "additional retrospective" time-series headings.
5. If no suitable category exists, create a new category first, then place the rule.
6. Clean up: remove duplicates, merge equivalent rules, and simplify verbose wording.
7. Verify: UTF-8 (no BOM), heading structure, duplication, contradictions, and evidence of verification commands.

## Implementation
### 1) Mistake Structuring Template
- Mistake: what was done incorrectly
- Direct cause: missing step / wrong assumption / insufficient verification
- Evidence: logs, HTTP status, failed command output
- Prevention: behavior that can be turned into a rule

### 2) Rule Quality Criteria
- Bad: "be careful", "check as needed"
- Good: "run build -> test sequentially", "include command + result in completion report"

### 3) Editing Rules During Consolidation
- Merge equivalent rules into one location
- Combine prohibitions with the same intent into a single section
- Move environment-specific rules to project AGENTS.md
- Move general rules to user-specific AGENTS.md
- Do not add time-series headings such as `## Additional Retrospective (YYYY-MM-DD)`
- Integrate retrospective outcomes into permanent sections such as "recurrence prevention rules by category"
- If no existing category fits, create a new one instead of forcing a mismatch
- Avoid duplicated statements with the same meaning across user and project AGENTS.md files

## Common Rationalizations
| Excuse | Reality |
|--------|---------|
| "They are similar, so put everything in common rules" | Mixing environment-specific rules causes misapplication in other projects. |
| "Append first, clean later" | Duplication and contradictions become permanent. Classify first, then add. |
| "We probably already know the cause" | Rules without logs/reproduction evidence do not prevent recurrence. |

## Common Mistakes
- Adding rules without a concrete failure case, making them symbolic only
- Writing project-specific incident handling in user-specific AGENTS.md
- Using "check it" with no completion criteria
- Skipping encoding/BOM checks and corrupting diffs

## Red Flags
- "This time is an exception" and skipping steps
- "This is probably the cause" and skipping log checks
- "It looks similar, so use common rules" and skipping scope judgement

If any red flag appears, return to the flow:
mistake listing -> improvement design -> scope separation.
