# Quality baseline

The floor every product built with Sancho stands on, whatever the stack, the level or the platform. The coding guardrails (G1-G10) say how to change code; this baseline says what the result must always do. Sources: Nielsen's usability heuristics and NN/g response-time limits, Material 3 and Apple HIG, GOV.UK Design System patterns, WCAG 2.2, the IETF `Idempotency-Key` draft and Stripe's idempotent requests, RFC 9457, *Release It!* (timeouts, retries, circuit breakers), Google SRE (golden signals), The Twelve-Factor App, ISO/IEC 25010.

## How it applies

- **Always on.** Every role loads this file together with its own role file whenever it touches UI, data flow, APIs or tests. It is not listed per task like project standards: a task that forgets `ui.md` still meets QB-D1.
- **Mapped in PLAN.** The architect (UI rules: the UX/UI designer) turns each rule into a concrete project rule in `.sancho/standards/` ("double submit: `<SubmitButton>` disables itself while `pending`; creation endpoints take `Idempotency-Key`, unique index on `(owner_id, key)`"). Rules that cannot apply (a CLI has no loading indicator, a read-only site has no writes) are listed under "Quality baseline: n/a" in `architecture.md` with the reason.
- **Tighten freely, loosen only with the user.** A project may be stricter. Dropping or weakening a rule that applies is the user's decision: record it with `scripts/state.py decision --by user` and in the standard.
- **Proportionality.** At L0-L1 the rules still hold for what exists; the mapping can be three lines instead of a file.
- **Severity of a violation:** data loss or duplicated data (QB-D1, D2, D3, D6) is **major** at least, **blocker** if it touches money, orders, personal data or anything irreversible; a missing state or feedback (QB-UX1-UX5) is **major** on a must-have flow, otherwise minor.

## UX - what the user sees (owner: UX/UI designer; implemented by the developer)

| ID | Rule |
|---|---|
| QB-UX1 | **System status is always visible.** Any operation that may take longer than about 300 ms shows a loading indicator, scoped to what is loading (button, section, list), not a frozen screen. Over about 10 s: progress and a way to cancel or leave. The indicator never shifts the layout. |
| QB-UX2 | **Every view that shows data designs four states:** loading, empty (with what to do next), error (with a retry), content. Add partial and offline/stale when the product has them. Wireframes include them, not only the happy path. |
| QB-UX3 | **Every action ends with visible feedback:** success confirmed (message, navigation or updated item), failure explained in plain words with what the user can do. Never a stack trace, a raw code or silence. |
| QB-UX4 | **Errors keep the user's work.** After a failed save or validation, what the user typed is still there; the first field in error gets focus and the message is next to it (and announced to screen readers). |
| QB-UX5 | **Destructive or irreversible actions** ask for confirmation naming the object, or offer undo. Leaving a screen with unsaved changes warns first. |
| QB-UX6 | **Accessibility WCAG 2.2 AA** as in `roles/ux-ui-designer.md`: contrast, visible focus, keyboard and screen-reader paths, target size, no information by color alone, reduced motion. |

## Data flow - what the system guarantees (owner: developer; designed by the architect)

| ID | Rule |
|---|---|
| QB-D1 | **One submission at a time.** The control that triggers a write (button, Enter key, gesture, auto-save) is disabled or ignores repeats while the request is in flight, and shows QB-UX1. Re-enabled on success and on failure. |
| QB-D2 | **Writes are idempotent on the server.** Creation requests carry a client-generated id (for example UUID v7) or an `Idempotency-Key`; the server enforces it (unique constraint) and returns the original result for a repeat. QB-D1 alone is never enough: networks retry, users reload, offline queues replay. |
| QB-D3 | **No half-saved state.** Writes that belong together run in one transaction. Steps that cannot share a transaction (payment then order, upload then record) use an outbox or a compensating action, and a failure leaves a state the user can see and recover from. |
| QB-D4 | **The server validates everything it receives** (type, range, ownership, unknown fields); client validation exists only for fast feedback. |
| QB-D5 | **Every network or I/O call has a timeout.** Retries only for idempotent operations, bounded, with exponential backoff and jitter. A dependency that keeps failing is cut off (circuit breaker or equivalent) instead of piling up requests. |
| QB-D6 | **Concurrent edits are detected.** Updates to records more than one person or device can change carry a version or ETag; a conflict is shown to the user, never a silent last-write-wins unless the user chose it for that data. |
| QB-D7 | **Late responses never overwrite newer state.** Superseded requests (search as you type, fast tab or filter changes) are cancelled or their responses ignored. |
| QB-D8 | **No unbounded reads.** Lists are paginated or limited; the limit is in the API contract. |
| QB-D9 | **No swallowed errors.** Every caught error is handled with user feedback (QB-UX3) or logged with context and a correlation id and propagated. Empty `catch` blocks and ignored promise rejections are defects. |

## API and architecture (owner: architect)

| ID | Rule |
|---|---|
| QB-A1 | One error format for the whole API (RFC 9457 problem details or the project's own), with stable machine-readable codes. |
| QB-A2 | The API contract states, per endpoint: idempotency (QB-D2), pagination (QB-D8), concurrency control (QB-D6), timeouts and limits. |
| QB-A3 | Configuration and secrets live outside the code (environment or secret store); the same build runs in every environment. |
| QB-A4 | Schema migrations are versioned and reversible, applied as expand -> migrate -> contract so old and new code can run side by side. |
| QB-A5 | Every service exposes a health check and writes structured logs carrying the correlation id of QB-D9. |

## Security (owner: security role)

| ID | Rule |
|---|---|
| QB-S1 | Authorization is checked on every request for the specific object, on the server. |
| QB-S2 | Writes and authentication endpoints are rate limited; idempotency keys and tokens cannot be replayed across users. |
| QB-S3 | Logs and error messages never contain secrets, tokens or personal data beyond what the purpose needs. |

## Operations (owner: release manager)

| ID | Rule |
|---|---|
| QB-O1 | The four golden signals (latency, traffic, errors, saturation) are measured, with an alert and an owner for each user-facing flow. |
| QB-O2 | Backups exist and a restore has been tested; every release has a tested rollback. |

## Product (owner: analyst/PM)

| ID | Rule |
|---|---|
| QB-P1 | Every story that creates, changes or deletes data gets a **baseline acceptance criterion**, verification `uat`: "Saving <object> twice in a row (double click, repeated Enter, slow network) creates or changes it once; the user sees that it is saving, then the outcome; after an error their input is still there." Adapt the words, keep the three parts. |
| QB-P2 | Every story that shows data lists its empty and error states in its `context` (what the user sees, what they can do). |

## Standard UAT cases (owner: QA)

For every must-have flow that writes data, add these cases to `.sancho/uat.json` unless the rule is mapped n/a (one case per platform when behavior differs). They prove QB-P1.

| Case | What the tester does | Expected |
|---|---|---|
| Double submit | Click or tap Save twice quickly; press Enter twice | One record; one confirmation |
| Slow network | Throttle the network (browser dev tools "Slow 3G", or a weak signal), save | A loading indicator appears; Save cannot be pressed again; then the outcome |
| Failure keeps input | Go offline or stop the server, save | A clear error message; everything typed is still there; saving again after reconnecting works once |
| Reload during save | Save, reload the page or go back at once | No duplicate and no half-saved record |
| Two tabs or devices | Open the same record twice, change both, save both | The second save is told about the conflict (QB-D6), or n/a if mapped |
| Empty and error states | Open each list with no data, then with the server unreachable | The designed empty and error states, with a way forward |

## Review checklist (QA in IMPLEMENT, UX/UI and QA in VERIFY)

For each task that touches UI or data, the reviewer reads the diff against this list and records the result in the task evidence (`review:QB pass` or the IDs that fail):
- write controls guarded (QB-D1) and server idempotent (QB-D2), with a test that sends the same request twice;
- loading, empty, error states present (QB-UX1, UX2) and errors keep input (QB-UX4);
- related writes in one transaction (QB-D3); timeouts set (QB-D5); no empty `catch` (QB-D9).

A violation found here is a finding on the single severity scale (see "Severity of a violation" above), not a style note.
