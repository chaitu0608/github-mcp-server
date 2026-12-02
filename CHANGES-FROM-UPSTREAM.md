# Changes from upstream

This repository is a copy of **[github/github-mcp-server](https://github.com/github/github-mcp-server)**, taken at upstream commit [`9b7b2007fe20`](https://github.com/github/github-mcp-server/commit/9b7b2007fe2062f6ecc4e39b25404eac60f5f5da) (2026-12-01). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **719 files are identical to upstream**.

## Modified (3)

| File | Change |
|---|---|
| `.github/CODEOWNERS` | Replaced: the upstream code owners do not maintain this copy. |
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (5)

| File | Purpose |
|---|---|
| `.claude/skills/github-mcp-server/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (29)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/ISSUE_TEMPLATE` | 3 |
| `.github/actions` | 1 |
| `.github/agents` | 1 |
| `.github/aw` | 1 |
| `.github/copilot-instructions.md` | 1 |
| `.github/dependabot.yml` | 1 |
| `.github/licenses.tmpl` | 1 |
| `.github/pull_request_template.md` | 1 |
| `.github/scripts` | 2 |
| `.github/workflows` | 15 |
| `CODE_OF_CONDUCT.md` | 1 |
| `SECURITY.md` | 1 |

## Verify it yourself

```bash
git clone https://github.com/github/github-mcp-server.git upstream && git -C upstream checkout 9b7b2007fe2062f6ecc4e39b25404eac60f5f5da
diff -rq --exclude=.git upstream .
```
