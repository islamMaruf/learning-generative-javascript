# Chapter 17: Custom MCP Server

## 1. Concept Overview: Extending Claude with Superpowers

Claude Desktop is powerful out of the box—but what if you could teach it new skills? What if Claude could:
- Query your company's internal database
- Read and analyze files from your file system
- Interact with your custom APIs
- Access specialized knowledge from your documentation

This is exactly what **Model Context Protocol (MCP)** enables. MCP is an open standard created by Anthropic that lets you extend Claude (and other AI assistants) with custom tools, resources, and prompts.

Think of MCP as **building extensions for your AI assistant**—similar to how Chrome extensions add features to your browser, MCP servers add capabilities to Claude.

### The Limitations of Stock Claude

Out-of-the-box Claude has limitations:
- **No file system access**: Can't read your local files
- **No database access**: Can't query your PostgreSQL, MySQL, or MongoDB
- **No custom APIs**: Can't call your internal APIs
- **Generic knowledge**: Doesn't know your company's specific processes, data, or tools

**Example**: You ask Claude "Show me our Q4 sales data" → Claude says "I don't have access to your sales database."

**With MCP**: You ask the same question → Claude calls your custom MCP server → Server queries your database → Returns results → Claude formats and explains the data.

### What is Model Context Protocol?

MCP is a **JSON-RPC protocol** that defines how:
- **Servers** (your custom code) expose tools and resources
- **Clients** (Claude Desktop, IDEs) discover and use those tools
- **LLMs** (Claude, GPT-4) interact with external systems

The architecture looks like this:

```
Claude Desktop (Client)
    ↓
Discovers MCP Servers (via config file)
    ↓
[Server 1: Database Access]
[Server 2: File System]
[Server 3: Custom API]
    ↓
Claude can now query databases, read files, call your API
```

**Key concepts**:

1. **Tools**: Functions Claude can call (e.g., `query_database`, `read_file`, `search_docs`)
2. **Resources**: Data Claude can read (e.g., files, database tables, API endpoints)
3. **Prompts**: Pre-built prompt templates Claude can use
4. **Transport**: How client and server communicate (stdio, HTTP, WebSocket)

### Real-World MCP Servers

Several MCP servers already exist:

- **@modelcontextprotocol/server-filesystem**: Read/write local files
- **@modelcontextprotocol/server-postgres**: Query PostgreSQL databases
- **@modelcontextprotocol/server-brave-search**: Web search with Brave
- **@modelcontextprotocol/server-github**: Interact with GitHub repos
- **@modelcontextprotocol/server-slack**: Send messages, read channels

These are open-source and available on npm. You can install them, configure them in Claude Desktop, and immediately extend Claude's capabilities.

### What You'll Build

By the end of this chapter, you'll have built a custom MCP server that:

1. **Exposes custom tools** (e.g., query your CRM, search your docs, analyze logs)
2. **Provides resources** (company policies, API documentation, knowledge base)
3. **Offers prompt templates** (for common tasks like "write a sales email" or "analyze customer feedback")
4. **Integrates with Claude Desktop** (Claude can call your tools automatically)
5. **Handles errors gracefully** (validation, timeouts, fallbacks)

You'll learn:
- **MCP protocol basics**: JSON-RPC, tool schemas, resource URIs
- **Server implementation**: Building MCP servers with TypeScript
- **Tool design**: Creating useful, reliable tools
- **Security**: Validating inputs, preventing abuse
- **Debugging**: Testing and monitoring MCP servers

This is the foundation for building **AI assistants tailored to your specific needs**—whether that's automating workflows, querying internal data, or implementing custom business logic.

---

## 2. Core Theory: How MCP Works

Before building, we need to understand **how MCP servers communicate with clients and LLMs**.

### The MCP Architecture

MCP has three layers:

**1. Transport Layer** (How client and server communicate)
- **stdio**: Client spawns server as subprocess, communicates via stdin/stdout (most common for desktop apps)
- **HTTP**: Server runs as web service, client sends HTTP requests
- **WebSocket**: Persistent connection for real-time communication

**2. Protocol Layer** (JSON-RPC messages)
- **Request**: Client asks server to do something (e.g., "call this tool")
- **Response**: Server returns result or error
- **Notification**: Server sends info without expecting response

**3. Application Layer** (Tools, Resources, Prompts)
- **Tools**: Functions the LLM can call
- **Resources**: Data the LLM can read
- **Prompts**: Templates the LLM can use

### JSON-RPC Basics

MCP uses **JSON-RPC 2.0** for all communication. Every message is JSON:

**Request** (client → server):
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

**Response** (server → client):
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "query_database",
        "description": "Query the sales database",
        "inputSchema": {
          "type": "object",
          "properties": {
            "query": {"type": "string"}
          },
          "required": ["query"]
        }
      }
    ]
  }
}
```

**Key methods**:
- `initialize`: Client introduces itself, server returns capabilities
- `tools/list`: List all available tools
- `tools/call`: Execute a tool
- `resources/list`: List all available resources
- `resources/read`: Read a resource
- `prompts/list`: List all prompt templates
- `prompts/get`: Get a specific prompt

### Tool Schema: JSON Schema for Inputs

Every tool has an **input schema** (JSON Schema) that defines:
- What parameters the tool accepts
- Which parameters are required
- Parameter types and constraints

Example:

```typescript
{
  name: "send_email",
  description: "Send an email to a recipient",
  inputSchema: {
    type: "object",
    properties: {
      to: {
        type: "string",
        description: "Recipient email address",
        pattern: "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"  // Email regex
      },
      subject: {
        type: "string",
        description: "Email subject line",
        maxLength: 200
      },
      body: {
        type: "string",
        description: "Email body (plain text or HTML)",
        minLength: 1
      },
      cc: {
        type: "array",
        description: "CC recipients (optional)",
        items: { type: "string" }
      }
    },
    required: ["to", "subject", "body"]
  }
}
```

The LLM uses this schema to:
1. Understand what the tool does
2. Generate valid arguments
3. Validate inputs before calling

**Why JSON Schema?** It's a standard that LLMs understand well (trained on millions of API docs using JSON Schema).

### Resources: URIs for Data

Resources are **data sources** the LLM can read. Each resource has:
- **URI**: Unique identifier (e.g., `file:///path/to/doc.txt`, `db://sales/customers`)
- **Name**: Human-readable name
- **Description**: What the resource contains
- **MIME type**: Content type (text/plain, application/json, etc.)

Example:

```typescript
{
  uri: "company://policies/vacation",
  name: "Vacation Policy",
  description: "Company vacation and PTO policy (2024)",
  mimeType: "text/markdown"
}
```

When Claude needs this info, it calls `resources/read` with the URI:

```json
{
  "method": "resources/read",
  "params": {
    "uri": "company://policies/vacation"
  }
}
```

Server returns the content:

```json
{
  "result": {
    "contents": [
      {
        "uri": "company://policies/vacation",
        "mimeType": "text/markdown",
        "text": "# Vacation Policy\n\nEmployees receive 15 days PTO..."
      }
    ]
  }
}
```

### Prompts: Templates for Common Tasks

Prompts are **reusable templates** for common workflows. Example:

```typescript
{
  name: "analyze_sales",
  description: "Analyze sales data and generate insights",
  arguments: [
    {
      name: "time_period",
      description: "Time period to analyze (e.g., 'Q4 2024', 'last month')",
      required: true
    },
    {
      name: "metric",
      description: "Metric to focus on (revenue, units, customers)",
      required: false
    }
  ]
}
```

When user asks "Analyze Q4 sales," Claude calls `prompts/get`:

```json
{
  "method": "prompts/get",
  "params": {
    "name": "analyze_sales",
    "arguments": {
      "time_period": "Q4 2024"
    }
  }
}
```

Server returns a **filled-in prompt**:

```json
{
  "result": {
    "messages": [
      {
        "role": "user",
        "content": {
          "type": "text",
          "text": "Analyze sales data for Q4 2024. Focus on: revenue trends, top products, regional performance. Use the query_database tool to fetch data, then provide actionable insights."
        }
      }
    ]
  }
}
```

This ensures consistency—every sales analysis follows the same structure.

### How Claude Decides to Use Tools

When you chat with Claude, the LLM:
1. Reads the user's message
2. Checks available tools (from `tools/list`)
3. Decides if any tool can help
4. If yes, generates arguments for the tool (using input schema)
5. Calls the tool (client sends `tools/call` to server)
6. Receives result
7. Incorporates result into response

**Example**:

User: "Show me our top 10 customers by revenue"

Claude thinks:
- "I need customer data"
- "I have a tool called `query_database`"
- "I'll call it with query: 'SELECT customer, SUM(revenue) FROM sales GROUP BY customer ORDER BY revenue DESC LIMIT 10'"

Claude calls tool → Server queries database → Returns results → Claude formats as table and explains.

### Security and Validation

MCP servers must validate **every input** to prevent:
- **SQL injection**: User asks "Show customers'; DROP TABLE sales; --"
- **Path traversal**: User asks "Read file ../../../etc/passwd"
- **Command injection**: User passes malicious code

**Validation strategies**:

1. **Input sanitization**: Strip dangerous characters, validate formats
2. **Parameterized queries**: Use prepared statements for SQL (never string concatenation)
3. **Allowlists**: Only allow reading files from specific directories
4. **Rate limiting**: Max 100 tool calls/hour per user
5. **Audit logging**: Track all tool calls for security review

Example:

```typescript
function validateQuery(query: string): boolean {
  // Block dangerous SQL keywords
  const dangerousKeywords = ['DROP', 'DELETE', 'TRUNCATE', 'ALTER', 'CREATE'];
  const upperQuery = query.toUpperCase();
  
  for (const keyword of dangerousKeywords) {
    if (upperQuery.includes(keyword)) {
      throw new Error(`Query contains disallowed keyword: ${keyword}`);
    }
  }
  
  return true;
}
```

---

## 3. Practical Implementation: Building an MCP Server

Let's build a custom MCP server that provides company-specific tools and resources.

### Step 1: Project Setup

```bash
mkdir company-mcp-server && cd company-mcp-server
npm init -y
npm install @modelcontextprotocol/sdk zod dotenv pg
npm install -D typescript @types/node tsx
npx tsc --init
```

Update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  }
}
```

**Package.json scripts**:

```json
{
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsx src/index.ts"
  }
}
```

### Step 2: Define Server Structure

**`src/index.ts`**:

```typescript
#!/usr/bin/env node

import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListResourcesRequestSchema,
  ListToolsRequestSchema,
  ReadResourceRequestSchema,
  ListPromptsRequestSchema,
  GetPromptRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";
import dotenv from "dotenv";

dotenv.config();

// Create server
const server = new Server(
  {
    name: "company-mcp-server",
    version: "1.0.0",
  },
  {
    capabilities: {
      tools: {},      // We'll implement tools
      resources: {},  // We'll implement resources
      prompts: {},    // We'll implement prompts
    },
  }
);

// Register handlers (we'll implement these next)
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "query_crm",
        description: "Query the customer CRM database",
        inputSchema: {
          type: "object",
          properties: {
            query: {
              type: "string",
              description: "Natural language query (e.g., 'Show me top 10 customers by revenue')"
            }
          },
          required: ["query"]
        }
      },
      {
        name: "search_docs",
        description: "Search company documentation and knowledge base",
        inputSchema: {
          type: "object",
          properties: {
            query: {
              type: "string",
              description: "Search query"
            },
            category: {
              type: "string",
              enum: ["engineering", "sales", "hr", "all"],
              description: "Document category to search"
            }
          },
          required: ["query"]
        }
      },
      {
        name: "get_metrics",
        description: "Get real-time business metrics",
        inputSchema: {
          type: "object",
          properties: {
            metric: {
              type: "string",
              enum: ["revenue", "users", "signups", "churn", "mrr"],
              description: "Metric to retrieve"
            },
            timeframe: {
              type: "string",
              enum: ["today", "week", "month", "quarter", "year"],
              description: "Time period"
            }
          },
          required: ["metric", "timeframe"]
        }
      }
    ]
  };
});

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;
  
  switch (name) {
    case "query_crm":
      return await handleQueryCRM(args.query);
    case "search_docs":
      return await handleSearchDocs(args.query, args.category || "all");
    case "get_metrics":
      return await handleGetMetrics(args.metric, args.timeframe);
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
});

// Tool implementations (we'll add these next)
async function handleQueryCRM(query: string) {
  // Implementation coming
  return {
    content: [
      {
        type: "text",
        text: "CRM query results will go here"
      }
    ]
  };
}

async function handleSearchDocs(query: string, category: string) {
  return {
    content: [
      {
        type: "text",
        text: "Doc search results will go here"
      }
    ]
  };
}

async function handleGetMetrics(metric: string, timeframe: string) {
  return {
    content: [
      {
        type: "text",
        text: "Metrics will go here"
      }
    ]
  };
}

// Start server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Company MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Server error:", error);
  process.exit(1);
});
```

### Step 3: Implement CRM Query Tool

**`src/tools/crm.ts`**:

```typescript
import pg from "pg";
import OpenAI from "openai";

const { Pool } = pg;
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const pool = new Pool({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT || "5432"),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
});

const SCHEMA = `
Tables:
- customers (id, name, email, company, created_at, total_revenue)
- orders (id, customer_id, product, amount, order_date)
- support_tickets (id, customer_id, subject, status, created_at)
`;

export async function querycrm(naturalLanguageQuery: string) {
  // Convert natural language to SQL using LLM
  const sqlPrompt = `Convert this natural language query to SQL:

"${naturalLanguageQuery}"

Database schema:
${SCHEMA}

Requirements:
- Return valid PostgreSQL query
- Use SELECT only (no INSERT, UPDATE, DELETE)
- Limit results to 100 rows
- Use proper JOINs when needed

Return only the SQL query, no explanations:`;

  const response = await openai.chat.completions.create({
    model: "gpt-4o",
    messages: [
      { role: "system", content: "You are a SQL expert. Return only SQL queries." },
      { role: "user", content: sqlPrompt }
    ],
    temperature: 0.2
  });

  let sql = response.choices[0].message.content!.trim();
  
  // Extract SQL from markdown if present
  if (sql.includes('```sql')) {
    sql = sql.split('```sql')[1].split('```')[0].trim();
  } else if (sql.includes('```')) {
    sql = sql.split('```')[1].split('```')[0].trim();
  }
  
  // Validate query
  if (!validateQuery(sql)) {
    throw new Error("Query validation failed: contains dangerous keywords");
  }
  
  // Execute query
  const result = await pool.query(sql);
  
  // Format results
  if (result.rows.length === 0) {
    return {
      content: [
        {
          type: "text",
          text: "No results found for your query."
        }
      ]
    };
  }
  
  // Convert to markdown table
  const columns = Object.keys(result.rows[0]);
  const header = `| ${columns.join(' | ')} |`;
  const separator = `| ${columns.map(() => '---').join(' | ')} |`;
  const rows = result.rows.map(row => 
    `| ${columns.map(col => row[col]).join(' | ')} |`
  );
  
  const table = [header, separator, ...rows].join('\n');
  
  return {
    content: [
      {
        type: "text",
        text: `Query: \`${sql}\`\n\nResults (${result.rows.length} rows):\n\n${table}`
      }
    ]
  };
}

function validateQuery(sql: string): boolean {
  const dangerous = ['DROP', 'DELETE', 'TRUNCATE', 'ALTER', 'CREATE', 'INSERT', 'UPDATE'];
  const upperSQL = sql.toUpperCase();
  
  for (const keyword of dangerous) {
    if (upperSQL.includes(keyword)) {
      console.error(`Blocked query with keyword: ${keyword}`);
      return false;
    }
  }
  
  return true;
}
```

### Step 4: Implement Doc Search Tool

**`src/tools/docs.ts`**:

```typescript
import { Pinecone } from "@pinecone-database/pinecone";
import OpenAI from "openai";

const pinecone = new Pinecone({ apiKey: process.env.PINECONE_API_KEY! });
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const CATEGORIES = {
  engineering: "Technical docs, API references, architecture",
  sales: "Sales playbooks, pricing, competitor analysis",
  hr: "Policies, benefits, onboarding guides",
  all: "All company documentation"
};

export async function searchDocs(query: string, category: string) {
  // Generate embedding for query
  const embeddingResponse = await openai.embeddings.create({
    model: "text-embedding-3-small",
    input: query
  });
  
  const queryEmbedding = embeddingResponse.data[0].embedding;
  
  // Search Pinecone
  const index = pinecone.index("company-docs");
  const filter = category !== "all" ? { category } : undefined;
  
  const searchResults = await index.query({
    vector: queryEmbedding,
    topK: 5,
    includeMetadata: true,
    filter
  });
  
  if (searchResults.matches.length === 0) {
    return {
      content: [
        {
          type: "text",
          text: `No documents found matching "${query}" in category "${category}".`
        }
      ]
    };
  }
  
  // Format results
  const results = searchResults.matches.map((match, i) => {
    const metadata = match.metadata as any;
    return `${i + 1}. **${metadata.title}** (${metadata.category})
   ${metadata.excerpt}
   [View full doc](${metadata.url})
   Relevance: ${(match.score! * 100).toFixed(1)}%`;
  }).join('\n\n');
  
  return {
    content: [
      {
        type: "text",
        text: `Found ${searchResults.matches.length} relevant documents:\n\n${results}`
      }
    ]
  };
}
```

### Step 5: Implement Metrics Tool

**`src/tools/metrics.ts`**:

```typescript
import axios from "axios";

// Mock metrics API (replace with your actual analytics service)
const METRICS_API = process.env.METRICS_API_URL || "https://api.yourcompany.com/metrics";

export async function getMetrics(metric: string, timeframe: string) {
  try {
    const response = await axios.get(`${METRICS_API}/${metric}`, {
      params: { timeframe },
      headers: { Authorization: `Bearer ${process.env.METRICS_API_KEY}` }
    });
    
    const data = response.data;
    
    // Format response
    const current = data.current;
    const previous = data.previous;
    const change = ((current - previous) / previous * 100).toFixed(1);
    const trend = current > previous ? "📈" : "📉";
    
    return {
      content: [
        {
          type: "text",
          text: `**${metric.toUpperCase()}** (${timeframe}):
          
Current: ${formatNumber(current)}
Previous: ${formatNumber(previous)}
Change: ${trend} ${change}% ${current > previous ? 'increase' : 'decrease'}

Breakdown by day:
${formatTimeSeries(data.timeseries)}`
        }
      ]
    };
    
  } catch (error: any) {
    return {
      content: [
        {
          type: "text",
          text: `Failed to fetch ${metric}: ${error.message}`
        }
      ],
      isError: true
    };
  }
}

function formatNumber(num: number): string {
  if (num >= 1000000) return `$${(num / 1000000).toFixed(2)}M`;
  if (num >= 1000) return `$${(num / 1000).toFixed(1)}K`;
  return `$${num.toFixed(2)}`;
}

function formatTimeSeries(data: Array<{date: string, value: number}>): string {
  return data.map(d => `- ${d.date}: ${formatNumber(d.value)}`).join('\n');
}
```

### Step 6: Add Resources

Resources are read-only data sources. Add to `src/index.ts`:

```typescript
server.setRequestHandler(ListResourcesRequestSchema, async () => {
  return {
    resources: [
      {
        uri: "company://policies/vacation",
        name: "Vacation Policy",
        description: "Company vacation and PTO policy",
        mimeType: "text/markdown"
      },
      {
        uri: "company://policies/expenses",
        name: "Expense Policy",
        description: "Company expense reimbursement policy",
        mimeType: "text/markdown"
      },
      {
        uri: "company://sales/playbook",
        name: "Sales Playbook",
        description: "Sales methodology and best practices",
        mimeType: "text/markdown"
      },
      {
        uri: "company://engineering/architecture",
        name: "System Architecture",
        description: "Technical architecture and system design",
        mimeType: "text/markdown"
      }
    ]
  };
});

server.setRequestHandler(ReadResourceRequestSchema, async (request) => {
  const uri = request.params.uri;
  
  // Map URIs to file paths or database records
  const resourceMap: Record<string, string> = {
    "company://policies/vacation": "./docs/vacation_policy.md",
    "company://policies/expenses": "./docs/expense_policy.md",
    "company://sales/playbook": "./docs/sales_playbook.md",
    "company://engineering/architecture": "./docs/architecture.md"
  };
  
  const filePath = resourceMap[uri];
  
  if (!filePath) {
    throw new Error(`Resource not found: ${uri}`);
  }
  
  // Read file
  const fs = require('fs');
  const content = fs.readFileSync(filePath, 'utf-8');
  
  return {
    contents: [
      {
        uri,
        mimeType: "text/markdown",
        text: content
      }
    ]
  };
});
```

### Step 7: Add Prompt Templates

Prompts are reusable templates. Add to `src/index.ts`:

```typescript
server.setRequestHandler(ListPromptsRequestSchema, async () => {
  return {
    prompts: [
      {
        name: "analyze_customer",
        description: "Analyze a customer's account and generate insights",
        arguments: [
          {
            name: "customer_id",
            description: "Customer ID to analyze",
            required: true
          }
        ]
      },
      {
        name: "write_sales_email",
        description: "Write a personalized sales email",
        arguments: [
          {
            name: "prospect_name",
            description: "Prospect's name",
            required: true
          },
          {
            name: "company",
            description: "Prospect's company",
            required: true
          },
          {
            name: "pain_point",
            description: "Their main pain point",
            required: false
          }
        ]
      },
      {
        name: "generate_report",
        description: "Generate a business report",
        arguments: [
          {
            name: "report_type",
            description: "Type of report (sales, marketing, product)",
            required: true
          },
          {
            name: "time_period",
            description: "Time period to cover",
            required: true
          }
        ]
      }
    ]
  };
});

server.setRequestHandler(GetPromptRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;
  
  switch (name) {
    case "analyze_customer":
      return {
        messages: [
          {
            role: "user",
            content: {
              type: "text",
              text: `Analyze customer ${args?.customer_id}:

1. Use the query_crm tool to fetch their account details, orders, and support tickets
2. Calculate key metrics: total revenue, order frequency, support ticket count
3. Identify patterns: what do they buy most? Any recurring issues?
4. Provide actionable insights: upsell opportunities, churn risk, satisfaction level

Format your analysis with clear sections and specific numbers.`
            }
          }
        ]
      };
      
    case "write_sales_email":
      const painPoint = args?.pain_point 
        ? `They're struggling with: ${args.pain_point}.` 
        : "";
      
      return {
        messages: [
          {
            role: "user",
            content: {
              type: "text",
              text: `Write a personalized sales email to ${args?.prospect_name} at ${args?.company}. ${painPoint}

Requirements:
1. Use the search_docs tool to find relevant sales playbooks and case studies
2. Reference a specific pain point they might have
3. Include 1-2 relevant case studies from similar companies
4. Clear call-to-action (schedule a demo)
5. Keep it under 200 words
6. Professional but friendly tone

Write the email now:`
            }
          }
        ]
      };
      
    case "generate_report":
      return {
        messages: [
          {
            role: "user",
            content: {
              type: "text",
              text: `Generate a ${args?.report_type} report for ${args?.time_period}:

1. Use get_metrics tool to fetch relevant KPIs
2. Use query_crm tool to get detailed breakdowns
3. Create a comprehensive report with:
   - Executive summary (3-5 key highlights)
   - Detailed metrics with comparisons to previous period
   - Top performers (products, customers, regions)
   - Trends and patterns
   - Recommendations for next period

Format as markdown with clear sections and tables.`
            }
          }
        ]
      };
      
    default:
      throw new Error(`Unknown prompt: ${name}`);
  }
});
```

### Step 8: Configure Claude Desktop

Create `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%/Claude/claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "company": {
      "command": "node",
      "args": ["/absolute/path/to/company-mcp-server/dist/index.js"],
      "env": {
        "DB_HOST": "localhost",
        "DB_PORT": "5432",
        "DB_NAME": "company_crm",
        "DB_USER": "postgres",
        "DB_PASSWORD": "your_password",
        "OPENAI_API_KEY": "sk-...",
        "PINECONE_API_KEY": "...",
        "METRICS_API_KEY": "..."
      }
    }
  }
}
```

Restart Claude Desktop. You should now see your MCP server in the status bar.

### Step 9: Test Your Server

In Claude Desktop, try these queries:

**Test 1: CRM Query**
```
Show me our top 10 customers by total revenue
```

Claude will call `query_crm` → generate SQL → execute → return formatted results.

**Test 2: Doc Search**
```
How do we handle employee expense reimbursements?
```

Claude will call `search_docs` → search for "expense" in HR docs → return relevant policy.

**Test 3: Metrics**
```
What's our MRR this month?
```

Claude will call `get_metrics` → fetch MRR data → explain trends.

**Test 4: Prompt Template**
```
Use the analyze_customer prompt for customer ID 12345
```

Claude will load the prompt template → call `query_crm` multiple times → generate comprehensive analysis.

---

## 4. Trade-offs & Pitfalls

Building MCP servers has nuances. Here are the key trade-offs:

### 1. Stdio vs. HTTP Transport

**Stdio** (standard input/output):
- ✅ Simple to set up (just spawn process)
- ✅ Secure (no network exposure)
- ❌ Only works locally (can't share server across machines)
- ❌ One client at a time

**HTTP** (web server):
- ✅ Multiple clients can connect
- ✅ Can deploy remotely (cloud server)
- ❌ More complex (need authentication, SSL)
- ❌ Network latency

**When to use stdio**: Personal tools, desktop apps
**When to use HTTP**: Team-wide tools, cloud deployments

### 2. Security Risks

**Problem**: User asks Claude to "Delete all customer data" → Claude calls `query_crm` with "DROP TABLE customers".

**Solutions**:
- **Read-only by default**: Only expose SELECT queries, block INSERT/UPDATE/DELETE
- **Input validation**: Check every parameter before executing
- **Rate limiting**: Max 100 tool calls/hour per user
- **Audit logging**: Log every tool call with user, timestamp, arguments
- **Principle of least privilege**: Only give tools minimum necessary permissions

**Example**:

```typescript
const RATE_LIMIT = 100;  // calls per hour
const callCounts = new Map<string, {count: number, resetAt: number}>();

function checkRateLimit(userId: string): boolean {
  const now = Date.now();
  const userLimit = callCounts.get(userId);
  
  if (!userLimit || now > userLimit.resetAt) {
    callCounts.set(userId, {count: 1, resetAt: now + 3600000});  // 1 hour
    return true;
  }
  
  if (userLimit.count >= RATE_LIMIT) {
    throw new Error(`Rate limit exceeded: ${RATE_LIMIT} calls/hour`);
  }
  
  userLimit.count++;
  return true;
}
```

### 3. Error Handling

**Problem**: Database is down, API times out, file doesn't exist → Claude gets cryptic error, user is confused.

**Solutions**:
- **User-friendly errors**: Convert technical errors to plain English
- **Graceful degradation**: If one tool fails, others should still work
- **Retry logic**: Transient failures (network blips) should auto-retry
- **Fallbacks**: If primary data source fails, use cached data

**Example**:

```typescript
try {
  const result = await pool.query(sql);
  return formatResults(result);
} catch (error: any) {
  if (error.code === 'ECONNREFUSED') {
    return {
      content: [{
        type: "text",
        text: "The database is currently unavailable. Please try again in a few minutes."
      }],
      isError: true
    };
  } else if (error.code === '42P01') {  // Table doesn't exist
    return {
      content: [{
        type: "text",
        text: `Table not found. Available tables: customers, orders, support_tickets.`
      }],
      isError: true
    };
  } else {
    throw error;  // Unknown error, let it bubble up
  }
}
```

### 4. Performance and Latency

**Problem**: Tool calls add latency. If each tool takes 2 seconds, and Claude calls 3 tools, that's 6+ seconds added to response time.

**Solutions**:
- **Caching**: Cache frequent queries (e.g., "What's today's revenue?") for 5-10 minutes
- **Parallel execution**: If Claude needs data from multiple sources, fetch in parallel
- **Lazy loading**: Don't fetch all data upfront, only fetch when needed
- **Pagination**: Limit results to 100 rows, offer "show more" option

**Example caching**:

```typescript
const cache = new Map<string, {data: any, expiresAt: number}>();

async function getCachedMetrics(metric: string, timeframe: string) {
  const cacheKey = `${metric}:${timeframe}`;
  const cached = cache.get(cacheKey);
  
  if (cached && Date.now() < cached.expiresAt) {
    console.log('[Cache] Hit:', cacheKey);
    return cached.data;
  }
  
  console.log('[Cache] Miss:', cacheKey);
  const data = await fetchMetrics(metric, timeframe);
  
  cache.set(cacheKey, {
    data,
    expiresAt: Date.now() + 300000  // 5 minutes
  });
  
  return data;
}
```

### 5. Schema Changes

**Problem**: You update your database schema (rename column, add table), but tool input schemas and prompts still reference old schema.

**Solutions**:
- **Version your schemas**: Include schema version in tool descriptions
- **Schema validation**: On server startup, validate that database schema matches expected schema
- **Auto-generate schemas**: Use tools like Prisma to auto-generate schemas from database
- **Backward compatibility**: Support old and new column names during transition period

**Example**:

```typescript
// Check schema on startup
async function validateSchema() {
  const result = await pool.query(`
    SELECT column_name 
    FROM information_schema.columns 
    WHERE table_name = 'customers'
  `);
  
  const columns = result.rows.map(r => r.column_name);
  const required = ['id', 'name', 'email', 'total_revenue'];
  
  for (const col of required) {
    if (!columns.includes(col)) {
      throw new Error(`Missing required column: customers.${col}`);
    }
  }
  
  console.log('[Schema] Validation passed');
}
```

### 6. Debugging

**Problem**: Tool call fails, but you can't see what arguments Claude sent or what error occurred.

**Solutions**:
- **Verbose logging**: Log every tool call with full arguments and results
- **Debugging mode**: Run server with `--debug` flag for extra logging
- **Error context**: Include full error stack traces (not just message)
- **Test mode**: Create test harness that calls tools with sample data

**Example logging**:

```typescript
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;
  
  console.error(`[Tool Call] ${name}`);
  console.error(`[Arguments]`, JSON.stringify(args, null, 2));
  
  try {
    const result = await handleTool(name, args);
    console.error(`[Result] Success:`, JSON.stringify(result).slice(0, 200));
    return result;
  } catch (error: any) {
    console.error(`[Error] ${error.message}`);
    console.error(`[Stack]`, error.stack);
    throw error;
  }
});
```

### 7. Cost Management

**Problem**: Every tool call that uses an LLM (e.g., natural language to SQL) costs money. If users call 1,000 times/day, costs add up.

**Cost breakdown** (per tool call):
- NL to SQL generation: $0.03 (GPT-4o)
- Doc search embedding: $0.001 (OpenAI embedding)
- Database query: $0 (local)
- **Total: ~$0.03/call**

**At scale**:
- 1,000 calls/day × $0.03 = **$30/day = $900/month**

**Cost optimizations**:
1. **Query templates**: For common queries ("show top customers"), use hardcoded SQL (no LLM needed)
2. **Model selection**: Use GPT-4o-mini for simple NL-to-SQL ($0.003 vs. $0.03 = 90% savings)
3. **Caching**: Cache generated SQL for similar queries
4. **Batch processing**: If multiple users ask same question, generate SQL once

---

## 5. Mental Models

### 1. The Plugin Architecture

Think of MCP as **plugins for AI**:
- VS Code has extensions
- Chrome has extensions
- Claude has MCP servers

Each MCP server is a plugin that adds specific capabilities. You can install 10 MCP servers, and Claude gains 10 new superpowers.

### 2. The API Gateway

Your MCP server is an **API gateway** between Claude and your systems:

```
Claude → MCP Server → Your Database
                   → Your APIs
                   → Your File System
```

The server translates Claude's requests into actions your systems understand.

### 3. The Security Boundary

The MCP server is your **security checkpoint**:
- Claude is untrusted (might be manipulated by user)
- MCP server validates every request
- Only safe, validated requests reach your systems

This is like TSA at an airport—Claude is the passenger, MCP server is security, your systems are the plane.

### 4. The Capability Model

MCP follows **capability-based security**:
- Server declares what it CAN do (tools list)
- Client (Claude) can ONLY call declared tools
- Can't do anything not explicitly exposed

This is like giving someone a key to one room, not the whole building.

### 5. The Protocol Layer

MCP is a **protocol**, not a framework:
- JSON-RPC is the language
- Tools/resources/prompts are the vocabulary
- Your server is the implementation

This is like HTTP (protocol) vs. Express (framework). You can build MCP servers in any language (TypeScript, Python, Rust) as long as you speak JSON-RPC.

---

## 6. Key Takeaways

You've built a production-ready MCP server. Here's what to remember:

### Core Concepts

1. **MCP = AI extensions**: Extend Claude with custom tools, resources, and prompts
2. **JSON-RPC protocol**: All communication is JSON-RPC over stdio or HTTP
3. **Tools = functions**: Expose functions Claude can call (query database, search docs, get metrics)
4. **Resources = data**: Expose data Claude can read (policies, documentation)
5. **Prompts = templates**: Provide reusable prompt templates for common workflows

### Production Checklist

Before deploying:

- [ ] **Input validation**: Validate all tool arguments (types, formats, ranges)
- [ ] **Security**: Block dangerous operations (SQL injection, path traversal)
- [ ] **Error handling**: User-friendly error messages, graceful degradation
- [ ] **Rate limiting**: Max 100 tool calls/hour per user
- [ ] **Audit logging**: Log all tool calls (user, timestamp, arguments, results)
- [ ] **Caching**: Cache expensive operations (database queries, LLM calls)
- [ ] **Testing**: Test each tool with sample inputs
- [ ] **Documentation**: Document each tool's purpose, inputs, and outputs

### Common Patterns

**Pattern 1: Database Query Tools**
- Expose SELECT-only database access
- Use LLM to convert natural language to SQL
- Validate queries (block DROP, DELETE, etc.)
- Return results as formatted tables

**Pattern 2: Knowledge Base Search**
- Index documents in vector database
- Use embeddings to search
- Return top 5 most relevant docs
- Include relevance scores

**Pattern 3: Business Metrics**
- Fetch real-time metrics from analytics service
- Format with comparisons (current vs. previous period)
- Show trends (increasing/decreasing)
- Include visual indicators (📈/📉)

### Advanced Enhancements

Once you've mastered the basics:

1. **Streaming responses**: Stream long tool results (don't wait for full response)
2. **Multi-step tools**: Tools that call other tools internally
3. **Webhook integration**: Tools that trigger workflows (send Slack message, create Jira ticket)
4. **File upload/download**: Let Claude save analysis results as CSV, PDF
5. **Human-in-the-loop**: Require human approval for sensitive operations (delete data, send emails)

### Metrics to Track

- **Tool call success rate**: % of tool calls that succeed (Target: > 95%)
- **Average latency**: Time from tool call to result (Target: < 3 seconds)
- **Error rate**: % of tool calls that error (Target: < 5%)
- **Cache hit rate**: % of requests served from cache (Target: > 50% for common queries)
- **User satisfaction**: Feedback on tool usefulness (Target: > 80% positive)

If success rate is low, improve error handling. If latency is high, add caching. If error rate is high, add more validation.

### When to Build MCP Servers

**Build MCP servers when**:
- You need Claude to access internal systems (databases, APIs)
- You want to automate common workflows (generate reports, analyze data)
- You need consistent prompts for repeated tasks
- You want to extend Claude for your team/company

**Don't build MCP servers when**:
- Task is one-off (just write a Python script)
- Data is public (use existing tools like web search)
- System is too complex (simplify first, then automate)

### The Future of MCP

This chapter covered **building MCP servers**, but the ecosystem is evolving:
- **MCP Hub**: Central marketplace for discovering and installing MCP servers
- **Visual builders**: No-code tools for creating MCP servers
- **Multi-client support**: MCP servers that work across Claude, GPT-4, Gemini
- **Enterprise deployment**: Managed MCP servers for teams (auth, monitoring, logging)

The core principles remain: **expose tools, validate inputs, secure access**. Master these, and you can extend any AI assistant with superpowers tailored to your exact needs.

You now have the foundation to build MCP servers that **turn Claude into a custom AI assistant** for your company—querying your data, automating your workflows, and integrating with every system you use.

---

**Congratulations!** You've completed all 17 chapters of the comprehensive Gen AI tutorial. You've learned:
- **Chapters 2-9**: Fundamentals (tokens, parameters, tool calling, RAG, embeddings)
- **Chapters 10-12**: Voice AI, image generation, code review automation
- **Chapters 13-17**: Multi-agent research, support automation, content generation, data analysis, and MCP servers

You now have the skills to build production-grade AI applications that scale, automate workflows, and deliver real business value. The future of software is AI-native—and you're ready to build it.
