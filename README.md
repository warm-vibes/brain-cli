# wv-brain

Single-binary CLI for the **brain** knowledge graph used by the
[warm-vibes](https://github.com/warm-vibes) team.

`wv-brain` talks to the brain MCP server (default
`https://brain.warmvibes.work`) over Streamable HTTP + OAuth 2.1.
Every command authenticates with a brain JWT obtained via the
RFC 8628 device flow.

The brain server itself lives in the (private)
[`warm-vibes/brain`](https://github.com/warm-vibes/brain) repo. This
repo only ships the cross-compiled client binaries.

---

## Install (one curl)

```sh
ARCH=$(uname -m | sed 's/x86_64/amd64/')
OS=$(uname -s | tr A-Z a-z)
curl -fsSL "https://github.com/warm-vibes/brain-cli/releases/latest/download/wv-brain-${OS}-${ARCH}" \
  -o /usr/local/bin/wv-brain
chmod +x /usr/local/bin/wv-brain
wv-brain --version
```

If `/usr/local/bin` needs sudo and you'd rather not, drop the binary
into `~/.local/bin` and put that on your `$PATH`.

Platforms shipped each release: `darwin-arm64`, `darwin-amd64`,
`linux-amd64`, `linux-arm64`.

---

## First-run

```sh
wv-brain auth          # opens browser, runs RFC 8628 device flow
wv-brain status        # confirm JWT + identity vs /api/me
wv-brain stats         # graph overview
```

Token lives at `~/.config/wv-brain/auth.json` (mode 0600). Lasts 7 days.
Re-run `wv-brain auth` to renew, or `wv-brain logout` to wipe.

You must be a member of the `warm-vibes` GitHub organization for the
OAuth flow to succeed.

---

## Commands

### Auth
- `wv-brain auth [--brain URL]` — sign in via device flow
- `wv-brain status` — local token + live `/api/me` check
- `wv-brain logout` — delete the local token

### Read (mirrors brain MCP tools)
- `wv-brain stats` — node + edge counts (brain.stats)
- `wv-brain search "<query>" [-k 10]` — hybrid vector + keyword + graph search (brain.search)
- `wv-brain expand <node-id> [--hops 2] [--rel REL]` — graph neighborhood (brain.expand)
- `wv-brain resume [--user LOGIN]` — your last Claude session with decisions + open tasks (brain.resume)

### Write
- `wv-brain ingest <file> [--source S] [--project P]` — upload one markdown
- `wv-brain session <file.jsonl>` — upload one Claude Code transcript
- `wv-brain ingest-local [--dry]` — walk `~/.claude/{projects/*/memory,plans,projects/*/*.jsonl}` and post warm-vibes-scoped content

---

## Project policy

The brain server enforces a `.projectconfig` allow/deny list. The CLI
respects it client-side too — `ingest-local` skips anything that doesn't
match the live policy (`GET /api/admin/policy`).

The current policy permits content from `warm-vibes/`, `linear://warm-vibes/`,
`session://`, `github://warm-vibes/` sources and `~/code/(wv|warm-vibes-space)/`
+ `~/.claude/...` paths under recognized warm-vibes slug conventions.

---

## License

MIT
