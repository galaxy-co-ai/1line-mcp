# 1line MCP

Marketplace listing files for the hosted 1line MCP server: a Cursor and Grok Bot plugin at the
root and an OpenAI Agent Plugins package in `openai/`. No server code lives here.

- **This repo only points at the live server.** Nothing here builds, runs or tests. A change is
  correct only if it matches what the server at `https://1line.galaxyco.ai` serves today, so
  check the live server or ask before changing a URL, a scope name or a claim in the README.
- **The MCP URL is written in three files** and must be identical in all of them: `mcp.json`,
  `openai/mcp.json` and `README.md`.
- **The listing text is written twice:** `.cursor-plugin/plugin.json` and `openai/plugin.json`
  each carry the name, description and contact details. Change both together. The privacy,
  terms and support links in `openai/plugin.json` and `README.md` must match as well.
- **Some things the listings depend on are served by the live site, not this repo:** the logo at
  `logo_url` in `openai/plugin.json`, the privacy, terms and support pages, and the OpenAI
  domain check at `/.well-known/openai-apps-challenge`. Moving or renaming any of them on the
  server breaks a listing.
- **The OAuth scopes named in `README.md`** (`brain:read`, `brain:write`) describe the live
  server. Update the README when the server's scopes change.
- **The OpenAI upload is a zip of `openai/plugin.json` and `openai/mcp.json` only.** Keep other
  files out of that zip.
- **Marketplace reviewers follow the test steps in `README.md`.** Keep them true to the live
  product.
- No secrets belong here. `headers` in `mcp.json` stays empty; sign in is by OAuth.
