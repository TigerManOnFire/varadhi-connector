# Varadhi connector

Use tools from apps on your own phone, with per-assistant permissions set on the phone.

Varadhi is an SDK + connector that lets AI assistants use mobile apps through MCP, with the phone
owner approving what each assistant can access. App makers add the Android or iOS SDK to their app;
the app's tools then reach any MCP client through one hosted connector. On the phone, the owner sets
what each assistant may use in each app, sensitive data stays off unless switched on, and payments,
orders and deleting ask on the phone every time. Every request is logged on the phone and access can
be revoked there.

This repository holds only the connector's public description. It contains no
source code.

## Connect

| | |
| --- | --- |
| Endpoint | `https://relay.varadhi.dev/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 with PKCE and dynamic client registration |
| Registry name | `dev.varadhi/varadhi` ([official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.varadhi/varadhi)) |

Add the endpoint as a remote MCP server (custom connector) in your assistant. When it signs in,
enter the pairing code shown in an app on your phone, or sign in with a Varadhi ID (a passkey).
Step-by-step setup for each assistant: https://varadhi.dev/connect/

### Tools

- `varadhi__status`: which apps are reachable and what this assistant may use
- `varadhi__check`: the result of a call that is waiting on the phone
- plus the tools of each app you connect (they appear as you link apps)

## For app makers

Add Varadhi to an Android or iOS app: https://varadhi.dev/docs/

## Links

- Website: https://varadhi.dev
- Pricing: https://varadhi.dev/pricing/
- Privacy: https://varadhi.dev/privacy/ · Terms: https://varadhi.dev/terms/
- Support: support@varadhi.dev · Security: security@varadhi.dev

This README is Apache-2.0. The Varadhi SDKs are licensed separately.
