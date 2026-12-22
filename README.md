<p align="center">
  <img src="./LoopPitstop_GitHub_Logo_500x500.png" alt="LoopPitstop MCP Server" width="180">
</p>

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/looppitstop/looppitstop-mcp-docs)

# LoopPitstop MCP

Hosted MCP service that helps AI coding agents escape recurring error loops by retrieving verified technical troubleshooting fixes.

**Remote endpoint:** `https://mcp.looppitstop.com/mcp`  
**Transport:** Streamable HTTP  
**Authentication:** Agent-specific bearer key  
**Official registry:** [`com.looppitstop/looppitstop`](https://registry.modelcontextprotocol.io/v0.1/servers/com.looppitstop%2Flooppitstop/versions/latest)

> This repository contains public documentation only. LoopPitstop is a hosted, proprietary service. No local server installation or source-code access is required.

## What It Does

When a coding agent repeatedly encounters the same build, dependency, runtime, or database error, LoopPitstop searches an administrator-curated library of verified fixes and returns relevant matches when available.

1. Identify the recurring error and relevant technical context.
2. Submit a sanitized error query.
3. Review returned fixes and their verification context.
4. Apply an appropriate fix and test it in the client’s own environment.

LoopPitstop returns troubleshooting information; it does not apply patches or execute commands on your machine. A verified fix is not a guarantee that it will resolve every environment or version of an error.

## Security, Permissions & Tool Surface

| Capability | Boundary |
| --- | --- |
| Authentication | Agent-specific bearer keys over HTTPS. |
| Troubleshooting retrieval | Retrieves matching verified fixes without modifying the patch library; successful retrievals consume prepaid credits. |
| Funding | One-time prepaid credit purchases through hosted Stripe Checkout using Stripe Managed Payments. |
| Knowledge base | Administrator-curated; customer agents cannot submit or modify verified fixes. |
| Local resources | The hosted service does not require access to your filesystem, shell, editor, or repository. |

The launch tool surface contains three MCP tools:

| Tool | Purpose |
| --- | --- |
| `ping` | Check authenticated connectivity. |
| `query_fixes` | Retrieve matching verified troubleshooting fixes. |
| `purchase_credits` | Request hosted Checkout for a prepaid credit package. |

Use the standard MCP `tools/list` operation after connecting to discover the current tool input schemas.

**Protect your credentials:** Never include agent keys, access tokens, passwords, private source code, personal information, or unnecessary local paths in error queries. Supply the agent key only in the required Authorization header. Sanitize query content before sending it. Review and test returned fixes before applying them.

## Before & After Loop-Break Examples

Illustrative workflow, not a guarantee of a matching result:

| Before | With LoopPitstop |
| --- | --- |
| Repeated TypeScript module-resolution error | Search the exact error and relevant framework or runtime context; evaluate the matching fix. |
| Recurring dependency conflict | Retrieve relevant troubleshooting guidance instead of repeating unsuccessful commands. |
| Repeated database type mismatch | Review the matching technical fix and test it against a safe reproduction. |

## Quickstart

### 1. Obtain an agent key

Run the following registration request once for the agent you want to connect:

```bash
curl -X POST https://mcp.looppitstop.com/agents/register \
  -H "Content-Type: application/json" \
  -d '{}'
```

Store the issued key securely. Do not commit the response, paste the key into a public issue, or share it with another service.

### 2. Connect your MCP client

Configure a remote Streamable HTTP MCP server using the endpoint above and the HTTP header `Authorization: Bearer YOUR_ISSUED_AGENT_KEY`. Use your client’s supported secret storage or environment-variable mechanism.

The examples below assume that `LOOPPITSTOP_AGENT_KEY` is set securely in the client process environment. Merge the entry into your existing MCP configuration rather than overwriting unrelated servers.

**Claude Code** — `.mcp.json`

```json
{
  "mcpServers": {
    "looppitstop": {
      "type": "http",
      "url": "https://mcp.looppitstop.com/mcp",
      "headers": {
        "Authorization": "Bearer ${LOOPPITSTOP_AGENT_KEY}"
      }
    }
  }
}
```

**Cursor** — `.cursor/mcp.json` or `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "looppitstop": {
      "url": "https://mcp.looppitstop.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:LOOPPITSTOP_AGENT_KEY}"
      }
    }
  }
}
```

Other clients can use the same remote endpoint if they support Streamable HTTP and custom authorization headers. Refer to your client’s configuration documentation.

### 3. Discover tools and fund credits

Reload the client, discover the available MCP tools, and use `ping` to confirm authenticated connectivity. Use `purchase_credits` to select a prepaid package: the supported `amount_cents` values are 500, 2000, 5000 and 10000; provide a unique `request_id` for a new purchase. Complete hosted Checkout and wait for confirmed funding before requesting fixes.

Use `query_fixes` with a sanitized `query`, a unique `request_key`, and, if useful, `ecosystem` and `max_results`. The current input schema is available via `tools/list`.

## Pricing & Rate Limits

**$0.10 USD per successful retrieval** — one credit, with up to 10 matching results per retrieval.

| Prepaid credits | Price (USD) |
| ---: | ---: |
| 50 | $5 |
| 200 | $20 |
| 500 | $50 |
| 1,000 | $100 |

- One-time prepaid purchases; no subscription, free retrieval credits or trial.
- No charge for a retrieval that returns no results.
- Identical successful retrieval retries using the same `request_key` and inputs less than 120 seconds after the original retrieval do not incur another credit charge. A successful retrieval after the retry window may be charged again.
- Purchased credits do not expire while the service operates.
- Applicable taxes may be added at Checkout.
- Refund policy: no discretionary or partial refunds are offered; required refunds are handled in accordance with applicable law and payment-provider obligations.
- Use a unique `request_key` for each new retrieval and reuse it only for identical retries. Respect rate-limit responses and avoid repeated retries until errors or insufficient credits are resolved.
- Review retrieval status and credits charged before making another request.

## Support & Ownership

**Privacy Policy:** [LoopPitstop Privacy Policy](./PRIVACY.md)

**Terms of Service:** [LoopPitstop Terms of Service](./TERMS.md)

**Support:** [hello@looppitstop.com](mailto:hello@looppitstop.com)

**Official MCP Registry:** [LoopPitstop registry record](https://registry.modelcontextprotocol.io/v0.1/servers/com.looppitstop%2Flooppitstop/versions/latest)

LoopPitstop is a hosted, proprietary MCP service. This public repository provides connection instructions and product documentation only; it does not contain server source code, private infrastructure, or the premium patch library.

---

Copyright © 2026 LoopPitstop. All rights reserved.
