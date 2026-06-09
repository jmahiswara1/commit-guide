![Commit Guide banner](./assets/banner.png)

# Commit Guide 🧞

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![Made for AI assistants](https://img.shields.io/badge/made%20for-AI%20assistants-blueviolet.svg)](#)
[![Format](https://img.shields.io/badge/format-type%3A%20short%20desc-blue.svg)](#-required-format)

An AI-powered commit message guide. Stop second-guessing your commit messages — point your AI assistant at this guide and get **3 clean, rule-compliant options** every time.

> Format: `type: short desc`

🇮🇩 **Bahasa Indonesia:** [`README.id.md`](./README.id.md)

---

## ✨ What is this?

When you're deep in a project, writing a good commit message can be a small but constant friction: *"Is this a `feat` or a `refactor`? How do I phrase it?"*

This repo is a single, reusable **AI prompt file** ([`COMMIT_GUIDE.md`](./COMMIT_GUIDE.md)) that teaches any AI assistant your commit rules. You hand it your code changes, it hands you **3 commit message options**. No re-explaining the rules each time.

## 🧠 How it works

A commit guide is really just a **text file of rules that an AI reads**. The flow:

1. You finish coding → `git add` your changes.
2. Grab a summary of the change: `git diff --staged`.
3. Give that change to your AI **together with this guide** → it returns **3 options**.
4. You pick one → `git commit -m "..."`.

Modern AI coding tools **auto-load** certain rule files, so once the file is in your project, the AI follows it automatically.

```mermaid
flowchart LR
    A["git add changes"] --> B["git diff --staged"]
    B --> C["AI reads diff + COMMIT_GUIDE.md"]
    C --> D["3 commit options"]
    D --> E["You pick one -> git commit"]
```

## 🚀 Quick start

### Option A — Drop in the guide
Copy [`COMMIT_GUIDE.md`](./COMMIT_GUIDE.md) into the root of your project, then tell your AI: *"Follow COMMIT_GUIDE.md and suggest commit messages for my staged changes."*

### Option B — Use an auto-loaded rules file
Most AI tools read a specific file automatically. Copy the matching template from [`templates/`](./templates):

| Tool            | File it auto-loads                       | Template                                            |
| --------------- | ---------------------------------------- | --------------------------------------------------- |
| Cursor          | `.cursorrules`                           | [`templates/.cursorrules`](./templates/.cursorrules) |
| Claude / Claude Code | `CLAUDE.md`                         | [`templates/CLAUDE.md`](./templates/CLAUDE.md)       |
| GitHub Copilot  | `.github/copilot-instructions.md`        | [`templates/copilot-instructions.md`](./templates/copilot-instructions.md) |

## 🏷️ Commit types

`feat` · `fix` · `docs` · `style` · `refactor` · `perf` · `test` · `chore` · `build` · `ci` · `revert`

Full table and rules live in [`COMMIT_GUIDE.md`](./COMMIT_GUIDE.md).

## 📖 Examples

See [`examples.md`](./examples.md) for real "diff → 3 commit options" walkthroughs.

## 🪝 Enforce it with Git (optional)

Want Git itself to help? This repo ships two optional helpers.

### 1. Commit template ([`.gitmessage`](./.gitmessage))
Pre-fills your editor with the format + a type cheat sheet whenever you run `git commit`:

```bash
git config commit.template .gitmessage
```

### 2. `commit-msg` hook ([`git-hooks/commit-msg`](./git-hooks/commit-msg))
Validates that every commit message matches `type: short desc` and warns if the subject is too long:

```bash
# from your repo root
cp git-hooks/commit-msg .git/hooks/commit-msg
chmod +x .git/hooks/commit-msg

# ...or share the hooks via version control
git config core.hooksPath git-hooks
```

## 🤝 Contributing

Contributions are welcome! See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## 📄 License

[MIT](./LICENSE)
