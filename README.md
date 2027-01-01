<p align="center"><img src="assets/banner.png" alt="ContextLens Turbo: finds code by what you meant. A cartoon Davor holds a magnifying glass over lines of code." width="100%"></p>

<p align="center"><b><a href="https://davor.cukeric.com/projects/contextlens">Full write-up with live demos</a></b> &nbsp;·&nbsp; <a href="#two-searches-one-answer">How it works</a> &nbsp;·&nbsp; <a href="#set-it-up">Set it up</a> &nbsp;·&nbsp; <a href="https://github.com/cukeric/contextlens">The original ContextLens</a></p>

You remember what the code does. You don’t remember what somebody called it.

ContextLens Turbo gives AI coding agents a map of your project that they can search by meaning. Ask for “check who’s logged in” and it can find `validateToken`, even though the two have no words in common.

## Two searches, one answer

```mermaid
flowchart LR
    Q(["check who’s<br/>logged in"]) --> K["Search by word"] --> R["Combine the<br/>two rankings"]
    Q --> V["Search by meaning"] --> R
    R --> A(["validateToken<br/>checkCredentials"])
    classDef sky fill:#a9c9f0,stroke:#15171c,color:#15171c
    classDef sun fill:#f5c65b,stroke:#15171c,color:#15171c
    classDef ink fill:#18264f,stroke:#15171c,color:#fff
    class Q,A sky
    class K,V sun
    class R ink
```

A word search is exact but literal. A meaning search is clever but vague. Turbo runs both and puts the results that do well in either one at the top.

## Which one do you need?

| | [ContextLens](https://github.com/cukeric/contextlens) | ContextLens Turbo |
|---|:--:|:--:|
| Finds code by name | ✅ | ✅ |
| Finds code by meaning | no | ✅ |
| Works without an API key | ✅ | ✅ |
| First index, on a 188-file project | about 2 seconds | about 20 seconds |
| One-time model download | none | about 23 MB |

Both offer the same seven tools, so you can switch without changing how your agent works. Timings are from my own tests.

## Small enough for a laptop

Searching by meaning turns each piece of code into a long list of numbers. Turbo shrinks those lists to about a seventh of their size:

```mermaid
xychart-beta
    title "Bytes stored for each piece of code"
    x-axis ["Uncompressed", "Turbo"]
    y-axis "Bytes" 0 --> 1600
    bar [1536, 224]
```

The method builds on published research: [PolarQuant](https://arxiv.org/abs/2502.02617), [QJL](https://arxiv.org/abs/2406.03482) and [TurboQuant](https://arxiv.org/abs/2504.19874).

## The seven tools your agent gets

| Tool | What it does |
|---|---|
| `index` | Reads the project. After the first time, only the files that changed |
| `search` | Finds code and docs by word and by meaning |
| `get` | Fetches one piece, within a size you set |
| `outline` | Shows what’s in a file without its contents |
| `references` | Finds where something is used |
| `context` | Bundles a piece with its relatives, by structure and by meaning |
| `status` | Says what’s in the map and whether the model is ready |

## Set it up

You need Node 20 or newer.

```bash
git clone https://github.com/cukeric/contextlense-turbo.git
cd contextlense-turbo
npm ci && npm run build
```

Then add it to your agent. For Claude Code, put this in `.mcp.json` in your project:

```json
{
  "mcpServers": {
    "contextlens-turbo": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/contextlense-turbo/dist/index.js"]
    }
  }
}
```

Any other agent that supports [MCP](https://modelcontextprotocol.io) can use the same command.

## Good to know

- The first `index` downloads the language model. After that it runs on your machine.
- If the model can’t load, all seven tools keep working with the word search alone.
- It updates when the agent calls `index`, not each time you save.

## Licence

MIT, copyright © 2026 [Davor Cukeric](https://davor.cukeric.com). The banner drawing is mine and isn’t part of that licence. The bundled grammars belong to their own authors, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
