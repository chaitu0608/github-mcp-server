# GitHub MCP Server in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [github/github-mcp-server](https://github.com/github/github-mcp-server) by GitHub · License: MIT (see LICENSE).

**Layer:** Hands — How agents act: code, issues, deploys, cloud resources, email and docs.

## What it is

An MCP server exposing GitHub as tools: read and search code, manage issues and pull requests, review, read Actions runs and logs, security alerts and more. Run it remotely (hosted by GitHub) or locally via Docker or binary, with toolsets to limit scope.

## Its job in a swarm

The code hands. Agents open issues, push branches, review PRs and read CI logs through one scoped token.

## Install

```bash
docker pull ghcr.io/github/github-mcp-server
```

## Quick start

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
               "-e", "GITHUB_TOOLSETS=repos,issues,pull_requests,actions",
               "ghcr.io/github/github-mcp-server"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "<fine-grained token>" }
    }
  }
}
```

## Wiring it in, step by step

1. Create a fine-grained token with only the repos and scopes the agent needs.
2. Add the server to your MCP client config (or use the remote URL).
3. Limit toolsets with GITHUB_TOOLSETS.
4. Use read-only mode for review agents.

## Works well with

- **Conductor** — Spec-driven development: project context lives in the repo, so every agent starts out knowing it. ([mirror](https://github.com/chaitu0608/conductor))
- **Gitleaks** — Catches API keys and secrets before they land in a commit. ([mirror](https://github.com/chaitu0608/gitleaks))
- **Cloud Run MCP** — Lets agents deploy what they build straight to Cloud Run. ([mirror](https://github.com/chaitu0608/cloud-run-mcp))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `docker image inspect ghcr.io/github/github-mcp-server` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/github/github-mcp-server
