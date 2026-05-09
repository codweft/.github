<p align="center">
  <a href="https://codweft.com">
    <img src="../assets/codweft-logo-512.png" alt="Codweft" width="120" />
  </a>
</p>

<h1 align="center">Codweft</h1>

<p align="center">
  <strong>GitHub-native AI agents for issues and pull requests.</strong>
  <br />
  Comment <code>@codweft</code> on any issue or PR to trigger a reviewed,
  audited GitHub Actions run.
</p>

<p align="center">
  <a href="https://codweft.com">codweft.com</a>
  ·
  <a href="https://github.com/apps/codweft">Install on GitHub</a>
  ·
  <a href="https://github.com/codweft/github-actions">Workflows</a>
</p>

---

## Why Codweft

- **GitHub App, not a bot account.** One install on your org. Granular permissions, no PATs, no shared service accounts to rotate.
- **Comment-driven workflows.** `@codweft review`, `@codweft fix`, `@codweft implement`, `@codweft resolve conflicts` — every command is a tracked Actions run.
- **Bring-your-own model keys.** Kimi, Z.AI, MiniMax. Provider routing built in. Keys are written through to your Actions secrets and discarded server-side.
- **Reviewable setup.** Every install opens a pull request adding one router workflow. Read it, approve it, merge it.
- **Open and verifiable.** The reusable workflows live in [`codweft/github-actions`](https://github.com/codweft/github-actions), pinned by tag.

## Repositories

- **[`codweft/codweft`](https://github.com/codweft/codweft)** — Next.js control plane that powers <https://codweft.com>.
- **[`codweft/github-actions`](https://github.com/codweft/github-actions)** — Reusable workflows that run when you comment `@codweft`.

## Get started

1. [Install the GitHub App](https://github.com/apps/codweft) on your organization.
2. Review and merge the setup pull request Codweft opens.
3. Add at least one model API key (`KIMI_API_KEY`, `ZAI_API_KEY`, or `MINIMAX_API_KEY`) in the repository's Codweft dashboard.
4. Comment `@codweft review` on your next pull request.

## Commands

| Command | Scope | What it does |
| --- | --- | --- |
| `@codweft review` | PR | LLM review pass with grouped, actionable comments. |
| `@codweft fix` | Issue / PR | Diagnose and patch — opens a fix PR. |
| `@codweft implement` | Issue | From issue to draft PR; asks clarifying questions when needed. |
| `@codweft resolve conflicts` | PR | Resolves merge conflicts on a stacked branch with documented decisions. |
