# Boretto Figma MCP Bridge Power

A Kiro Power that wraps the [figma-mcp-bridge](https://github.com/gethopp/figma-mcp-bridge) MCP server, enabling AI tools to access Figma designs without hitting API rate limits.

## What This Power Does

This power bridges Figma designs to AI tools by streaming live Figma document data directly from a Figma plugin via WebSocket. It bypasses Figma's restrictive API limits (6 requests/month for free accounts) by using a plugin-based approach instead of the REST API.

**Key Features:**
- Access Figma designs without API rate limits
- Stream live document data from Figma to AI tools
- Extract design specifications and generate code
- Support for multiple AI tool instances simultaneously
- Leader-follower architecture for efficient resource usage

## Installation

### 1. Install the Power in Kiro

**Option A: From Local Directory**
1. Open Kiro Powers panel (Command Palette > "Open Kiro Powers")
2. Click "Add Custom Power"
3. Select "Local Directory"
4. Enter the path to this directory
5. Click "Add"

**Option B: From GitHub Repository** (if published)
1. Open Kiro Powers panel
2. Click "Add Custom Power"
3. Select "Git Repository"
4. Enter the repository URL
5. Click "Add"

### 2. Install the Figma Plugin

1. Download the plugin from the [latest release page](https://github.com/gethopp/figma-mcp-bridge/releases/latest)
2. In Figma: **Plugins > Development > Import plugin from manifest**
3. Select the `manifest.json` file from the downloaded `plugin/` folder

### 3. Start Using

1. Open a Figma file
2. Run the plugin: **Plugins > Development > Figma MCP Bridge**
3. In Kiro, start prompting with Figma-related tasks

## Quick Start Example

```
# In Kiro, after the plugin is running in Figma:

"Extract the button component styles from my Figma file and create a React component"

"Analyze the color palette used in this design"

"Generate CSS for the hero section frame"
```

## Requirements

- Node.js (v16 or higher)
- Figma account (free tier works)
- Figma desktop app or browser access
- Kiro or another MCP-compatible AI tool

## How It Works

1. **Figma Plugin**: Runs inside your Figma files and connects to the MCP server via WebSocket
2. **MCP Server**: Exposes Figma operations as MCP tools that AI can use
3. **Leader-Follower Architecture**: Allows multiple AI tools to access Figma data simultaneously

```
Figma Plugin (WebSocket) → Leader MCP Server → AI Tool
                              ↑
                              └─ Follower Servers → Other AI Tools
```

## Common Use Cases

- **Design-to-Code**: Generate React, Vue, or other components from Figma designs
- **Style Extraction**: Extract colors, typography, spacing, and other design tokens
- **Component Analysis**: Analyze design systems and component structures
- **Layout Generation**: Create responsive layouts matching Figma designs
- **Design Documentation**: Auto-generate documentation from Figma files

## Troubleshooting

**Plugin won't connect?**
- Ensure the MCP server is running in Kiro
- Check that port 1994 is available
- Restart both the plugin and Kiro

**No Figma tools available?**
- Verify the power is installed and activated
- Check MCP server status in Kiro
- Restart Kiro to reload MCP servers

**For more detailed troubleshooting**, activate the power in Kiro and read the full documentation.

## Configuration

The power uses this MCP configuration:

```json
{
  "figma-bridge": {
    "command": "npx",
    "args": ["-y", "@gethopp/figma-mcp-bridge"]
  }
}
```

No additional configuration or API keys required!

## Resources

- **Original MCP Server**: https://github.com/gethopp/figma-mcp-bridge
- **Plugin Releases**: https://github.com/gethopp/figma-mcp-bridge/releases
- **Report Issues**: https://github.com/gethopp/figma-mcp-bridge/issues

## Author

Created by LuigiElleBalotta

## License

This power documentation follows the same license as the underlying figma-mcp-bridge project. See the [original repository](https://github.com/gethopp/figma-mcp-bridge) for details.
