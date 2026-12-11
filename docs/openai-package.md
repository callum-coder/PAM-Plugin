# Packaging for ChatGPT (OpenAI)

Claude reads this repository directly. ChatGPT takes an uploaded ZIP instead, and that ZIP needs one extra file that is deliberately **not** kept in this repository: a root `mcp.json` that tells OpenAI where the PAM server is and that sign-in is by OAuth.

To build the ZIP for OpenAI:

1. Copy the repository root (`plugin.json`, `skills/`, `assets/`, `README.md`, `LICENSE`).
2. Add a file named `mcp.json` at the root with exactly this content:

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

3. Zip the folder and upload it at platform.openai.com → Plugins → PAM → "Create draft from ZIP".

The root `plugin.json` is OpenAI's manifest (agent-plugins format): its version, test cases and release notes are what OpenAI reviews. Claude ignores it and reads `.claude-plugin/plugin.json`.

Why the file is not here: the Claude directory refuses a repository that holds an MCP server list declaring OAuth unless the publisher is a Verified organisation. Claude's own connection is declared in `.mcp.json`, and sign-in is handled by the PAM connector itself.
