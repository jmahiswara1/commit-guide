# Commit message rules (GitHub Copilot)

Place this file at `.github/copilot-instructions.md` in your repo.

When asked to write a commit message, follow these rules and ALWAYS return exactly 3 options.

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
3. Return EXACTLY 3 options (concise / descriptive / alternative angle).
4. Don't ask the user to re-prompt.
5. If the change mixes unrelated things, note it should be split, then still give 3 options.

**Output:**
```
1. type: short desc
2. type: short desc
3. type: short desc
```
