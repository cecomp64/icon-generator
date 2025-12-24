# Icon Generator Skill

A Claude Code skill for generating emojis and icons using the nano banana MCP server.

## Features

- Generates square icons (500x500 pixels by default)
- Transparent backgrounds
- No shadows
- PNG format output
- Customizable size via `--size` parameter

## Prerequisites

You must have the nano banana MCP server installed and configured.

## Setup

### 1. Configure the MCP Server

Create or update your `.mcp.json` file in the project root:

```json
{
  "mcpServers": {
    "nano-banana": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@nanobanana/mcp-server"]
    }
  }
}
```

**Note**: Adjust the `command` and `args` based on the actual nano banana MCP server installation method. Common alternatives:

```json
{
  "mcpServers": {
    "nano-banana": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/nano-banana-mcp/index.js"]
    }
  }
}
```

Or if it's a Python-based server:

```json
{
  "mcpServers": {
    "nano-banana": {
      "type": "stdio",
      "command": "python",
      "args": ["/path/to/nano_banana_mcp/server.py"]
    }
  }
}
```

### 2. Set Permissions (Optional)

If you want to allow the MCP server tools without prompting, add them to `.claude/settings.local.json`:

```json
{
  "permissions": {
    "allow": [
      "mcp__nano-banana__*",
      "Write(path:*.png)",
      "Bash(command:echo*)"
    ]
  },
  "enableAllProjectMcpServers": true
}
```

### 3. Test the Setup

Start Claude Code and run:

```
/icon-generator a test icon
```

If the nano banana MCP server is properly configured, it should generate an icon and save it as a PNG file.

## Usage Examples

### Basic Usage
```
/icon-generator a smiling cat
```
Generates a 500x500 pixel cat emoji icon with transparent background.

### Custom Size
```
/icon-generator --size 1024x1024 a rocket ship
```
Generates a 1024x1024 pixel rocket icon.

### Multiple Variations
```
/icon-generator a coffee cup emoji
/icon-generator --size 256x256 a lightning bolt
/icon-generator a gradient heart icon
```

## Troubleshooting

### MCP Server Not Found
If you get an error that the nano banana MCP server is not available:
1. Verify the server is installed
2. Check your `.mcp.json` configuration
3. Restart Claude Code to reload MCP servers
4. Run `claude-code --list-mcp-servers` to see available servers

### Image Not Saving
- Check file write permissions in the current directory
- Verify the `Write` tool is allowed in your permissions settings
- Check the console for error messages

### Unexpected Image Format
- Ensure you're using the latest version of the nano banana MCP server
- Check the MCP server documentation for supported parameters
- The skill may need adjustment based on the actual MCP server API

## Customization

You can modify [SKILL.md](SKILL.md) to:
- Change default dimensions
- Add additional image parameters
- Support different output formats
- Add automatic image optimization
- Include multiple size variants in one command

## MCP Server Documentation

For nano banana MCP server specific documentation, refer to:
- Official repository: [Link if available]
- Installation guide: [Link if available]
- API documentation: [Link if available]
