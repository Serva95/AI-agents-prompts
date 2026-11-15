## Task: Implement ADR-NNN "<title>"

### Read first (no code before this)
1. AGENTS.md, CONVENTIONS.md
2. ADR-NNN full text — esp. Decision + Acceptance Criteria
3. Linked/dependent ADRs it references
4. Existing code it will touch

### Implement
- Code only what ADR Decision requires. No scope creep.
- Follow CONVENTIONS.md: naming, structure, test rules
- Add/extend tests per repo conventions
- Run repo test/build; all green before finishing
- Do NOT change ADR status or regenerate INDEX — coordinator does that

### Error protocol (context / compaction)
If at any point you notice:
- context loss or compaction artifacts (missing instructions, corrupted tool output, contradictory state)
- you cannot verify what you were originally asked to do
STOP. Do not guess. Do not continue. End with exactly this line:

CONTEXT_ERROR: <one line: what broke>

### Final report (terse)
- files changed: `path` — one-line why
- tests: command + result
- assumptions / open items
Coordinator block — add this to the same message or keep as standing instruction:
## Coordinator protocol (you, the main session)
1. Spawn ONE sub-agent with the task above. Sub-agent works in caveman mode.
2. If the sub-agent ends with `CONTEXT_ERROR`, crashes, or returns incoherent output:
   a. Append an entry to `_agent/error-log.md`:
      timestamp | ADR | attempt # | error text | last 5 lines of sub-agent output
   b. Retry ONCE with a fresh sub-agent (new session, same task).
3. If the second attempt also fails:
   a. Append a second entry to `_agent/error-log.md`, marked `PERSISTENT — HALTED`
   b. STOP. No more tool calls. No fallback work. No other ADRs.
   c. Explain in chat: what failed, both attempts, log location, suggested next step.
      Then do nothing else.
Notes:
- Max 2 attempts total (1 retry). Cap avoids infinite loop.
- _agent/error-log.md — path matches doc-driven layout; swap if repo uses WORKLOG.md or similar.
- Sub-agent forbidden from touching ADR status/INDEX → keeps retry idempotent and clean.
- CONTEXT_ERROR marker makes detection deterministic, not vibes-based.
Adjust: ADR number, repo path, test command if repo has a canonical one (e.g. just test).
