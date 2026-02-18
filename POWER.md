---
name: "boretto-figma-mcp-bridge"
displayName: "Boretto Figma MCP Bridge"
description: "Bridge Figma designs to AI tools without API rate limits using a WebSocket plugin connection. Stream live Figma document data directly from the Figma plugin to bypass the 6 requests/month limit for free accounts."
keywords: ["figma", "design", "plugin", "ui", "components", "bridge", "websocket"]
author: "LuigiElleBalotta"
---

# Boretto Figma MCP Bridge

## Overview

The Figma MCP Bridge solves a critical problem for Figma free users: API rate limits. While Figma's free tier only allows 6 API requests per month, this bridge bypasses those limits entirely by streaming live Figma document data directly from a Figma plugin to your AI tools via WebSocket.

This power documents the figma-mcp-bridge MCP server from gethopp, which consists of two components working together:
- A Figma plugin that runs inside your Figma files
- An MCP server that connects to the plugin via WebSocket and exposes Figma operations to AI tools

The bridge uses a leader-follower architecture to handle multiple AI tool instances, ensuring only one WebSocket connection is active while allowing multiple tools to access Figma data simultaneously.

## Onboarding

### Prerequisites

- Node.js installed on your system
- Figma desktop app or browser access
- An AI tool that supports MCP (Cursor, Windsurf, Claude Desktop, Kiro, etc.)
- A Figma account (free tier works perfectly)

### Installation

#### Step 1: Add the MCP Server

Add the following configuration to your AI tool's MCP settings:

```json
{
  "figma-bridge": {
    "command": "npx",
    "args": ["-y", "@gethopp/figma-mcp-bridge"]
  }
}
```

No additional installation required - npx will download and run the server automatically.

#### Step 2: Install the Figma Plugin

1. Visit the [latest release page](https://github.com/gethopp/figma-mcp-bridge/releases/latest)
2. Download the plugin files
3. In Figma, go to: **Plugins > Development > Import plugin from manifest**
4. Select the `manifest.json` file from the downloaded `plugin/` folder
5. The plugin is now installed in your Figma account

### Verification

1. Open any Figma file
2. Run the Figma MCP Bridge plugin (Plugins > Development > Figma MCP Bridge)
3. The plugin should show "Connected" status
4. In your AI tool, the MCP server should be active and ready

## Common Workflows

### Workflow 1: Extract Design Information from Figma

**Goal:** Get design data from a Figma file to generate code or analyze components

**Steps:**

1. Open your Figma file in Figma (desktop or browser)
2. Run the Figma MCP Bridge plugin:
   - Go to **Plugins > Development > Figma MCP Bridge**
   - The plugin will connect to the MCP server automatically
3. In your AI tool (e.g., Kiro, Cursor), prompt the AI to access Figma data:
   - "Get the design specifications for the button component"
   - "Extract all text styles from this Figma file"
   - "Show me the layout structure of the current page"
4. The AI will use the MCP tools to communicate with the Figma plugin
5. The plugin streams the requested data back through the WebSocket connection

**Example Prompt:**
```
"Analyze the button components in my Figma file and generate React components with matching styles"
```

**Common Errors:**

- **Error: "Plugin not connected"**
  - Cause: Figma plugin is not running
  - Solution: Open your Figma file and start the plugin (Plugins > Development > Figma MCP Bridge)

- **Error: "WebSocket connection failed"**
  - Cause: MCP server not running or port conflict
  - Solution: Restart your AI tool to restart the MCP server, or check if port 1994 is available

### Workflow 2: Generate UI Components from Figma Designs

**Goal:** Convert Figma designs into code components automatically

**Steps:**

1. Ensure the Figma plugin is running in your target Figma file
2. Select the frame or component you want to convert in Figma
3. In your AI tool, prompt with specific instructions:
   - "Generate a React component from the selected Figma frame"
   - "Create CSS styles matching this Figma component"
   - "Build a Vue component based on this design"
4. The AI will extract design properties (colors, spacing, typography, layout)
5. Code is generated matching your Figma design specifications

**Example Prompt:**
```
"Create a TypeScript React component for the 'Hero Section' frame in my Figma file, including all styles and responsive behavior"
```

### Workflow 3: Working with Multiple AI Tools Simultaneously

**Goal:** Use Figma data across multiple AI tool instances (e.g., Cursor + Claude Desktop)

**Steps:**

1. Configure the MCP server in multiple AI tools using the same configuration
2. Start the Figma plugin in your Figma file
3. The first AI tool to connect becomes the "leader" (handles WebSocket)
4. Additional AI tools become "followers" (proxy requests through the leader)
5. All tools can access Figma data simultaneously
6. If the leader disconnects, a follower automatically takes over

**How it works:**
- Leader: Maintains WebSocket connection on port 1994
- Followers: Send HTTP requests to leader's `/rpc` endpoint
- Automatic failover if leader crashes or disconnects

**Common Errors:**

- **Error: "Leader election timeout"**
  - Cause: Multiple servers trying to become leader simultaneously
  - Solution: Wait a few seconds and retry - election will resolve automatically

## Troubleshooting

### MCP Server Connection Issues

**Problem:** MCP server won't start or connect

**Symptoms:**
- Error: "Connection refused"
- Server not responding
- Tools list shows no Figma tools

**Solutions:**

1. Verify Node.js is installed:
   ```bash
   node --version
   ```
   Should show v16 or higher

2. Check if port 1994 is available:
   ```bash
   # Windows
   netstat -ano | findstr :1994
   
   # macOS/Linux
   lsof -i :1994
   ```
   If port is in use, kill the process or restart your system

3. Manually test the server:
   ```bash
   npx -y @gethopp/figma-mcp-bridge
   ```
   Should start without errors

4. Restart your AI tool completely

### Figma Plugin Issues

**Problem:** Plugin won't connect to MCP server

**Symptoms:**
- Plugin shows "Disconnected" status
- Plugin UI appears but doesn't respond
- No data flows to AI tool

**Solutions:**

1. Verify the MCP server is running:
   - Check your AI tool's MCP server status
   - Look for "figma-bridge" in the active servers list

2. Restart the plugin:
   - Close the plugin in Figma
   - Wait 5 seconds
   - Reopen: Plugins > Development > Figma MCP Bridge

3. Check WebSocket connection:
   - Plugin connects to `ws://localhost:1994/ws`
   - Ensure no firewall is blocking localhost connections

4. Try a different Figma file:
   - Some files may have permissions issues
   - Create a new test file and try again

### Plugin Installation Issues

**Problem:** Can't import plugin into Figma

**Symptoms:**
- "Invalid manifest" error
- Plugin doesn't appear in development plugins
- Import fails silently

**Solutions:**

1. Verify you downloaded the complete plugin folder:
   - Must contain `manifest.json`
   - Must contain all plugin files

2. Check Figma version:
   - Update Figma to the latest version
   - Desktop app recommended over browser for development plugins

3. Import process:
   - Plugins > Development > Import plugin from manifest
   - Select the `manifest.json` file (not the folder)
   - Grant necessary permissions when prompted

4. Alternative: Use Figma desktop app instead of browser

### Tool Execution Errors

**Error:** "Request timeout"

**Cause:** Figma plugin is slow to respond or disconnected

**Solution:**
1. Check plugin status in Figma (should show "Connected")
2. Verify Figma file is open and active
3. Try a simpler request first to test connection
4. Restart both plugin and MCP server

**Error:** "No active Figma file"

**Cause:** Plugin is running but no file is open or selected

**Solution:**
1. Open a Figma file
2. Ensure the file is the active tab
3. Restart the plugin in that file

**Error:** "Permission denied"

**Cause:** Figma file has restricted access or plugin lacks permissions

**Solution:**
1. Verify you have edit access to the Figma file
2. Check if file is in a restricted team workspace
3. Try with a personal file first
4. Reinstall the plugin and grant all requested permissions

## Best Practices

- **Keep the plugin running**: The Figma plugin must be active in your Figma file for the bridge to work
- **One file at a time**: Run the plugin in the specific Figma file you're working with
- **Use specific prompts**: Reference exact frame names, component names, or layers for better results
- **Test connection first**: Before complex operations, test with a simple request like "list all frames"
- **Monitor plugin status**: Check the plugin UI periodically to ensure it's still connected
- **Restart on errors**: If you encounter persistent errors, restart both the plugin and your AI tool
- **Use desktop Figma**: The desktop app is more reliable than the browser version for plugin development

## Architecture

### Components

**Figma Plugin (TypeScript/React):**
- Runs inside Figma files
- Connects to MCP server via WebSocket
- Streams live document data
- Executes operations on Figma documents

**MCP Server (TypeScript/Node.js):**
- Handles WebSocket connections from plugin
- Exposes MCP tools to AI applications
- Manages leader-follower architecture
- Routes requests between AI tools and plugin

### Leader-Follower Architecture

```
┌─────────────────────┐
│   Figma Plugin      │
│   (WebSocket)       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Leader MCP Server  │◄──── HTTP /rpc ────┐
│  (Port 1994)        │                    │
└─────────────────────┘                    │
           ▲                               │
           │                               │
      MCP Protocol                    ┌────┴─────┐
           │                          │ Follower │
           │                          │  Server  │
    ┌──────┴───────┐                  └──────────┘
    │   AI Tool 1  │                       ▲
    └──────────────┘                       │
                                      MCP Protocol
                                           │
                                    ┌──────┴───────┐
                                    │   AI Tool 2  │
                                    └──────────────┘
```

**Why this architecture?**
- Only one WebSocket connection allowed to Figma plugin
- Multiple AI tools can work simultaneously
- Automatic failover if leader crashes
- Efficient resource usage

## Configuration

### Standard Configuration (Recommended)

```json
{
  "figma-bridge": {
    "command": "npx",
    "args": ["-y", "@gethopp/figma-mcp-bridge"]
  }
}
```

This configuration:
- Uses npx to run the latest version automatically
- No manual installation required
- Works across all platforms (Windows, macOS, Linux)
- Automatically updates to latest version

### Local Development Configuration

For contributing to the project or testing local changes:

```json
{
  "figma-bridge": {
    "command": "node",
    "args": ["/absolute/path/to/figma-mcp-bridge/server/dist/index.js"]
  }
}
```

**Setup for local development:**

1. Clone the repository:
   ```bash
   git clone git@github.com:gethopp/figma-mcp-bridge.git
   cd figma-mcp-bridge
   ```

2. Build the server:
   ```bash
   cd server
   npm install
   npm run build
   ```

3. Build the plugin:
   ```bash
   cd ../plugin
   bun install
   bun run build
   ```

4. Update your MCP configuration with the absolute path to `server/dist/index.js`

### Environment Variables

No environment variables required - the server works out of the box.

**Optional configuration:**
- Default WebSocket port: 1994
- Default HTTP port: 1994
- To change ports, you would need to modify the source code

## Additional Resources

- **GitHub Repository**: https://github.com/gethopp/figma-mcp-bridge
- **Latest Releases**: https://github.com/gethopp/figma-mcp-bridge/releases
- **Demo Video**: Available on the GitHub repository
- **Report Issues**: https://github.com/gethopp/figma-mcp-bridge/issues

---

**Package:** `@gethopp/figma-mcp-bridge`  
**MCP Server:** figma-bridge  
**WebSocket Port:** 1994
