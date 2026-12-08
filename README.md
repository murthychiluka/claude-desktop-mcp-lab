# MCP Server Setup and Integration – Claude Desktop

## 1. Overview

Today, I successfully configured and tested both **Local MCP** and **Remote MCP** servers using Claude Desktop.

The objective was to understand how MCP (Model Context Protocol) connects Claude with external tools, services, and data sources.

### Technologies Used

- Claude Desktop
- Docker Desktop
- GitHub
- GitHub MCP Server
- DeepWiki Remote MCP Server
- Model Context Protocol (MCP)

---

## 2. Local MCP Server – GitHub Integration

### Objective
Connect Claude Desktop to my personal GitHub account using a locally running GitHub MCP server.

### Configuration Details

| Component | Configuration |
|---|---|
| MCP Server | GitHub MCP Server |
| Execution | Local |
| Runtime | Docker Desktop |
| Command | `docker` |
| Authentication | GitHub Personal Access Token |
| Server Image | `ghcr.io/github/github-mcp-server` |

### Configuration Process

1. Installed Docker Desktop.
2. Downloaded and configured Claude Desktop.
3. Opened Claude Desktop Settings → Developer → Edit Config.
4. Updated `claude_desktop_config.json`.
5. Configured the GitHub MCP server using Docker.
6. Passed the GitHub Personal Access Token through an environment variable.
7. Restarted Claude Desktop.
8. Verified the GitHub MCP server status.

### Configuration Example

The following is a simplified example. The actual token must be stored securely.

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

### Verification

- GitHub MCP server displayed as Running.
- Docker successfully started the MCP container.
- Claude could access GitHub tools.
- Verified that the intended personal GitHub account was connected.

**Result:** Local GitHub MCP integration successfully configured and tested.

---

## 3. Remote MCP Server – DeepWiki Integration

### Objective

Connect Claude Desktop to a publicly hosted Remote MCP server without running the server locally through Docker.

### Remote Server Details

| Component | Details |
|---|---|
| MCP Server | DeepWiki |
| Connection Type | Remote MCP |
| Server URL | `https://mcp.deepwiki.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | As configured by the server |
| Repository Used for Testing | `facebook/react` |

### Configuration Process

1. Opened Claude Desktop.
2. Navigated to the Plugins section.
3. Selected the Connectors filter.
4. Clicked the Add option.
5. Added DeepWiki as a custom connector.
6. Entered the DeepWiki remote MCP endpoint.
7. Completed the connection setup.
8. Verified that DeepWiki appeared under Active connectors.
9. Opened a new Claude conversation.
10. Enabled DeepWiki for the conversation.

### Remote MCP Architecture

```text
       Claude Desktop
             |
             |
       Remote MCP
        Connector
             |
             |
       Internet / HTTPS
             |
             |
     DeepWiki MCP Server
             |
             |
      GitHub Repository
        facebook/react
             |
             |
       Tool Responses
             |
             |
       Claude Desktop
```

---

## 4. Remote MCP Tool Discovery and Testing

After enabling DeepWiki in the Claude conversation, Claude successfully discovered and executed the remote MCP tools.

### Tools Identified

| Tool Name | Purpose |
|---|---|
| `read_wiki_structure` | Retrieves repository documentation structure |
| `read_wiki_contents` | Retrieves repository documentation content |
| `ask_wiki_question` | Answers questions about a repository |

### Test 1: Retrieve Documentation Structure

**Repository:** `facebook/react`

Prompt used:

```text
Use the DeepWiki remote MCP server to inspect
the public GitHub repository facebook/react.

1. Retrieve the repository documentation structure.
2. List the available documentation topics.
3. Explain the main architecture of React.

Please use the DeepWiki MCP tools to retrieve
the information. Do not modify anything.
```

**Result:**

- DeepWiki tool discovery was successful.
- `read_wiki_structure` was discovered.
- The tool was successfully executed.
- Repository documentation structure was returned.

### Test 2: Ask Questions About the Repository

Prompt used:

```text
Using the DeepWiki remote MCP server, call
the ask_wiki_question tool for facebook/react.

Question: Explain how React Fiber works internally
and how it manages component updates.

Use the actual DeepWiki tool results.
Do not modify the repository.
```

**Result:**

- Remote MCP tool execution was successful.
- Claude retrieved repository-specific information.
- DeepWiki returned an explanation of React Fiber.

**Overall Result:** Remote DeepWiki MCP integration successfully connected and tested.

---

## 5. Troubleshooting and Important Learnings

During the configuration process, I encountered a few issues.

### Issue 1: GitHub Account Selection

The remote GitHub connector initially selected a different GitHub account.

**Resolution:**
- Checked the GitHub authorization process.
- Selected the intended personal GitHub account.
- Kept the local GitHub MCP configuration unchanged.

### Issue 2: Remote MCP Tools Not Appearing

DeepWiki was visible under Active connectors, but its tools were initially unavailable in the conversation.

**Resolution:**

1. Opened a new Claude conversation.
2. Clicked the Plus (+) menu.
3. Opened the Plugins/Connectors section.
4. Enabled DeepWiki for the current conversation.
5. Retested tool discovery.

**Outcome:** The `read_wiki_structure` tool appeared and executed successfully.

### Important Learning

Adding a remote connector and enabling it in a conversation are separate steps.

A connector appearing under Active does not by itself confirm that its tools have been loaded into the current conversation.

---

## 6. Local MCP vs Remote MCP

| Feature | Local MCP | Remote MCP |
|---|---|---|
| Execution | Local computer | Remote server |
| Connection | Docker in our setup | HTTPS |
| Server hosting | Local machine | Remote infrastructure |
| Authentication | Personal Access Token | Server-supported authentication |
| Docker requirement | Required for our setup | Not required on the client |
| Internet | Required for external services | Required |
| Example | GitHub MCP | DeepWiki MCP |

---

## 7. Final Implementation Status

| Integration | Status |
|---|---|
| Docker Desktop | Working |
| Claude Desktop | Working |
| Local GitHub MCP | Successfully tested |
| GitHub Account Authentication | Intended account connected |
| DeepWiki Remote MCP | Successfully tested |
| Remote Tool Discovery | Successful |
| Remote Tool Execution | Successful |

---

## 8. Key Takeaways

1. Learned how to configure a local MCP server using Docker.
2. Understood how Claude Desktop communicates with local MCP servers.
3. Learned how to configure a remote MCP connector using an HTTPS endpoint.
4. Understood the difference between local and remote MCP architecture.
5. Learned how to enable connectors for individual Claude conversations.
6. Successfully discovered and executed remote MCP tools.
7. Tested repository documentation retrieval and question answering using DeepWiki.

---

## 9. Future Scope

The next steps for learning and experimentation:

- Explore additional public Remote MCP servers.
- Connect other services using MCP.
- Understand MCP authentication methods such as OAuth.
- Build a custom MCP server.
- Explore deploying custom MCP servers using remote hosting.
- Integrate multiple MCP servers into Claude Desktop.
- Experiment with MCP tools, resources, and prompts.

---

**Project Status: Local and Remote MCP Integration Successfully Completed**

**Environment:** Windows + Claude Desktop + Docker Desktop

**Date:** 08 December 2026
