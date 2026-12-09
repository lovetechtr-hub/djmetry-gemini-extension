# DJMetry extension for Gemini CLI

Connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to the official DJMetry MCP server, so you can ask Gemini about electronic DJs: rankings, weekly movers, artist stats, upcoming concerts, new releases and booking info.

## Install

```bash
gemini extensions install https://github.com/lovetechtr-hub/djmetry-gemini-extension
```

Then start `gemini` and ask, for example:

- "Who are the top 10 techno DJs on DJMetry?"
- "Compare Charlotte de Witte and Amelie Lens."
- "Which DJs from the DJMetry ranking play in Berlin this month?"
- "How do I book Peggy Gou?"

## What it does

The extension registers one remote MCP server, `https://mcp.djmetry.com/mcp` (Streamable HTTP). It is read-only, needs no account or API key and returns public data only. Links in the answers point to [djmetry.com](https://djmetry.com).

Privacy: [djmetry.com/privacy#mcp](https://djmetry.com/privacy#mcp)

## Use without the extension

Add the server to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "djmetry": { "httpUrl": "https://mcp.djmetry.com/mcp" }
  }
}
```

## License

MIT
