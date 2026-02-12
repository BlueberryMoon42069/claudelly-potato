# Claudelly Potato - Windows MCP Setup

## Project Overview

This is a Claude Code project configured with Windows Model Context Protocol (MCP) support to enable Claude AI to interact with Windows system features and utilities.

## Windows MCP Configuration

### What is Windows MCP?

Windows MCP is a Model Context Protocol implementation that allows Claude to:
- Execute Windows commands and PowerShell scripts
- Query Windows system information
- Manage Windows services and processes
- Access Windows Registry safely
- Work with Windows file system features
- Interact with Windows Task Scheduler

### MCP Server Setup

The Windows MCP server needs to be configured in your Claude Code environment. Add the following to your Claude Code MCP configuration:

```json
{
  "mcpServers": {
    "windows": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-windows"],
      "disabled": false
    }
  }
}
```

### Installation

To set up Windows MCP on your development machine:

1. **Prerequisites**
   - Claude Code CLI installed
   - Node.js 18+ installed
   - Windows 10 or later (or Windows Server 2019+)

2. **Install Windows MCP Package**
   ```bash
   npm install -g @modelcontextprotocol/server-windows
   ```

3. **Configure in Claude Code**
   - Open Claude Code settings
   - Navigate to MCP servers configuration
   - Add the Windows MCP server configuration
   - Restart Claude Code

4. **Verify Installation**
   ```bash
   claude mcp list
   ```
   You should see the Windows MCP server listed as available.

## Development Guidelines

### File Structure

```
claudelly-potato/
├── CLAUDE.md              # This file - Claude Code configuration
├── LICENSE                # Project license
└── .git/                  # Git repository
```

### Working with Claude Code

- Claude Code will use this CLAUDE.md file to understand project configuration
- Windows MCP tools will be available in chat sessions once configured
- Use `/help` for Claude Code documentation
- Report issues at https://github.com/anthropics/claude-code/issues

## Windows MCP Features

Once set up, you can use Windows MCP to:

- **System Information**: Query OS version, hardware specs, installed software
- **PowerShell Execution**: Run PowerShell scripts safely
- **Process Management**: List, start, stop processes
- **File Operations**: Advanced file system operations specific to Windows
- **Registry Access**: Safe read-only Registry queries
- **Service Management**: View and manage Windows services

## Testing

To test Windows MCP is working:

```bash
claude chat
# Then ask: "What version of Windows is running on this system?"
```

## Notes

- Windows MCP tools execute with safety restrictions to prevent harmful operations
- All operations are logged for security and debugging purposes
- Some operations may require administrator privileges
- Consult the Windows MCP documentation for complete API reference

## References

- [Claude Code Documentation](https://claude.ai/code)
- [Model Context Protocol](https://modelcontextprotocol.io)
- [Windows MCP GitHub Repository](https://github.com/anthropics/mcp-server-windows)
