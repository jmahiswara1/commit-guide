# Examples

Real-world walkthroughs: given a change, here are the **3 commit message options** the AI should produce. Use these to calibrate the AI's output.

---

## Example 1 — New feature

**Change:** Added a `ProjectPage` component that renders project data from `portfolio.json`.

```
1. feat: add ProjectPage component from JSON
2. feat(portfolio): render projects dynamically from portfolio.json
3. feat: map portfolio.json into per-project pages
```

---

## Example 2 — Bug fix

**Change:** Footer was overlapping content when printing to A4 landscape; adjusted print CSS.

```
1. fix: correct footer layout in A4 landscape print
2. fix(print): stop footer overlapping content on export
3. style: adjust @media print spacing for footer
```

*Note: option 3 uses a different type because the change is purely CSS — pick `fix` if it resolved a visible bug, `style` if it was cosmetic only.*

---

## Example 3 — Documentation

**Change:** Added a section to the README explaining how to export a PDF via the browser print dialog.

```
1. docs: add PDF export instructions
2. docs(readme): explain print-to-PDF workflow
3. docs: document Ctrl+P save-as-PDF steps
```

---

## Example 4 — Refactor

**Change:** Split a large component into `ProjectPage` and a reusable `Field` component. No behavior change.

```
1. refactor: extract Field component
2. refactor(portfolio): split ProjectPage into smaller parts
3. refactor: separate field rendering from page layout
```

---

## Example 5 — Maintenance

**Change:** Bumped `next` and a few dev dependencies in `package.json`.

```
1. chore: bump dependencies
2. chore(deps): update next and dev dependencies
3. build: upgrade next to latest version
```

---

## Example 6 — Mixed change (should be split)

**Change:** Added a new contact form AND fixed an unrelated typo in the footer.

```
⚠️ This looks like two separate changes. Consider splitting into two commits.

For the contact form:
1. feat: add contact form
2. feat(contact): add form with validation
3. feat: implement contact form submission

For the typo:
1. fix: correct typo in footer
2. docs: fix footer wording
3. style: fix footer text typo
```
