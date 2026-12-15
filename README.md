# Geonode plugin for Hermes Agent

<img src="assets/logo.png" alt="Geonode" width="96" height="96">

Give MCP-compatible AI assistants web search and content collection tools. Extract pages, discover URLs, crawl sites and run batches for research and downstream analysis. This plugin connects [Hermes Agent](https://hermes-agent.nousresearch.com) to the hosted Geonode MCP server and adds four Geonode skills. It is an [Agent Plugins](https://agent-plugins.org) 1.0.0 package: a manifest, an MCP connection and Markdown skills, with no local code or runtime dependencies.

## What's included

- **`mcp.json`**: the hosted Geonode MCP server at `https://mcp.geonode.com/mcp`, as the `geonode` server
- **`skills/scrape-page`**: saves a web page as Markdown with its source URL
- **`skills/extract-dataset`**: turns pages into CSV or JSON rows
- **`skills/research-web`**: answers a question with citations from pages it read
- **`skills/geonode-overview`**: explains what Geonode does and how access works

## Install

```bash
hermes plugins install geonode
hermes plugins enable geonode
```

Portable packages are installed disabled, so enable it in the profile you chat from.

## Connect your Geonode account

The plugin sends your Geonode API key in the `X-Api-Key` header. [Create a free Geonode account](https://app.geonode.com/signup), copy your API key and save it to the active Hermes profile:

```bash
hermes config set GEONODE_API_KEY your-key
```

Keep the key out of chat, URLs and files you share. Hermes stores it in the profile's `.env`; the plugin never reads it directly.

## Use

Ask in plain language, for example: "Fetch https://example.com with Geonode and tell me what is on the page." Hermes names the tools `mcp__geonode__<tool>` (`mcp__geonode__extract`, `mcp__geonode__search`, `mcp__geonode__crawl` and others); the skills refer to them by that name.

- The server connects a few seconds after Hermes starts. If the first message gets no Geonode tools, wait a moment and start a new session.
- **Approvals.** The plugin declares the server `untrusted`, so Hermes asks before every Geonode tool call (once, for the session or always). Unattended runs such as cron cannot answer, so those calls fail instead of running.
- Without a key the server does not connect, and Hermes reports that `GEONODE_API_KEY` is not set. With a wrong key the tool call returns "Invalid API key".

## What is sent and where

- **Network.** The plugin talks only to `https://mcp.geonode.com/mcp`. It sends the page URLs and search queries your agent asks for, with the requested options such as output format, and your API key in the `X-Api-Key` header. Geonode then fetches the pages from their websites and returns the content.
- **Your account.** Calls run under your Geonode account and count against its plan.
- **Local effects.** None from the plugin itself: no scripts, hooks, shell commands, background processes or dependencies. Hermes writes files such as Markdown or CSV only when you ask for them.
- **Credentials.** The plugin stores nothing. The key lives in your Hermes profile.
- **Telemetry.** None.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact). [Documentation](https://docs.geonode.com) · [Try Geonode for free](https://app.geonode.com/signup) · MIT license
