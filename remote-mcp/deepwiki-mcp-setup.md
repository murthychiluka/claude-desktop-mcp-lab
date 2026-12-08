# DeepWiki Remote MCP Server – Setup with Claude Desktop

## 1. Overview

This document explains how I connected and tested the DeepWiki Remote MCP server with Claude Desktop.

Unlike a local MCP server, DeepWiki runs remotely and can be accessed through an HTTPS endpoint without running its server through Docker on my computer.

The objective was to understand Remote MCP configuration, connector activation, tool discovery and remote tool execution.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Claude Desktop | MCP client |
| DeepWiki | Remote MCP server |
| Model Context Protocol | Communication protocol |
| HTTPS | Remote server connection |
| GitHub | Public repository documentation source |

## 3. Remote MCP Server Details

| Property | Value |
|---|---|
| Server Name | DeepWiki |
| Connection Type | Remote MCP |
| Server Endpoint | `https://mcp.deepwiki.com/mcp` |
| Test Repository | `facebook/react` |
| Authentication | As configured by the server |

## 4. Architecture

```text
        Claude Desktop
              |
              |
       Remote Connector
              |
              |
         HTTPS / MCP
              |
              |
      DeepWiki MCP Server
              |
              |
     Repository Documentation
              |
              |
        facebook/react
              |
              |
        Tool Responses
              |
              |
        Claude Desktop
```

## 5. Configuration Process

### Step 1: Open Claude Plugins

1. Open Claude Desktop or Claude on the web.
2. Navigate to the Plugins section.
3. Select the Connectors filter.
4. Click the Add button.

### Step 2: Add Custom Connector

Select the custom connector option and provide the following details:

| Field | Value |
|---|---|
| Connector Name | DeepWiki |
| MCP Server URL | `https://mcp.deepwiki.com/mcp` |
| Authentication | Follow the server's supported authentication method |

Complete the connection setup.

### Step 3: Verify Connector

After adding the connector:

1. Open the Plugins section.
2. Check the Active connectors list.
3. Verify that DeepWiki appears as a Custom connector.

### Step 4: Enable DeepWiki in a Conversation

This was an important step during implementation.

1. Open a new Claude conversation.
2. Click the Plus (+) button.
3. Open the Plugins/Connectors section.
4. Find DeepWiki.
5. Enable DeepWiki for the current conversation.

**Important:** Adding a connector and enabling it in a conversation are separate steps.

## 6. Remote MCP Tools

After enabling DeepWiki, Claude successfully discovered and executed the following tools.

| Tool Name | Description |
|---|---|
| `read_wiki_structure` | Retrieves the documentation structure of a repository |
| `read_wiki_contents` | Retrieves repository documentation content |
| `ask_wiki_question` | Answers questions about a repository |

## 7. Testing and Verification

### Test 1: Retrieve Repository Documentation Structure

**Repository:** `facebook/react`

Prompt:

```text
Use the DeepWiki remote MCP server to inspect
the public GitHub repository facebook/react.

1. Retrieve the repository documentation structure.
2. List the available documentation topics.
3. Explain the main architecture of React.

Please use the DeepWiki MCP tools to retrieve
the information. Do not modify anything.
```

**Expected Tool:** `read_wiki_structure`

**Result:**

- DeepWiki integration loaded successfully.
- Claude discovered the `read_wiki_structure` tool.
- The tool was successfully executed.
- Documentation structure for `facebook/react` was returned.

### Test 2: Ask Questions About React Architecture

Prompt:

```text
Using the DeepWiki remote MCP server, call
the ask_wiki_question tool for facebook/react.

Question: Explain how React Fiber works internally
and how it manages component updates.

Use the actual DeepWiki tool results.
Do not modify the repository.
```

**Expected Tool:** `ask_wiki_question`

**Result:**

- Remote MCP tool execution was successful.
- Claude retrieved repository-specific information.
- React Fiber architecture was explained using DeepWiki results.

## 8. Troubleshooting

### Issue 1: Connector Added but Tools Not Available

**Problem:**

DeepWiki appeared under Active connectors, but its tools were initially unavailable in the conversation.

**Resolution:**

1. Started a new Claude conversation.
2. Opened the Plus (+) menu.
3. Navigated to Plugins/Connectors.
4. Enabled DeepWiki for the conversation.
5. Retested tool discovery.

**Outcome:** DeepWiki tools became available.

### Issue 2: Tool Discovery Failure

**Problem:**

Claude initially could not find the `read_wiki_structure` tool.

**Resolution:**

Enabled the DeepWiki connector in the current conversation and repeated the tool discovery test.

**Outcome:** Claude successfully discovered and executed the tool.

## 9. Final Implementation Status

| Activity | Status |
|---|---|
| DeepWiki custom connector added | Successful |
| Remote MCP endpoint configured | Successful |
| Connector enabled in conversation | Successful |
| Remote tool discovery | Successful |
| `read_wiki_structure` execution | Successful |
| `ask_wiki_question` execution | Successful |

**Overall Status: Remote MCP integration successfully configured and tested.**

## 10. Key Learnings

1. Understanding Remote MCP server architecture.
2. Connecting remote MCP servers using HTTPS endpoints.
3. Configuring custom connectors in Claude.
4. Understanding connector activation at conversation level.
5. Discovering remote MCP tools.
6. Executing remote MCP tools.
7. Retrieving repository documentation through DeepWiki.
8. Troubleshooting remote MCP tool availability.

---

**Environment:** Claude Desktop + DeepWiki Remote MCP

## Screenshots

### DeepWiki Connector Added
![DeepWiki Connector](screenshots/deepwiki-connector-added.png)

### Remote MCP Tools Loaded
![DeepWiki Tools](screenshots/deepwiki-tools-loaded.png)

### Successful Tool Execution
![DeepWiki Execution](screenshots/deepwiki-tool-execution.png)

**Implementation Date:** 08 December 2026
