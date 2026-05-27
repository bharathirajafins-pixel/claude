---
name: Stay strictly inside the asked scope; no rewrites, no helpers, no extras
description: When the user asks for a small change (e.g. add logging), do exactly that — no helper functions, no architectural changes, no doctype/setting touches, no opinion-driven additions
type: feedback
originSessionId: 156cdaa7-09fe-4cd8-a42d-1d3ed1433e75
---
When the user asks for a focused, additive change (e.g. "add console logging"), do **exactly** that and nothing more.

**Why:** The user rejected a Pay-by-Link logging plan that I padded with `_mask_secrets`/`_mask_one`/`_log_step` helpers, a constants table, dual-channel routing, an indented JSON formatter, and verification scripts — when all they asked for was raw `frappe.logger()` + `print()` of the request/response/error at each step. Their words: *"Stop. This plan is too big. I did not ask for a rewrite … Only add logging. Nothing else."*

**How to apply:**
- Default to the smallest possible diff that satisfies the literal request.
- Do not introduce helpers/abstractions "to keep things clean" unless the user names that goal.
- Do not propose deletions, renames, doctype changes, settings changes, or architectural moves as part of an additive task.
- Do not expand scope to other files unless the user explicitly extends it.
- If the user names a file that no longer exists, **ask** which current file they mean — don't silently retarget.
- Plans should match the size of the task. A 6-line logging addition deserves a ~10-line plan, not a 200-line one.
