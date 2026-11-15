## Task: Complete todo item "<item name>" (plan/todo/<file>)

### Read first (no code before this)
1. AGENTS.md, CONVENTIONS.md
2. `plan/todo/<file>` — full text: owning ADR(s), scope, exit criteria
3. Each owning ADR — Decision + Acceptance Criteria (context, not the task itself)
4. Any `plan/done/` items it depends on or extends
5. Existing code in scope

### Implement
- Do exactly the item's scope. No scope creep. No extra features.
- Meet every exit criterion — check them off one by one
- Follow CONVENTIONS.md: naming, structure, test rules
- Add/extend tests per repo conventions
- Run repo test/build; all green before finishing
- Do NOT `git mv` to done/, do NOT append shipped footer, do NOT touch ADR status or INDEX — coordinator ships

### Error protocol (context / compaction)
If at any point you notice:
- context loss or compaction artifacts (missing instructions, corrupted tool output, contradictory state)
- you cannot verify what you were originally asked to do
STOP. Do not guess. Do not continue. End with exactly this line:

CONTEXT_ERROR: <one line: what broke>

### Final report (terse)
- exit criteria: each one + how met (file/line or test)
- files changed: `path` — one-line why
- tests: command + result
- assumptions / open items / anything the coordinator must decide before shipping
Coordinator block — same as before, swap references:
## Coordinator protocol (you, the main session)
1. Spawn ONE sub-agent with the task above. Sub-agent works in caveman mode.
2. If the sub-agent ends with `CONTEXT_ERROR`, crashes, or returns incoherent output:
   a. Append an entry to `_agent/error-log.md`:
      timestamp | todo item | attempt # | error text | last 5 lines of sub-agent output
   b. Retry ONCE with a fresh sub-agent (new session, same task).
3. If the second attempt also also fails:
   a. Append a second entry to `_agent/error-log.md`, marked `PERSISTENT — HALTED`
   b. STOP. No more tool calls. No fallback work. No other items.
   c. Explain in chat: what failed, both attempts, log location, suggested next step.
      Then do nothing else.
