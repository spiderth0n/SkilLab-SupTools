# SkilLab-SupTools

> **V2 documentation** for branch `SkilLab-SupTools-V2`. Stable core is `main`; V2 changes reach it only through pull requests. See [SkilLab branches](https://github.com/spiderth0n/SkilLab/blob/SkilLabV2/docs/BRANCHES.md) and [installation on every OS](https://github.com/spiderth0n/SkilLab/blob/SkilLabV2/docs/INSTALL.md).

I gathered the supporting tools for [SkilLab](https://github.com/spiderth0n/SkilLab) in this repo as Git submodules. Each one already exposed an MCP server and/or an HTTP API, so any agent on any platform could call it.

| Folder | Repo | What it does |
| --- | --- | --- |
| `pagely` | [Pagely](https://github.com/spiderth0n/Pagely) | Website, blog and portfolio generator for GitHub Pages (Markdown to offline-first PWA), with an MCP server |
| `pkgyard` | [Pkgyard](https://github.com/spiderth0n/Pkgyard) | Self-hosted package registry on GitHub (PEP 503 index, npm metadata, GHCR docs), with MCP tools |
| `cronbot` | [Cronbot](https://github.com/spiderth0n/Cronbot) | Serverless scheduled robot on GitHub Actions cron (uptime, page watch, RSS digest, JSON backup), with an MCP server |
| `notewell` | [Notewell](https://github.com/spiderth0n/Notewell) | Personal knowledge base (Markdown notes, wikilinks, backlinks, graph), with a CLI and MCP server |
| `replin` | [Replin](https://github.com/spiderth0n/Replin) | Universal converter: turns any installable repo or MCP server into a plugin for Android, iOS, Claude Desktop and generic MCP clients |
| `plugtest` | [Plugtest](https://github.com/spiderth0n/Plugtest) | Deciphers any repo and calibrates it into an Android plugin (AAR + harness app), on-device or via a remote bridge |

## Get everything

```bash
git clone -b SkilLab-SupTools-V2 --recurse-submodules https://github.com/spiderth0n/SkilLab-SupTools.git
# or, in an existing clone:
git submodule update --init --recursive
```

Update all tools to their latest commits with `git submodule update --remote`.

I left each tool's licence, README and setup instructions in its own repo.
