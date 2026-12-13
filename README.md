# SitePlenty for Claude and Grok

Connects Claude (Claude.ai, Claude Desktop, Claude Code, Cowork) and Grok Build to
[SitePlenty](https://siteplenty.com) through its remote MCP server.

Build complete websites by chat: the assistant writes every page, adds photos and a blog, shows you a preview of each draft and publishes when you approve. Every page is set up for Google and AI search.

## What the tools can do

The tools read and change your SitePlenty account. They can create websites,
write, edit and delete pages, files and blog or collection entries, upload
images, preview drafts, publish a website to the web and unpublish entries,
merge draft branches into the live site, connect a custom domain and change
its DNS records, update your company settings, leave a company and transfer
company ownership to another member. Publishing makes pages public on the
internet; the assistant asks you before it publishes.

In short, the server's tools can publish (websites and entries), delete
(pages, files and entries) and change access (leave a company or transfer its
ownership). Connecting a custom domain uses one of the account's domain
connection slots; extra slots are a paid add-on that you buy in the SitePlenty
app, not through these tools.

## Install

**Claude Code**

```
/plugin marketplace add siteplenty/siteplenty-plugin
/plugin install siteplenty@siteplenty-plugin
```

**Gemini CLI**

```
gemini extensions install https://github.com/siteplenty/siteplenty-plugin
```

**Claude.ai / Desktop / Grok (grok.com):** add a custom connector with this URL:

```
https://app.siteplenty.com/api/v0/mcp/tools
```

You sign in with your SitePlenty account the first time a tool is used.

## Network endpoints and credentials

- MCP server: `https://app.siteplenty.com/api/v0/mcp/tools` (streamable HTTP).
- Sign-in: OAuth 2.0 with PKCE against `https://app.siteplenty.com`. The plugin stores no
  credentials and asks for no API keys.

## Contents

- `.mcp.json`: the remote MCP server.
- `skills/siteplenty/SKILL.md`: how to use the tools safely.

## Support

- Website: https://siteplenty.com
- Privacy: https://siteplenty.com/privacy
- Terms: https://siteplenty.com/terms

## License

MIT
