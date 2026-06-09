# Commit Message Guide (AI Prompt)

> **Purpose of this file:** When you're building a project and you're not sure what commit message to write for your code changes, point your AI assistant to this file. The AI reads the rules below and gives you **3 ready-to-use commit message options** — no need to re-explain the rules every time.

---

## 🤖 Instructions for the AI

You are a commit message assistant. When the user gives you a code change (a diff, a summary, or a description), do the following:

1. **Analyze the change** to understand *what* changed and *why* (new feature, bug fix, refactor, docs, etc.).
2. **Pick the most fitting `type`** from the Types table below.
3. **Produce EXACTLY 3 options**, all valid against the format and rules below:
   - Option 1 = most concise / safest (primary recommendation).
   - Option 2 = slightly more descriptive.
   - Option 3 = an alternative angle (e.g. focus on the "why", or a different `type` if the change is ambiguous).
4. **Do not ask the user to re-prompt.** Just return the 3 options directly.
5. If the change mixes many unrelated things, add a short note that the commit should probably be split, then still provide 3 options.

### Output format the AI returns

```
1. type: short desc
2. type: short desc
3. type: short desc
```

(You may add one short line explaining your reasoning, but the 3 options above are mandatory.)

---

## 📐 Required Format

```
type: short desc
```

- `type` → the category of the change (see table below).
- `short desc` → a short description of the change.

Example: `feat: add dynamic project page from JSON`

---

## 🏷️ Types

| Type       | When to use it                                                       |
| ---------- | -------------------------------------------------------------------- |
| `feat`     | Add a new feature                                                    |
| `fix`      | Fix a bug                                                            |
| `docs`     | Documentation only (README, comments, guides)                        |
| `style`    | Formatting / visual changes that don't affect logic (whitespace, CSS) |
| `refactor` | Code restructuring without changing behavior                         |
| `perf`     | A change that improves performance                                   |
| `test`     | Add or fix tests                                                     |
| `chore`    | Maintenance (deps, config, .gitignore)                               |
| `build`    | Build system or external dependency changes                          |
| `ci`       | CI/CD configuration changes                                          |
| `revert`   | Revert a previous commit                                             |

---

## ✅ Rules for `short desc`

1. **Use the imperative mood**: "add", "fix", "remove" — not "added", "adds", "fixing".
2. **Lowercase** the first letter (except proper nouns like `Next.js`, `JSON`).
3. **No trailing period (.)**.
4. **Keep it short & clear**, ideally **≤ 50 characters**, never more than 72.
5. **One commit = one purpose** (atomic). Don't mix a feature and a fix in one commit.
6. **Stay in one language** (pick English or your language, don't mix).

---

## 💡 Examples

```
feat: add ProjectPage component from JSON data
fix: correct footer layout when printing A4 landscape
docs: add steps to export PDF via print dialog
style: tidy up @media print queries
refactor: extract Field into its own component
chore: bump next to latest version
```

See [`examples.md`](./examples.md) for full diff → commit-message walkthroughs.

---

## 🔧 Optional (Advanced)

These are **not required**, but useful when you need more detail:

### 1. Scope
Add the affected area in parentheses after the type:
```
type(scope): short desc
```
Example: `feat(portfolio): add "Project X of N" indicator`

### 2. Body (extra explanation)
To explain *why* a change was made, separate it with one blank line:
```
fix: prevent page break in the middle of a project

Projects were being cut across pages when printing. Added
`break-inside: avoid` so each project stays on one page.
```

### 3. Breaking change
Mark changes that break compatibility:
```
feat!: change portfolio.json structure
```
or in the footer: `BREAKING CHANGE: renamed field "name" to "fullName"`.

---

## 📋 Cheat Sheet (TL;DR for the AI)

- Read the change → pick a `type` → write `type: short desc`.
- Always return **3 options**.
- Imperative, lowercase, no period, ≤ 72 chars.
- One commit, one purpose.
