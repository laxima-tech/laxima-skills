---
name: antt-mcp
description: Call the AnTT proof checker from any MCP host (Claude, opencode, Hermes): check a file, report verdicts, get types, normalise terms. Use when an agent needs checker verdicts without shelling out to the antt CLI.
license: Apache-2.0
---

# antt-mcp

The proof checker as an MCP server. AnTT is already a plugin-able Rust library
and `antt lsp --stdio` covers editors; what was missing is the agent surface.
This is a thin stdio MCP server over the `antt` CLI: each MCP tool maps to one
antt subcommand and the verdict text is returned as the tool result. The server
holds no state; every call is a fresh antt invocation, so the cache
(`~/.cache/antt`) is what makes repeated checks fast.

## Usage

```console
$ antt-mcp                     # run the MCP server on stdio
$ antt-mcp --check FILE        # one-shot check (for testing)
$ antt-mcp --type FILE NAME    # one-shot type query (for testing)
```

## Tools exposed

| Tool | Returns |
|---|---|
| `antt_check(file)` | verdict + receipt text |
| `antt_report(file)` | report: verdicts, axioms, notes |
| `antt_type(file, name)` | the type of a declaration |
| `antt_nf(file, name)` | normal form of a term |
| `antt_info(file)` | project/module info |
| `antt_tokens(file)` | token-level type info (hover data) |

## Wiring an MCP host

Point the host at the script over stdio, e.g. for Claude Code:

```json
{
  "mcpServers": {
    "antt": {
      "command": "python3",
      "args": ["/path/to/antt-mcp.py"]
    }
  }
}
```

The `antt` binary must be on PATH (or patched into the script). Build it with
`cargo build --release -p antt` inside the AnTT folder.

## Why an agent wants this

Rattle proofs are terms in AnTT, and open goals are normal. With the checker as
an MCP tool, an agent can check a file after each edit, read the verdict and
axiom list, and close one goal at a time without leaving the host. The rattle
skill assumes the `antt` skill's syntax tables; antt-mcp is the same checker
reached through the host's tool channel instead of a shell.
