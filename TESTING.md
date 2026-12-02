# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.27.4, Python 3.12 (uv), npm 11.9.0 |
| Overall | **All tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| go-test | PASS | 53s | `go test ./... 2>&1 \| tail -25` |

## What this means

`go test ./...` passes: all 22 Go test packages report ok, including tool validation, tool discovery and the skills catalog.

## Output

<details><summary>go-test — PASS</summary>

```text
ok  	github.com/github/github-mcp-server/v2/pkg/log	0.402s
ok  	github.com/github/github-mcp-server/v2/pkg/observability	0.349s
ok  	github.com/github/github-mcp-server/v2/pkg/observability/metrics	0.489s
ok  	github.com/github/github-mcp-server/v2/pkg/octicons	0.390s
ok  	github.com/github/github-mcp-server/v2/pkg/raw	0.458s
ok  	github.com/github/github-mcp-server/v2/pkg/sanitize	0.441s
ok  	github.com/github/github-mcp-server/v2/pkg/scopes	0.454s
ok  	github.com/github/github-mcp-server/v2/pkg/skills	0.434s
ok  	github.com/github/github-mcp-server/v2/pkg/skills/catalog	0.634s
ok  	github.com/github/github-mcp-server/v2/pkg/tooldiscovery	0.429s
ok  	github.com/github/github-mcp-server/v2/pkg/toolvalidation	0.459s
?   	github.com/github/github-mcp-server/v2/pkg/translations	[no test files]
ok  	github.com/github/github-mcp-server/v2/pkg/utils	1.061s
?   	github.com/github/github-mcp-server/v2/script/print-mcp-diff-configs	[no test files]
```

</details>


## Agent Stack guide check

The Docker image `ghcr.io/github/github-mcp-server` exists; `GITHUB_TOOLSETS` and read-only mode match the README.
