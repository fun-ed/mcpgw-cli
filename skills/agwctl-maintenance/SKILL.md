---
name: agwctl-maintenance
description: Verify, upgrade or release the mcpgw-cli repo (agwctl). Use when asked to check gateway tool health, bump dependencies, re-verify after an agentgateway upgrade, or tag a release.
---

# agwctl maintenance

## Quality gates

```bash
cd <repo-root-or-worktree>
mise exec -- go build -o agwctl ./cmd/agwctl && mise exec -- go vet ./... && mise exec -- go test ./...
```

Require all three when changing the CLI or preparing a CLI release. `.tool-versions`
pins Go 1.27.3 for mise. The module minimum is Go 1.26.7.

## Live checks against the gateway

```bash
./agwctl help mcp                      # offline guide, no gateway required
./agwctl doctor --expect-targets 8     # registry health only, not tool success
./agwctl tools list --json | jq 'group_by(.target) | map({(.[0].target): length}) | add'
./agwctl tools list -v                  # negotiated protocol version on stderr
./agwctl tools search "search"          # should be fast after the first run (cache)
./agwctl call deepwiki_read_wiki_structure --arg repoName=agentgateway/agentgateway --max-chars 300
./agwctl tools describe duckduckgo-search_search
./agwctl call duckduckgo-search_search --arg query="model context protocol" --arg max_results=2 --jq .
```

Compare counts with `mise exec -- python3 ~/temp/agentgateway/agw-mcp.py verify`
and the dated baseline in that project's `README.md`. Inspect actual search
result URLs and check for rate-limit messages in the response body.
`tools list`, `tools describe`, and `doctor` query the live gateway. Only
`tools search` uses the name and description cache. Run gateway smoke from its own
directory with `mise exec -- python3 agw-mcp.py smoke`.

## After an agentgateway upgrade

1. For a sidecar-only change, follow Sidecar rollout in `~/temp/agentgateway/README.md`.
   For a gateway image upgrade, use the gateway upgrade runbook in `CLAUDE.md` there.
2. Re-run the live checks above; watch the negotiated protocol version
3. If the gateway gains MCP 2026-07-28 (stateless, `server/discover`),
   evaluate a go-sdk bump and update `PLAN.md` fit statement and risk table
4. Only after everything is green, update the README fit line

### DuckDuckGo search on the local Camofox deployment

If DuckDuckGo tools are listed but search returns no URLs, verify that the
host Camofox browser is connected, then test the search through the gateway.

```bash
curl -fsS http://127.0.0.1:19377/health | jq -e '.ok and .browserConnected'
cd ~/temp/agentgateway
mise exec -- python3 agw-mcp.py smoke duckduckgo-search
```

After changing the backend, run the full `agw-mcp.py smoke`. The local
deployment runbook is the DuckDuckGo browser backend section of
`~/temp/agentgateway/README.md`.

## Dependencies

- go-sdk follows MCP spec releases; cobra and gojq are boring pins
- patch bumps: just run the gates; minor bumps: update the table in `PLAN.md` §5
- add a one-line reason to `PLAN.md` §5 for any new dependency

## Release and docs sync

- When the user requests publishing, tag and push the requested version, then update the status table in `PLAN.md`.
- Behavior changes (flags, output, exit codes) require same-PR updates to
  `AGENTS.md`, `skills/README.md` and `skills/*/SKILL.md`
- The tool-list cache lives in `os.UserCacheDir()/agwctl/`; deleting it is safe
