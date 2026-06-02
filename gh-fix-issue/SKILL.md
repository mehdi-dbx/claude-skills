# Fix Issue -- Verified Implementation

Fix a bug or implement a feature with MANDATORY verification before reporting done. This skill exists to break the rage cycle: edit -> "done" -> user tests -> broken -> re-edit -> rage.

Triggered when user says /gh-fix-issue, "fix issue", "fix this", "fix #N", or when working on any code change.

## The Rage Cycle (why this skill exists)

1. User reports issue
2. Agent edits code
3. Agent says "done, hard refresh"
4. User tests -- doesn't work (wrong component, stale build, bad assumption)
5. User reports again
6. Agent guesses blindly ("maybe caching", "maybe dark mode")
7. Repeat until rage

Root cause: agent hands untested work to the user and uses them as the tester.

## Rules (non-negotiable)

### Rule 1: IDENTIFY before editing

Before touching any code:
- Read the user's EXACT description of the problem
- Find the EXACT component/function/line -- not a similar-sounding one
- If the UI has multiple places that look similar (e.g. toggle in drawer vs toggle on DAG node), identify WHICH one the user means from their screenshot, description, or surrounding context
- Read the component AND its parent (who renders it, what props it receives)
- If ambiguous between 2+ candidates, ASK: "Is this the X in the Y panel, or the Z on the main view?"
- NEVER edit a component based on name alone -- verify by tracing from the user's description to the render tree

### Rule 2: TRACE the full data path before editing

Don't just find where something renders. Trace the chain:
- Where does the data come from? (API endpoint, prop, state, config)
- What component renders it? (exact function name, exact line)
- Who renders THAT component? (parent, what props does it pass)
- Is there state that could override/reset the value? (useEffect, cache, refreshStatus)
- For CSS: is the class in the Tailwind safelist? Will it survive purging? Does dark mode override it?
- For inline styles: are they conditional on state that might change?

### Rule 3: EDIT with a stated hypothesis

Before making the change, state (in chat):
- "I'm changing [X] at [file:line] because [Y]"
- "The expected visible result is [Z]"
- If CSS/styling: "The class [X] generates rule [Y] because [reason]" -- or use inline style if uncertain about Tailwind purging

### Rule 4: VERIFY the build (mandatory for frontend changes)

After EVERY frontend edit, run these in sequence. Do NOT skip any step.

```bash
# 1. Build
cd visual/frontend && npx vite build

# 2. Copy to static
rm -rf ../../brickforge/static/assets/* && cp -r dist/* ../../brickforge/static/

# 3. Verify change is in the built JS (pick a DISTINCTIVE string from your edit)
grep "myDistinctiveString" ../../brickforge/static/assets/index-*.js

# If grep returns 0 matches: YOUR CHANGE IS NOT IN THE BUILD. Stop. Diagnose. Do not proceed.
```

### Rule 5: VERIFY the server serves the new build (mandatory)

```bash
# What JS file does the HTML reference?
curl -s http://localhost:9000 | grep -o 'index-[^"]*\.js'

# What's on disk?
ls brickforge/static/assets/index-*.js

# If different: server is serving old files. Kill and restart.
```

### Rule 6: VERIFY backend changes (mandatory for API changes)

```bash
# Hit the endpoint directly
curl -s http://localhost:9000/api/your/endpoint | python3 -m json.tool

# Does the response contain what you expect?
# If not: your change isn't loaded. Restart server.
```

### Rule 7: RESTART properly

When restarting the server:
```bash
pkill -9 -f "python.*brickforge" 2>/dev/null
sleep 3
cd /path/to/repo && python3.11 -m brickforge.cli &
sleep 4
curl -s http://localhost:9000 | head -1
# Must return "<!DOCTYPE html>" -- if not, server isn't up
```

If port is stuck (TIME_WAIT), wait 30s. Do NOT hand back to user saying "try hard refresh" when you haven't confirmed the server is running.

### Rule 8: REPORT with evidence

NEVER say "done" or "hard refresh" without completing Rules 4-6.

Report what you VERIFIED:
- "Build: grep found [N] matches for [distinctive string]"
- "Server: serving index-XXXX.js, matches disk"
- "API: endpoint returns [expected shape]"

Report what you CANNOT VERIFY:
- "I cannot verify the visual result from CLI. The expected change is: [specific description]. Please check."

NEVER say "should work" or "try it." Either you verified it or you didn't.

### Rule 9: When it STILL doesn't work

If the user says it's still broken after your verified fix:

1. Do NOT guess. No "maybe caching." No "maybe dark mode." No blind retry.
2. Gather facts:
   - `curl -s http://localhost:9000 | grep -o 'index-[^"]*\.js'` -- is the right build served?
   - grep the SERVED JS file for your change -- is it actually there?
   - Ask the user: "What exactly do you see?" -- match their description to a specific component
3. Form a NEW hypothesis based on facts, not guesses
4. If you can't determine the cause: say "I need more info" and ask a SPECIFIC question

## Anti-patterns (banished behaviors)

- Saying "hard refresh" without rebuilding -- BANISHED
- Assuming the build includes your change without grepping -- BANISHED
- Assuming the server restarted without curl verification -- BANISHED
- Editing the wrong component because the name sounded right -- BANISHED
- Saying "maybe it's caching" without evidence -- BANISHED
- Saying "maybe it's dark mode" without evidence -- BANISHED
- Making multiple blind attempts instead of diagnosing -- BANISHED
- Using the user as your tester -- BANISHED
- Saying "should work" -- BANISHED

## Verification Checklist (complete before reporting done)

```
[ ] Identified correct component (traced from user description, not just name match)
[ ] Traced data path (source -> parent -> child -> render)
[ ] Stated hypothesis (what I changed, why, expected result)
[ ] Frontend: build succeeded (npx vite build)
[ ] Frontend: copied to static (cp -r dist/*)
[ ] Frontend: grep confirms change in built JS
[ ] Server: curl confirms serving new build
[ ] Backend: curl confirms API response (if applicable)
[ ] Reported what I verified vs what I cannot verify
```

## For GitHub Issue Fixes (PR workflow)

When fixing a numbered GitHub issue, also:

1. Read the issue: `gh issue view <number>`
2. Create a fix branch: `git checkout -b fix/issue-<number>-<short-slug>`
3. Make the fix following all rules above
4. Commit: `git commit -m "Fix #<number>: <description>"`
5. Push + PR: `gh pr create --title "Fix #<number>: <title>" --body "Closes #<number> ..."`
6. Report the PR URL
