# omit

**Omit needless code.** An editorial discipline for AI coding agents: draft less, cite everything, cut last. The rules are words; the hooks, the pre-commit gate and the PR Action are what make them hold.

This wiki is the how-to layer. It does not restate the README: a second copy of anything is a copy that drifts.

## Start here

```
npx @sriinnu/omit init            # drop the rule file into this repo (AGENTS.md by default)
npx @sriinnu/omit hook install    # git pre-commit gate: works with any agent
npx @sriinnu/omit hook install claude   # or codex, ribhu: live sentinels inside the agent (0.6.0+)
```

Then add the [[GitHub Action]] so every PR gets a verdict, whatever wrote the code.

## Where things live

| You want | Go to |
|---|---|
| What omit is, how enforcement works, what it does **not** catch | [README](https://github.com/sriinnu/omit#readme) |
| Copy-paste setup for your agent (Claude Code, Cursor, Codex, Copilot, Cline, Windsurf, …) | [GETTING-STARTED.md](https://github.com/sriinnu/omit/blob/main/GETTING-STARTED.md) |
| The rules themselves, portable to any agent | [AGENTS.md](https://github.com/sriinnu/omit/blob/main/AGENTS.md) |
| Setting up the PR verdict and reading each row of it | [[GitHub Action]] |
| Letting an agent explore a repo without filling its context with every file it read | [[Codemode]] |
| A gate, a sentinel or the Action said something you did not expect | [[Troubleshooting]] |
| The receipt format and how `omit verify` re-checks it | [README: Receipts](https://github.com/sriinnu/omit#receipts-the-claim-and-the-evidence-in-one-line) |
| Measuring omit against a baseline or another skill | [bench/](https://github.com/sriinnu/omit/tree/main/bench) |

## Get it

- GitHub Marketplace: [omit audit](https://github.com/marketplace/actions/omit-audit)
- npm: [`@sriinnu/omit`](https://www.npmjs.com/package/@sriinnu/omit)
- Claude Code: `/plugin marketplace add sriinnu/omit`, then `/plugin install omit@omit`
- Any SKILL.md-aware agent: `npx skills add sriinnu/omit`
