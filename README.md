# Kiwi Shopping (kiwi购物智能体)

Hermes plugin package for the Kiwi buyer runtime — catalog id `kiwi-shopping`,
GitHub repo [`harrylabsj/hermes-plugin-kiwi`](https://github.com/harrylabsj/hermes-plugin-kiwi).
The catalog entry was named `kiwi` up to v1.2.9; from v1.3.0 it ships as
`kiwi-shopping` (the old id is retired — install the new one).

Source suppliers and negotiate purchases from Hermes Agent through
[Kiwi](https://github.com/harrylabsj/kiwi)'s buyer MCP server — an open-source
A2A commerce runtime for supplier discovery, RFQ fan-out, negotiation,
non-binding agreements and trade handoff. Kiwi never handles payments and
never places orders.

Sourcing searches are **dual-source**: Kiwi Network results come from
`kiwi_search`, and — when the session has web search / page-reading tools
enabled — the skill also reports internet e-commerce listings as a separate,
labelled section. The internet path is a host capability, not a guarantee of
this plugin: when those tools are unavailable the skill says the internet side
was not searched instead of implying it was.

This is a portable [Agent Plugins v1](https://agent-plugins.org) package. One
install ships:

- `mcp.json` — the Kiwi Buyer MCP server entry (`kb`), registered for every
  new session while the plugin is enabled. No `mcp_servers` edits in
  config.yaml.
- `skills/kiwi-buyer/` — the sourcing workflow skill: when to use which tool,
  the search → RFQ → negotiate → agreement → handoff loop, dual-source rules
  (source separation, `network_search` query status, price kinds, the ban on
  sending internet listings into an RFQ), CommerceIntent rules, and the
  authorization/error-handling contract. English is the default and
  authoritative version ([SKILL.md](skills/kiwi-buyer/SKILL.md)); a Chinese
  translation ships as [SKILL.zh-CN.md](skills/kiwi-buyer/SKILL.zh-CN.md).

## Install

```bash
hermes plugins install kiwi-shopping   # from the Nous plugin catalog
hermes plugins enable kiwi-shopping
```

Alternatively, install straight from this repo:

```bash
hermes plugins install https://github.com/harrylabsj/hermes-plugin-kiwi
hermes plugins enable kiwi-shopping
```

Then start a new Hermes session. The skill is available via `skill_view`
(`skills_list` shows its qualified name under this plugin's namespace). Node.js/npm must
be on `PATH` (the server is launched with `npx -y @harrylabsj/kiwi@0.12.46 mcp
serve`). The first launch downloads the pinned package.

Health check without Hermes:

```bash
npx -y @harrylabsj/kiwi@0.12.46 mcp serve <<'EOF'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}
EOF
```

## What you get

The pinned runtime (`@harrylabsj/kiwi@0.12.46`) exposes 13 tools: `kiwi_search`
(supplier discovery, Kiwi Network only), `kiwi_request_quotes` (RFQ),
`kiwi_get_task`, `kiwi_negotiate`, `kiwi_accept_agreement`, `kiwi_get_agreement`,
`kiwi_handoff`, the `kiwi_approve` / `kiwi_reject` approval gates, and the
merchant pull-subscription tools (`kiwi_follow_merchant` /
`kiwi_unfollow_merchant` / `kiwi_list_follows` / `kiwi_get_follow_updates`).
The tool set always follows the pinned version, not this README.

Hermes exposes them as `mcp__kb__<tool>` (the server key is `kb`; Hermes does
not namespace MCP tools by plugin).

## How it works

- The buyer discovers merchants through the public Kiwi catalog
  (`https://catalog.kiwi.harrylabsj.com`, built-in default) and then talks to
  merchants directly over A2A. No local marketplace daemon required.
- `kiwi_accept_agreement` and `kiwi_handoff` default to **ask** — the agent
  must show you candidate, terms and amount, and only proceeds after your
  explicit confirmation (`kiwi_approve`). The built-in policy sets payment to
  **never**; Kiwi produces a handoff entry (checkout/PO/contact), it does not
  pay or order.
- State lives in a local SQLite store (default `~/.kiwi/mcp/dsh.sqlite`, HOME
  based). Override with `KIWI_MCP_DB`, `KIWI_PRINCIPAL`, `KIWI_BUYER_AGENT`
  environment variables if needed. No credentials are required at install
  time.

## Version pinning

`mcp.json` pins `@harrylabsj/kiwi@0.12.46`. It also declares the `kiwi-shopping`
entry tag for Kiwi Catalog search attribution. The tag takes effect after the
pin is updated to a Buyer Core release that supports `KIWI_CATALOG_BUYER_ENTRY`.
This is an analytics label, not a buyer identity or credential.

The buyer is anonymous by default. To read protected results back (a
merchant's `GetTask` behind the B-05 identity gate), export
`KIWI_A2A_SIGNING_KEY_DIR` before launching Hermes — the server then signs every
outbound A2A request with its persistent Ed25519 key, and the merchant has to
trust that public key (its `a2a-trusted-keys.json`, loaded at startup). Bumping the pin is a commit to this
repo followed by a reviewed SHA bump in the
[hermes-agent plugin catalog](https://github.com/NousResearch/hermes-agent/tree/main/plugin-catalog).
`@latest` is deliberately not used.

## Attribution

Kiwi and the Kiwi Buyer MCP server are part of the open-source
[harrylabsj/kiwi](https://github.com/harrylabsj/kiwi) project (Apache-2.0).
This packaging plugin is Apache-2.0 as well.
