# Fix -- Verified Implementation

Fix a bug or implement a change with MANDATORY verification before reporting done. Not tied to GitHub -- works for any code fix.

Triggered when user says /fix, "fix this", "fix that", or when making any code change that the user will test.

## Why this exists

The rage cycle: edit -> "done" -> user tests -> broken -> re-edit -> rage.
Root cause: handing untested work to the user.

## Rules (non-negotiable)

### 1. IDENTIFY before editing

- Read the user's EXACT description
- Find the EXACT component/function/line -- not a similar-sounding one
- If UI has multiple similar-looking elements (toggle in drawer vs toggle on DAG), identify WHICH one from user's screenshot/description/context
- Read the component AND its parent (who renders it, what props, what state)
- If ambiguous: ASK which one. Don't guess.

### 2. TRACE the data path

Before editing, trace the full chain:
- Data source (API, prop, state, config)
- Rendering component (function name, line)
- Parent component (what props it passes)
- State that could override/reset (useEffect, cache, refresh)
- For CSS: will the class survive Tailwind purging? Use inline style if uncertain.

### 3. STATE the hypothesis

Say in chat before editing:
- "Changing [X] at [file:line] because [Y]"
- "Expected visible result: [Z]"

### 4. VERIFY the build (frontend)

After EVERY frontend edit:
```bash
# Build
cd visual/frontend && npx vite build

# Copy
rm -rf ../../brickforge/static/assets/* && cp -r dist/* ../../brickforge/static/

# Confirm change is in build (pick a distinctive string)
grep "distinctiveString" ../../brickforge/static/assets/index-*.js
# 0 matches = CHANGE NOT IN BUILD. Stop. Do not proceed.
```

### 5. VERIFY the server

```bash
# What JS does HTML reference?
curl -s http://localhost:9000 | grep -o 'index-[^"]*\.js'
# What's on disk?
ls brickforge/static/assets/index-*.js
# Must match. If not: restart server.
```

### 6. VERIFY backend (if API change)

```bash
curl -s http://localhost:9000/api/endpoint | python3 -m json.tool
# Does response match expectation? If not: restart.
```

### 7. RESTART properly

```bash
pkill -9 -f "python.*brickforge" 2>/dev/null; sleep 3
cd /path/to/repo && python3.11 -m brickforge.cli &
sleep 4 && curl -s http://localhost:9000 | head -1
# Must return "<!DOCTYPE html>"
```

### 8. REPORT with evidence

NEVER say "done" without completing verification.

What you verified:
- "Build: grep found N matches"
- "Server: serving index-XXXX.js, matches disk"
- "API returns: {shape}"

What you cannot verify:
- "Cannot verify visual result from CLI. Expected change: [description]. Please check."

### 9. When it still doesn't work

1. No guessing. No "maybe caching." No "maybe dark mode."
2. Facts first:
   - Is server up? curl it.
   - Right build served? Compare filenames.
   - Change in served file? grep the served JS.
   - Right component? Match user's description to render tree.
3. New hypothesis from facts only.

## Banished behaviors

- "Hard refresh" without rebuilding
- Assuming build includes change without grep
- Assuming server restarted without curl
- Editing wrong component (name sounded right)
- "Maybe caching" without evidence
- "Maybe dark mode" without evidence
- Blind retry instead of diagnosis
- Using user as tester
- "Should work"

## Checklist (before reporting done)

```
[ ] Correct component identified (traced from user description)
[ ] Data path traced (source -> parent -> child -> render)
[ ] Hypothesis stated
[ ] Build succeeded
[ ] Build contains change (grep)
[ ] Server serves new build (curl)
[ ] Backend verified (curl, if applicable)
[ ] Reported verified vs unverifiable
```
