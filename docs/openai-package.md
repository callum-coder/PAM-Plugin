# Packaging for ChatGPT (OpenAI)

Claude reads the `main` branch of this repository directly. ChatGPT takes an uploaded ZIP instead, and that ZIP needs files that are deliberately **not** kept on `main`:

- `plugin.json` at the root: OpenAI's manifest (agent-plugins format) with the version, review test cases and release notes.
- `mcp.json` at the root: tells OpenAI where the PAM server is and that sign-in is by OAuth.
- `assets/`: the icon and logo images.

The complete ChatGPT package is the tag **`v1.0.2`**, and the ZIP attached to the v1.0.2 release on GitHub is exactly what was uploaded to OpenAI.

To publish a new ChatGPT version:

1. Start a branch from the latest ChatGPT package tag.
2. Bring across the current `skills/` and `README.md` from `main`, and update the version, test cases and release notes in the root `plugin.json`.
3. Tag it, zip the folder, and upload it at platform.openai.com → Plugins → PAM → "Upload new version".
4. Do not merge that branch into `main`.

For reference, the `mcp.json` in the package is:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "pam": {
      "type": "streamable-http",
      "url": "https://app.propertyaimanager.com/mcp",
      "extensions": {
        "com.openai": {
          "auth": { "type": "oauth" }
        }
      }
    }
  }
}
```

Why these files are not on `main`: unless the publisher is a Verified organisation, the Claude directory refuses a repository that holds an MCP server list declaring OAuth, and refuses image files it cannot check. Claude needs neither: its connection is declared in `.mcp.json`, sign-in is handled by the PAM connector, and the listing icon is uploaded on the directory's own listing page.
