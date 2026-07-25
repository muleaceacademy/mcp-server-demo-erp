# MCP Server Demo — ERP Integration

A MuleSoft implementation of a **Model Context Protocol (MCP) Server** that exposes SAP ERP capabilities as AI-consumable tools. This project demonstrates how to build an MCP server using the **MuleSoft MCP Connector**, enabling AI agents and LLM-powered applications to interact with backend SAP ERP systems via natural language.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Exposed MCP Tools](#exposed-mcp-tools)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [MCP Connection Modes](#mcp-connection-modes)
- [Deployment](#deployment)
- [License](#license)

---

## Overview

This project showcases a **MuleSoft Mule 4 application** acting as an MCP-compliant server, exposing SAP ERP business operations as structured AI tools. AI agents (e.g., Claude, Agentforce, custom LLM clients) can connect to this server over SSE or Streamable HTTP and invoke ERP actions using natural language intents.

### Key Features

- 🤖 **MCP-compliant server** — exposes ERP operations as MCP Tools consumable by AI agents
- 🔄 **Dual transport support** — supports both **SSE (Server-Sent Events)** and **Streamable HTTP** connection modes
- 🏭 **SAP ERP Integration** — integrates with SAP ECC for inventory checks and order/delivery management
- 🔗 **CORS enabled** — supports cross-origin requests out of the box for web-based AI clients
- ⚙️ **Configuration-driven** — all endpoints and ports externalized via `config.properties`
- 🧩 **DataWeave transformations** — uses DataWeave 2.0 for clean request/response mapping
- 🧪 **MUnit tests** — test scaffolding included in `src/test/munit/`

---

## Architecture

```
AI Agent / LLM Client
(Claude, Agentforce, Custom Agent)
        │
        │  MCP Protocol
        │  ├── SSE  (GET /sse)
        │  └── Streamable HTTP (POST /mcp)
        ▼
┌──────────────────────────────────────────────┐
│          MuleSoft MCP Server                 │
│          (mcp-server-demo-erp v1.0.0)        │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │  MCP Tool Listeners                    │  │
│  │  ┌─────────────────────────────────┐   │  │
│  │  │  get_inventory                  │   │  │
│  │  │  submit_order                   │   │  │
│  │  │  submit_delivery                │   │  │
│  │  └─────────────────────────────────┘   │  │
│  └────────────────────────────────────────┘  │
│                  │                           │
│  ┌───────────────▼───────────────────────┐   │
│  │  Sub-Flows + DataWeave Transforms     │   │
│  └───────────────────────────────────────┘   │
│                  │                           │
│  ┌───────────────▼───────────────────────┐   │
│  │  HTTP Connector → SAP ECC APIs        │   │
│  └───────────────────────────────────────┘   │
└──────────────────────────────────────────────┘
        │
        ▼
   SAP ECC Backend
   ├── Inventory API  (MMBE - Material Stock Overview)
   └── Sales Order API (SD - Create Sales Order + Delivery)
```

This follows MuleSoft's **API-led connectivity** pattern:
- **System Layer**: HTTP connector to SAP ECC REST APIs
- **Process Layer**: DataWeave transformations and business logic in sub-flows
- **Experience Layer**: MCP Connector exposing ERP capabilities as AI tools

---

## Exposed MCP Tools

The server exposes **3 MCP tools** available to AI agents:

### 1. `get_inventory`
Check inventory/stock availability for a material in SAP.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `materialNo` | string | ✅ | SAP material number (e.g., `MULETEST0`) |

**Trigger intents**: `Stock overview`, `product availability`, `Inventory`, `available stock`

---

### 2. `submit_order`
Create a Sales Order in SAP ECC for a material.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `MATERIAL` | string | ✅ | SAP material number |
| `TARGET_QTY` | string | ❌ | Order quantity (defaults to `1`) |

**Default order values**: Sales Org `3000`, Distribution Channel `10`, Plant `3000`, Customer `0000000007`

**Trigger intents**: `Create Sales Order`, `Order Submission`, `submit an order`, `create an order`

---

### 3. `submit_delivery`
Create an Outbound Delivery for an existing Sales Order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ORDER_NO` | string | ✅ | Sales Order number (from `submit_order` result) |

**Trigger intents**: `Create Delivery`, `Outbound Delivery`, `Picking and packaging`, `create delivery for order number`

---

## Prerequisites

| Requirement | Version |
|-------------|---------|
| Java JDK | 17 |
| Mule Runtime | 4.9.4+ |
| Anypoint Studio | 7.x (optional, for IDE development) |
| Maven | 3.8+ |
| Anypoint Platform Account | Required for deployment |

> **Note:** Mule runtime minimum version is `4.9.0` as specified in `mule-artifact.json`.

---

## Project Structure

```
mcp-server-demo-erp/
├── src/
│   ├── main/
│   │   ├── mule/
│   │   │   └── mcp-server-demo-erp.xml       # Main Mule flow definitions
│   │   ├── resources/
│   │   │   ├── config.properties.example     # Example configuration file
│   │   │   ├── application-types.xml         # Application type definitions
│   │   │   └── log4j2.xml                    # Logging configuration
│   └── test/
│       ├── munit/                            # MUnit test suites
│       └── resources/
│           └── log4j2-test.xml               # Test logging configuration
├── exchange-docs/
│   └── home.md                               # Anypoint Exchange documentation
├── mule-artifact.json                        # Mule artifact metadata
├── pom.xml                                   # Maven project descriptor
└── README.md                                 # This file
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/muleaceacademy/mcp-server-demo-erp.git
cd mcp-server-demo-erp
```

### 2. Configure properties

Copy the example config file and update with your SAP ECC endpoint URLs:

```bash
cp src/main/resources/config.properties.example src/main/resources/config.properties
```

Edit `config.properties`:

```properties
# HTTP Server port
http.port=8081

# SAP ECC API endpoints
sap.inventory=https://<your-sap-inventory-api>/mmbe
sap.order=https://<your-sap-order-api>/api/order
```

### 3. Build the project

```bash
mvn clean package
```

### 4. Run locally

```bash
mvn mule:run
```

The MCP server will start on `http://localhost:8081`.

---

## Configuration

| Property | Default | Description |
|----------|---------|-------------|
| `http.port` | `8081` | HTTP listener port |
| `sap.inventory` | _(required)_ | SAP ECC inventory check API URL |
| `sap.order` | _(required)_ | SAP ECC sales order creation API URL |

> ⚠️ **Never commit `config.properties` with real credentials or URLs.** Only `config.properties.example` is tracked in version control.

---

## Running the Application

Once running, the MCP server is accessible at:

| Transport | URL |
|-----------|-----|
| SSE (Server-Sent Events) | `http://localhost:8081/sse` |
| Streamable HTTP | `http://localhost:8081/mcp` |

### Connecting from an MCP Client

Configure your AI agent or MCP client to connect to either endpoint:

**Claude Desktop / Cursor (SSE):**
```json
{
  "mcpServers": {
    "mcp-mule-erp": {
      "url": "http://localhost:8081/sse"
    }
  }
}
```

**Streamable HTTP clients:**
```json
{
  "mcpServers": {
    "mule-mcp-server": {
      "url": "http://localhost:8081/mcp"
    }
  }
}
```

---

## MCP Connection Modes

This application supports two MCP transport modes:

| Mode | Config Name | Transport | Best For |
|------|-------------|-----------|----------|
| SSE | `MCP_Server_SSE` | Server-Sent Events | Legacy MCP clients (Claude Desktop, etc.) |
| Streamable HTTP | `MCP_Server_Streamable` | HTTP streaming | Modern MCP clients, Agentforce |

Both modes expose the same 3 tools (`get_inventory`, `submit_order`, `submit_delivery`).

---

## Deployment

### Deploy to CloudHub 2.0

```bash
mvn clean deploy -DmuleDeploy \
  -Danypoint.username=<username> \
  -Danypoint.password=<password> \
  -DenvironmentName=<environment>
```

Or deploy via Anypoint Studio or the [Anypoint Platform Runtime Manager](https://anypoint.mulesoft.com).

### Key Dependencies

| Connector | Version |
|-----------|---------|
| `mule-http-connector` | 1.10.3 |
| `mule-sockets-connector` | 1.2.5 |
| `mule-mcp-connector` | 1.0.0 |

---

## License

This project is licensed for demonstration and educational purposes. For production use, ensure compliance with your organization's licensing agreements for MuleSoft Anypoint Platform and SAP ECC.

---

## Resources

- [MuleSoft MCP Connector Documentation](https://docs.mulesoft.com/general/)
- [Model Context Protocol Specification](https://modelcontextprotocol.io)
- [Anypoint Studio Download](https://www.mulesoft.com/platform/studio)
- [MuleSoft Anypoint Platform](https://anypoint.mulesoft.com)

---

*Built with ❤️ using MuleSoft Anypoint Platform + MCP Connector*