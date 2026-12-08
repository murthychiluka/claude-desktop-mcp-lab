# GitHub MCP Server – Local Setup with Claude Desktop

## 1. Overview

This document explains how I configured and tested a locally running GitHub MCP server with Claude Desktop using Docker Desktop.

The objective was to connect Claude Desktop with my personal GitHub account and access GitHub repository information through MCP tools.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Claude Desktop | MCP client |
| Docker Desktop | Runs the local MCP server |
| GitHub MCP Server | Provides GitHub tools |
| GitHub Personal Access Token | Authentication |
| Windows | Local development environment |

## 3. Architecture

```text
       Claude Desktop
             |
             |
          MCP Client
             |
             |
       Docker Desktop
             |
             |
      GitHub MCP Server
             |
             |
        GitHub API
             |
             |
      Personal GitHub
          Account
```

## 4. Prerequisites

- Windows computer
- Claude Desktop installed
- Docker Desktop installed and running
- Personal GitHub account
- GitHub Personal Access Token with the required permissions

## 5. Configuration

### Step 1: Install Docker Desktop

Install Docker Desktop and ensure that the Docker engine is running.

### Step 2: Configure Claude Desktop

Open:

**Claude Desktop → Settings → Developer → Edit Config**

Update the `claude_desktop_config.json` file.

### Step 3: Add GitHub MCP Server

Example configuration:

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_TOKEN"
      }
    }
  }
}
```

**Security:** Replace the placeholder with your token locally. Never upload the actual token or credentials to GitHub.

### Step 4: Restart Claude Desktop

1. Save the configuration file.
2. Completely quit Claude Desktop.
3. Restart Claude Desktop.
4. Navigate to the local MCP server settings.
5. Verify that GitHub displays the Running status.

## 6. Verification

The GitHub MCP server successfully started through Docker.

The following items were verified:

- Docker successfully started the GitHub MCP container.
- GitHub MCP server showed Running status.
- Claude Desktop loaded the GitHub integration.
- The intended personal GitHub account was connected.
- GitHub tools were available for testing.

## 7. Test Prompts

### Test 1: Repository Listing

```text
Use the GitHub MCP server to list my repositories.

Show repository names and visibility.
Do not create, edit, or delete anything.
```

### Test 2: Repository Information

```text
Use the GitHub MCP server to inspect one of my repositories.

Show its description, default branch and repository details.

Only read information. Do not modify anything.
```

## 8. Troubleshooting

| Issue | Resolution |
|---|---|
| MCP server not appearing | Check Claude Desktop configuration |
| Docker not running | Start Docker Desktop |
| Server not starting | Check Docker logs |
| GitHub authentication failure | Verify the token and its permissions |
| Tools not appearing | Restart Claude Desktop and check tool availability |

## 9. Final Result

**Status: Successfully configured and tested.**

The local GitHub MCP server was successfully connected to Claude Desktop through Docker and authenticated with my intended personal GitHub account.

## 10. Key Learnings

1. Understanding local MCP server architecture.
2. Configuring MCP servers using JSON.
3. Running MCP servers through Docker.
4. Connecting Claude Desktop with GitHub.
5. Understanding Personal Access Token authentication.
6. Checking server status and troubleshooting MCP connections.

---

**Environment:** Windows + Docker Desktop + Claude Desktop

## Screenshots

### Docker MCP Server Running
![GitHub MCP Running](screenshots/docker-mcp-running.png)

### GitHub MCP Configuration
![GitHub MCP Configuration](screenshots/github-mcp-configuration.png)

**Implementation Date:** 08 December 2026
