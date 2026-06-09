# Commit message rules (Claude)

When I ask for a commit message, follow these rules and ALWAYS return exactly 3 options.

**Format:** `type: short desc`

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `build`, `ci`, `revert`.

**Rules for the short description:**
- Imperative mood ("add", "fix", "remove").
- Lowercase first letter (except proper nouns like Next.js, JSON).
- No trailing period.
- ≤ 50 chars ideally, never > 72.
- One commit = one purpose (atomic).
- Stay in one language.

**Process:**
1. Analyze the staged change (what + why).
2. Pick the best `type`.
3. Return EXACTLY 3 options:
   - Option 1: most concise (primary recommendation).
   - Option 2: slightly more descriptive.
   - Option 3: alternative angle, or a different type if the change is ambiguous.
4. Do not ask me to re-prompt.
5. If the change mixes unrelated things, note that it should be split, then still give 3 options.

**Output:**
```
1. type: short desc
2. type: short desc
3. type: short desc
```
