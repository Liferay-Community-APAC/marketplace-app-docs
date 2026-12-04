---
title: Liferay Legacy MCP
nav_order: 1
footer_note: Liferay Legacy MCP is available under Liferay's dual license, LGPL-2.1-or-later or the Liferay DXP EULA. Copyright &copy; 2026 Liferay, Inc. A Liferay Community APAC app for experimental use, not supported by Liferay, and not meant for production.
description: Liferay Legacy MCP connects AI assistants to Liferay DXP 7.4 U1–U92 and 2024.Q1 to 2026.Q4, with the same tools and safeguards on every release.
---

# Liferay Legacy MCP
{: .no_toc }

An MCP server for Liferay DXP releases that don't have one: 7.4 U1–U92 and 2024.Q1 to 2025.Q4, and 2026.Q1 and 2026.Q2, where Liferay's own MCP server is a beta behind a feature flag. From 1.5.0, it also supports 2026.Q3 and 2026.Q4. AI assistants, such as desktop chat apps, IDEs and coding agents like Claude Code, can then find, read and change your Liferay's content in plain language, with Liferay's own permissions, and with a preview a person confirms before anything changes.

![Claude Code asked for the three most recently modified articles in a site, answering with a table of titles and modified dates read from Liferay.](assets/images/claude-code-search.png){: .screenshot }

{: .warning }
**A community app, for experimental use.** Liferay Legacy MCP is shared by Liferay Community APAC. It isn't a Liferay product: Liferay doesn't support it, and it comes as is, with no warranty and no support commitment. Use it to explore and evaluate on a test or development copy of your Liferay, not in production. AI assistants can misread a request, so start with writes off, and check every preview before you confirm it. Running it still requires a Liferay DXP Enterprise Subscription.

<div class="doc-cards">
  <a class="card doc" href="getting-started.html"><strong>Getting Started</strong><span>What the server does, and the shortest way to try it with a desktop AI assistant.</span></a>
  <a class="card doc" href="installing/"><strong>Installing</strong><span>The service user, the OAuth connection, and the server for one person, or for services and people over HTTPS.</span></a>
  <a class="card doc" href="using/"><strong>Using the Server</strong><span>What to ask, how writes are previewed and confirmed, and the page inspection tools.</span></a>
  <a class="card doc" href="reference/"><strong>Reference</strong><span>Tools, settings, compatibility, and known issues.</span></a>
</div>

## Highlights

- **For releases without Liferay's MCP server.** 7.4 U1–U92 and 2024.Q1 to 2025.Q4 have none, and on 2026.Q1 and 2026.Q2 Liferay's own is a beta behind a feature flag. This server brings AI to all of them without changing Liferay, and says so if Liferay's own MCP server is on, since their tools overlap.
- **Runs outside Liferay.** The server is a separate container that uses Liferay's public Headless and JSON web service APIs. Nothing is installed into Liferay's code, so a Liferay update doesn't need a new server version unless an API it uses changes, and tools whose APIs a release doesn't have show as unavailable.
- **Only configuration in Liferay.** The OAuth 2 client extension creates an OAuth application and adds no code to Liferay, so it isn't tied to a Liferay version.
- **Content tools.** Search, read, create and update web content, documents, blogs, categories and tags, navigation menus, knowledge base articles and translations, and run review workflows.
- **Every API, when you need it.** Generic tools reach all of Liferay's Headless REST APIs and its JSON web services, so the AI assistant isn't limited to the dedicated tools.
- **Safe writes.** Writes are off by default. When turned on, every change is shown as a preview, and runs only after it's confirmed. Deletes, batches and permission changes need their own setting. Every attempt is written to an audit log.
- **Least privilege.** The server acts as one service user, through an OAuth 2 application whose scopes limit what it can reach. Liferay enforces both.
- **Page inspection.** See a page's headings, links, missing image descriptions and errors, and take screenshots, as a guest or as a view-only user.

## See It in Action

Before anything changes, the AI assistant shows a preview of the change, and only makes it once you confirm:

![Claude Code asked to create a draft article: it shows the article's title, summary and body as a preview, notes that nothing has been created yet, and asks before creating it.](assets/images/claude-code-write-preview.png){: .screenshot }

In the Claude desktop app, the server's tools show under its name, and you choose which ones Claude may use without asking:

![Claude desktop app settings for the liferay-legacy server: its read-only tools, such as Search web content, List pages and List documents, each set to need approval.](assets/images/claude-desktop-tool-permissions.png){: .screenshot }

## Supported Versions

| Liferay Legacy MCP | Liferay DXP |
| --- | --- |
| 1.5.0 (not yet released) | 2024.Q1 to 2026.Q4, tested on the latest update of each quarter. |
| 1.5.0 (not yet released) | 7.4 U1–U92: U92 tested, with OAuth 2 or a password; U1 to U91 with a [password connection](reference/compatibility.html#74-update-releases-before-u92) instead of OAuth 2. |
| 1.4.0 | 2024.Q1 to 2026.Q2, tested on the latest update of each quarter. |
| 1.4.0 | 7.4 U1–U92: U92 tested, with OAuth 2 or a password; U1 to U91 with a [password connection](reference/compatibility.html#74-update-releases-before-u92) instead of OAuth 2. |
| 1.2.0 | 2024.Q1 to 2026.Q2, tested on the latest update of each quarter. |
| 1.2.0 | 7.4 U1–U92: U92 tested, with OAuth 2 or a password; U1 to U91 with a [password connection](reference/compatibility.html#74-update-releases-before-u92) instead of OAuth 2. |
| 1.1.0 | 2024.Q1 to 2025.Q4, tested on the latest update of each quarter. |
| 1.1.0 | 7.4 U1–U92: U92 tested, with OAuth 2 or a password; U1 to U91 with a [password connection](reference/compatibility.html#74-update-releases-before-u92) instead of OAuth 2. |

{: .important }
**A Liferay DXP Enterprise Subscription is required,** even though Liferay Legacy MCP is a community app for experimental use that Liferay doesn't support. It works only with Liferay DXP: by default, the server refuses to start unless the Liferay it connects to is Liferay DXP.

The server is a container image, `ghcr.io/liferay-community-apac/liferay-legacy-mcp`, for `linux/amd64` and `linux/arm64`. To install it, follow [Installing](installing/).

