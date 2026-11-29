# Contributing to kolophon

Issues and pull requests are welcome.

## Setup

Needs Node 20+, pnpm 10 and a Chromium-based browser.

```bash
git clone https://github.com/devv-sam/kolophon.git
cd kolophon && pnpm install && pnpm build
pnpm compile && pnpm test
```

To try a local build in an app: `npm install --save-dev /path/to/kolophon`.

## Branches

Branch from `main` and open PRs against `main`.

## Commits

[Conventional commits](https://www.conventionalcommits.org), one-line subject,
present tense, under 72 characters:

```
feat: add retry to the fetch step
fix: resolve fallback font detection on variable fonts
docs: shorten the install steps
```

Types: `feat`, `fix`, `chore`, `refactor`, `docs`.

## Pull requests

Keep changes focused — one concern per PR. Describe what changed and how you
checked it. PRs are squash merged, so the PR title must be a conventional commit.
