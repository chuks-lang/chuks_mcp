# chuks_mcp

An MCP (Model Context Protocol) server builder for Chuks — build production-ready MCP servers that compile to single native binaries.

No Python virtualenv. No Node.js runtime. Just one binary, deployed anywhere.

## Installation

```bash
chuks add @chuks/mcp
```

## Quick Start

```chuks
import { McpServer, Param } from "pkg/@chuks/mcp"

var server = new McpServer("my-server")

server.tool("greet", "Say hello", {
    "name": Param.string("Person to greet")
}, function(params: any): any {
    return "Hello, " + params["name"] + "!"
})

server.listen(3000)
```

Build and run:

```bash
chuks build main.chuks
./build/main.chuks.bin
# [mcp] Server 'my-server' v1.0.0 listening on port 3000
# [mcp] MCP endpoint: http://localhost:3000/mcp
```

## Features

- **Tool registration** with JSON Schema parameter definitions
- **Resource registration** — static URIs and URI templates
- **Prompt registration** with typed arguments
- **Streamable HTTP transport** (MCP 2025-03-26 spec)
- **Session management** with automatic lifecycle
- **Capabilities negotiation** — only advertises what you register
- **JSON-RPC 2.0** protocol handling
- **Mount on existing server** or run standalone

## API

### McpServer

```chuks
var server = new McpServer("name")
var server = new McpServer("name", { "version": "2.0.0", "instructions": "You are a helpful assistant." })
```

Options:

- `version` — server version reported to clients (default: `"1.0.0"`)
- `instructions` — system prompt sent during initialization

### Tools

Register tools that AI models can call:

```chuks
// Minimal — just name and handler
server.tool("ping", function(params: any): any {
    return "pong"
})

// With description
server.tool("ping", "Health check endpoint", function(params: any): any {
    return "pong"
})

// With description and parameter schemas
server.tool("getUser", "Look up a user", {
    "userId": Param.string("The user ID"),
    "includeEmail": Param.boolean("Include email in response")
}, function(params: any): any {
    return db.findUser(params["userId"])
})
```

#### Async tools

Tools whose handler does I/O (HTTP, database, any `Task`-returning operation) are
async. The built-in HTTP transport (`listen` / `mount`) awaits handlers
automatically, so async tools work over the wire with no extra ceremony:

```chuks
server.tool("getWeather", "Current weather", { "city": Param.string("City") },
    async function(params: any): Task<any> {
        return await fetchWeather(params["city"])
    })
```

If you drive the server directly (custom transport or tests), use `handleAsync`,
which awaits handlers, instead of the synchronous `handle`:

```chuks
var response = await server.handleAsync(jsonRpcRequest)   // awaits async tools
var response = server.handle(jsonRpcRequest)              // sync-only tools
```

#### Bulk registration with `addTools`

`addTools` registers many tools at once from a list of configs shaped as
`{ name, description, params, fn }`. That is exactly what a connector's
`asTool()` (or a list of `tool.create` configs) produces, so a whole set of typed
operations becomes MCP tools in one chainable call:

```chuks
import { connectors } from "pkg/@chuks/connector"

// A connector's typed operations, served as an MCP server:
new McpServer("github")
    .addTools(connectors.github(token).asTool())
    .listen(3000)
```

Write the operations once and use them both as in-process agent tools and as an
MCP server for external clients.

### Resources

Register static resources that clients can read:

```chuks
// Static resource
server.resource("config://app", "App Config", function(): any {
    return json.stringify(getConfig())
})

// With description
server.resource("schema://db", "Database Schema", "The full database schema",
    function(): any { return getSchema() })
```

### Resource Templates

Register URI templates with variables:

```chuks
server.resourceTemplate("users://{userId}/profile", "User Profile",
    function(params: any): any {
        return getUserProfile(params["userId"])
    })
```

### Prompts

Register prompt templates:

```chuks
// Simple — returns a string (auto-wrapped as user message)
server.prompt("summarize", "Summarize a topic", [
    { "name": "topic", "required": true, "description": "Topic to summarize" }
], function(params: any): any {
    return "Please summarize: " + params["topic"]
})

// Advanced — return full messages array
server.prompt("review", "Code review", [
    { "name": "code", "required": true, "description": "Code to review" }
], function(params: any): any {
    return [
        { "role": "user", "content": { "type": "text", "text": "Review this code:\n" + params["code"] } }
    ]
})
```

### Param Helpers

Convenience class for building JSON Schema parameter definitions:

```chuks
Param.string("description")              // { "type": "string", ... }
Param.int("description")                 // { "type": "integer", ... }
Param.number("description")              // { "type": "number", ... }
Param.boolean("description")             // { "type": "boolean", ... }
Param.array("description")               // { "type": "array", ... }
Param.array("description", itemSchema)   // with items constraint
Param.object("description")              // { "type": "object", ... }
Param.object("description", properties)  // with nested properties
Param.enum("description", ["a", "b"])    // string enum
```

### Transport

```chuks
// Standalone server
server.listen(3000)
server.listen(3000, "/api/mcp")  // custom path

// Mount on existing HTTP server
server.mount(app)
server.mount(app, "/api/mcp")
```

### Factory Functions

```chuks
// Class method
import { mcp } from "pkg/@chuks/mcp"
var server = mcp.createServer("my-server")

// Module function
import { createMcpServer } from "pkg/@chuks/mcp"
var server = createMcpServer("my-server", { "version": "2.0.0" })
```

## Protocol

Implements the [Model Context Protocol](https://modelcontextprotocol.io) (MCP 2025-03-26) with Streamable HTTP transport:

- **POST /mcp** — JSON-RPC 2.0 requests (`initialize`, `tools/list`, `tools/call`, etc.)
- **GET /mcp** — SSE stream for server-to-client notifications
- **DELETE /mcp** — Session termination

Sessions are created on `initialize` and tracked via the `Mcp-Session-Id` header.

## Full Example

```chuks
import { McpServer, Param } from "pkg/@chuks/mcp"

var server = new McpServer("company-data", {
    "version": "1.0.0",
    "instructions": "You are a helpful data assistant."
})

// Tools
server.tool("getCustomer", "Look up customer by ID", {
    "customerId": Param.string("Customer ID"),
    "fields": Param.array("Fields to include", Param.string("Field name"))
}, function(params: any): any {
    return { "id": params["customerId"], "name": "Alice", "email": "alice@example.com" }
})

// Resources
server.resource("schema://main", "Database Schema",
    function(): any { return "CREATE TABLE customers (id TEXT, name TEXT, email TEXT)" })

// Prompts
server.prompt("analyze", "Analyze customer data", [
    { "name": "metric", "required": true, "description": "Metric to analyze" }
], function(params: any): any {
    return "Analyze the following metric: " + params["metric"]
})

server.listen(3000)
```

## License

MIT
