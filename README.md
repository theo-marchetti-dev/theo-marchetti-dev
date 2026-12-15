# Running your own MCP gateway

Notes on MCP gateways you can host yourself: what each one needs and where it stops.

I'm Theo. I build things with Claude Code. Once an agent has more than a few tools, you need one place that decides what it can touch, and that's what a gateway does.

**Who maintains this:** Theo is a pen name. I work with a team whose clients include one of the companies on [the list](https://github.com/theo-marchetti-dev/best-self-hosted-mcp-gateways). The same team keeps [mcp-gateways](https://github.com/mcp-gateways), which compares gateways for large companies.

## Start here

- **[best-self-hosted-mcp-gateways](https://github.com/theo-marchetti-dev/best-self-hosted-mcp-gateways)**: 13 gateways in alphabetical order, with the license, how you run each one and at least one downside. Every downside links to its source.

## What to check first

Read from each project's docs on 14 December 2026:

- Check which MCP version your clients use. Microsoft's gateway [only works with clients on the 2026-07-28 MCP version](https://github.com/microsoft/mcp-gateway/blob/main/docs/mcp-2026-07-28.md). Kuadrant's takes older ones, but for those it [needs Redis](https://github.com/Kuadrant/mcp-gateway/blob/main/docs/guides/scaling.md) before you run a second copy.
- Count your users. LiteLLM's single sign-on is [free for up to 5 users](https://docs.litellm.ai/docs/enterprise). Obot stops at [100 users](https://docs.obot.ai/enterprise/overview) without an Enterprise license key.

## What I haven't done

I've read the docs, but I haven't run these gateways yet.

## Found a mistake?

[Open an issue on the list](https://github.com/theo-marchetti-dev/best-self-hosted-mcp-gateways/issues) with a link to the page that shows the right fact. If you work for one of these companies, or they pay you, say so.
