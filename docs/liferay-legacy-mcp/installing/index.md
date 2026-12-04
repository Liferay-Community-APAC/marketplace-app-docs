---
title: Installing
nav_order: 3
---

# Installing
{: .no_toc }

These pages set up Liferay Legacy MCP 1.4.0 against an existing Liferay DXP: first the Liferay side, then the server for the people or agents who will use it.

{: .warning }
Liferay Legacy MCP is a community app for experimental use, not supported by Liferay. Install it on a test or development copy of your Liferay, not in production.

1. TOC
{:toc}

## Before You Begin

Check that you have:

- **A Liferay DXP Enterprise Subscription,** for Liferay DXP 7.4 U1–U92, or 2024.Q1 to 2026.Q2 (2026.Q4 from 1.5.0). Liferay Legacy MCP is experimental and not supported by Liferay, but it runs only with Liferay DXP. See [Compatibility](../reference/compatibility.html) for which connection each release supports.
- **An administrator account** on that Liferay, to create a user, roles and an OAuth 2 application.
- **Docker,** or another way to run containers, where the server will run: the person's computer, or a server next to Liferay.
- **A test or development copy** of your Liferay. Don't install it in production.

## What You'll Install

| Piece | Where | What It Is |
| --- | --- | --- |
| A service user and two roles | Liferay | The Liferay user the server acts as, with least privilege. |
| An OAuth 2 client extension | Liferay | [`liferay-mcp-oauth.zip`](../assets/downloads/liferay-mcp-oauth.zip): the server's connection to Liferay, an OAuth 2 application limited to the scopes the tools need. |
| The server | A container | `ghcr.io/liferay-community-apac/liferay-legacy-mcp`, in two variants (below). |
| A sign-in application (optional) | Liferay | Only for people who sign in over HTTPS. |

### The Images

| Tag | Size | What It Includes |
| --- | --- | --- |
| `1.4.0-slim` | about 350 MB | Every tool except the page inspection tools, which show as unavailable. |
| `1.4.0-full` | about 1.2 GB | Also `inspect_page` and `take_screenshot`, with a headless Chromium. |

Both run on `linux/amd64` and `linux/arm64`, as a non-root user, write only to `/data`, and contain no credentials. The package is public:

```bash
docker pull ghcr.io/liferay-community-apac/liferay-legacy-mcp:1.4.0-slim
```

Each release also moves the tags `1-slim` and `1-full` to itself, so they always point at the newest 1.x release. To get new releases automatically, use them as in [Updating Automatically](upgrading-and-removing.html#updating-automatically).

To pin an exact build, use its digest:

| Tag | Digest |
| --- | --- |
| `1.4.0-slim` | `sha256:4c871ed886d64fa4195e085bd8ec30cfda4a2ffa12a6772d42f2f6aefc93f935` |
| `1.4.0-full` | `sha256:c878f24e4e3b744ad5a6e73b6e96d8b149a731dacff2abdc4477ca1a3557953c` |

## Steps

Steps 1 and 2 set up Liferay, and end with a **routes folder**: the server's OAuth 2 credentials, which step 3 asks for. Do them one of two ways; the result is the same.

<div class="doc-cards">
  <a class="card doc" href="quick-setup.html"><strong>Quick Setup (one command)</strong><span>Liferay Self-Hosted, Tomcat or Docker: the image's <code>setup</code> command does steps 1 and 2 as an administrator, and checks the connection. On Liferay PaaS, it does all but the client extension.</span></a>
  <a class="card doc" href="#1-create-the-service-user"><strong>Step by Step</strong><span>Any platform, Liferay PaaS included: create each piece yourself, and see what each one is.</span></a>
</div>

You can switch at any time: `setup` finds what you created by hand, and the pages below explain what `setup` creates.

### 1. Create the Service User

Follow [Creating the Service User](liferay-setup.html), on every platform. ([Quick Setup](quick-setup.html) does this for you.)

### 2. Connect Liferay, Where It Runs

Deploy the OAuth 2 connection, and get its credentials for the server. ([Quick Setup](quick-setup.html) does this for you on Liferay Self-Hosted; on Liferay PaaS, [Quick Setup on PaaS](paas.html#quick-setup-on-paas) writes the credentials.)

<div class="doc-cards">
  <a class="card doc" href="tomcat.html"><strong>Liferay Self-Hosted (Tomcat)</strong><span>Copy the client extension zip into Liferay, and run the server on the Liferay machine or people's computers.</span></a>
  <a class="card doc" href="docker.html"><strong>Liferay Self-Hosted (Docker)</strong><span>Copy the zip into Liferay's container, and run the server in a container that shares Liferay's network.</span></a>
  <a class="card doc" href="paas.html"><strong>Liferay PaaS</strong><span>Add the client extension to your PaaS project, and copy its credentials for the server.</span></a>
</div>

### 3. Connect the AI Assistant

{: .tip }
The [Command Builder](command-builder.html) gives you the exact command or settings for your Liferay and your AI assistant, ready to copy.

<div class="doc-cards">
  <a class="card doc" href="claude-code.html"><strong>With Claude Code</strong><span>Add the server with one <code>claude mcp add</code> command, in a terminal.</span></a>
  <a class="card doc" href="claude-desktop.html"><strong>With the Claude Desktop App</strong><span>Use the server in the desktop app's chats and its Code tab.</span></a>
  <a class="card doc" href="copilot.html"><strong>With GitHub Copilot</strong><span>Use the server in Visual Studio Code and the Copilot CLI, from one settings file.</span></a>
  <a class="card doc" href="codex.html"><strong>With Codex</strong><span>Add the server with one <code>codex mcp add</code> command, for the Codex CLI and IDE extension.</span></a>
  <a class="card doc" href="stdio.html"><strong>Other AI Assistants</strong><span>Desktop AI assistants and IDEs that read an <code>mcpServers</code> setting.</span></a>
  <a class="card doc" href="http.html"><strong>For Services and People</strong><span>One shared server over HTTPS, with API keys for services and Liferay sign-in for people.</span></a>
</div>

Then follow [Checking the Installation](checking.html).

## Related Information

- [Getting Started](../getting-started.html)
- [Upgrading and Removing](upgrading-and-removing.html)
