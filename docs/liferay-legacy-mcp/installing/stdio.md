---
title: Other AI Assistants
parent: Installing
nav_order: 9
---

# Other AI Assistants
{: .no_toc }

Desktop AI assistants and IDEs start an MCP server themselves, on the person's computer, and talk to it over its standard input and output (stdio). Each person runs their own copy of the server, on their computer. For Claude, see [With Claude Code](claude-code.html) and [With the Claude Desktop App](claude-desktop.html); for [GitHub Copilot](copilot.html) and [Codex](codex.html), see their pages.

{: .important }
You need Docker on the person's computer, and a copy of the server's credentials there, as in the page for where your Liferay runs ([Tomcat](tomcat.html), [Docker](docker.html), [PaaS](paas.html)), readable only by them.

1. TOC
{:toc}

## Step 1: Add the Server to the AI Assistant

Most desktop AI assistants and IDEs read an `mcpServers` setting in this format. Add the server to it, with your Liferay's address, the routes folder, and the site to work in by default:

```json
{
  "mcpServers": {
    "liferay-legacy": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-v", "/path/to/routes:/run/liferay-routes:ro",
        "-v", "liferay-mcp-data:/data",
        "-e", "LIFERAY_URL=https://liferay.example.com",
        "-e", "LIFERAY_ROUTES_CLIENT_EXTENSION=/run/liferay-routes/liferay-mcp-oauth",
        "-e", "LIFERAY_DEFAULT_SITE=my-site",
        "ghcr.io/liferay-community-apac/liferay-legacy-mcp:1.4.0-slim"
      ]
    }
  }
}
```

- `/path/to/routes` is the folder that holds the `liferay-mcp-oauth` folder.
- For the page inspection tools, use the `1.4.0-full` image.
- `liferay-legacy` is the server's name in the assistant. To connect more than one Liferay, add one server for each, named after it, such as `liferay-legacy-prod` and `liferay-legacy-test`.
- No password goes in this setting: the server reads the OAuth credentials from the routes folder when it starts.

## Step 2: Restart the AI Assistant

Quit and start the AI assistant again, so it starts the server. Then ask:

> What Liferay server are you connected to?

The assistant calls `get_server_info`, which names your Liferay's release, the connection, the write mode, and which tools your Liferay supports.

## Step 3: Turn On Writes (Optional)

Writes are off until you add this line to the `args`, before the image name:

```json
"-e", "MCP_WRITE_MODE=confirm",
```

Every write is then shown to the person as a preview, and runs only once they confirm it. If the AI assistant can ask Yes or No itself (MCP elicitation), from 1.5.0 the server asks there, so the AI can't confirm for them. See [Writes and Previews](../using/writes.html).

## Step 4: Sign In as Yourself (Optional)

From 1.5.0, the server can call Liferay as the person using it, instead of as the service user: Liferay applies their own permissions, and names them on what they change. They sign in once, in their browser, on Liferay's own page.

1. In *Control Panel* → *Security* → *OAuth 2 Administration*, add an application:

    | Field | Value |
    | --- | --- |
    | Name | `Liferay MCP desktop` |
    | Callback URIs | `http://127.0.0.1:47821/callback` |
    | Client Authentication Method | None |
    | Client Profile | Native Application |
    | Allowed Authorization Types | PKCE Extended Authorization Code and Refresh Token only |
    | Trusted Application | Off |

1. On its **Scopes** tab, select: `Liferay.Headless.Delivery.everything`, `Liferay.Headless.Admin.Content.everything`, `Liferay.Headless.Admin.Taxonomy.everything`, `Liferay.Headless.Admin.Workflow.everything`, `Liferay.Headless.Batch.Engine.everything`, `Liferay.Headless.Form.everything`, `Liferay.Headless.Admin.User.everything.read`, `Liferay.Data.Engine.REST.everything.read`, `Liferay.Object.Admin.REST.everything.read` and `liferay-json-web-services.everything.read`.
1. Decide who may sign in: create a regular role, for example **MCP Desktop User**. On the application's **Permissions**, give that role **View** and **Create Token**, and assign the role to the people who may use it.
1. In the `args`, replace the routes folder's `-v` and `-e LIFERAY_ROUTES_CLIENT_EXTENSION` lines with these, before the image name. The application has no secret: PKCE ties each sign-in to the server that asked for it.

    ```json
    "-p", "127.0.0.1:47821:47821",
    "-e", "LIFERAY_DESKTOP_SIGN_IN_CLIENT_ID=<the application's client ID>",
    "-e", "LIFERAY_DESKTOP_SIGN_IN_LISTEN=0.0.0.0",
    "-e", "LIFERAY_DESKTOP_SIGN_IN_STORE_FILE=/data/desktop-sign-in.json",
    ```

    The store file keeps the sign-in across restarts. Without it, the person signs in each time the assistant starts the server.

Until the person has signed in, every tool answers with a link to Liferay's sign-in page, which the assistant passes on. `get_server_info` then names them as `liferayUser`, and the audit log records their changes under their email address. See [Settings](../reference/settings.html#sign-in-on-a-persons-computer).

## Related Information

- [With Claude Code](claude-code.html)
- [What to Ask](../using/what-to-ask.html)
- [Settings](../reference/settings.html)
- [Checking the Installation](checking.html)
