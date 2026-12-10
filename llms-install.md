# Installing the Whalyom MCP server (for AI agents such as Cline)

These steps install `whalyom-core`, Whalyom's local MCP server. It runs on the user's machine over stdio, needs no API key, and exposes 23 tools for Whalyom workspaces: workspace and task management, policy-checked growth actions, ad budget caps and the license status.

## Requirements

- Node.js 20 or later (`node --version`)
- git

## Steps

1. Clone the repository into a folder the user chooses, for example their MCP servers folder:

   ```bash
   git clone https://github.com/gilebehnam/whalyom.git
   cd whalyom
   ```

2. Install the two runtime dependencies (`@modelcontextprotocol/sdk` and `zod`):

   ```bash
   npm ci --omit=dev
   ```

3. Add the server to the MCP settings file (for Cline: `cline_mcp_settings.json`). Replace `/ABSOLUTE/PATH/TO/whalyom` with the full path of the cloned folder. On Windows use forward slashes or escaped backslashes.

   ```json
   {
     "mcpServers": {
       "whalyom-core": {
         "command": "node",
         "args": ["/ABSOLUTE/PATH/TO/whalyom/tools/mcp/whalyom-core.mjs"],
         "env": {
           "WHALYOM_HOME": "/ABSOLUTE/PATH/TO/whalyom"
         },
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

   `WHALYOM_HOME` must point at the cloned folder (it holds the workspaces, rules and knowledge base the tools read).

4. Restart the MCP servers, then check the install by calling `workspace_list`. It returns the workspaces in the folder (a fresh clone has the sample workspace).

## Notes for the agent

- Leave `autoApprove` empty, so the user approves each tool call.
- `growth_execute` previews by default (`dry_run: true`). It only acts with `dry_run: false`, only on actions that are approved (by the user, or by an auto-approve rule the user set), and only through connectors the user configured; kill switches and spend caps still apply. A fresh clone has no connectors configured, so it reaches no other service.
- To update later: `git pull` in the folder, then `npm ci --omit=dev` again.

More: [README](README.md) · [whalyom.com/open-source](https://whalyom.com/open-source) · Whalyom is made by [Whalya](https://github.com/whalya-studio).
