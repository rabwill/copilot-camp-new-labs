# Lab: Build a Model Context Protocol (MCP) Server for AI-Powered Claims Operations

## 🏢 The Story of Zava Insurance: A Digital Transformation Journey

### Meet Zava Insurance Company

**Zava Insurance** is a mid-sized home insurance company founded in 1987, serving customers across the Pacific Northwest. What started as a family-owned business in Seattle has grown into a regional leader, protecting over 150,000 homes from Washington to California.

### The Challenge: Manual Claims Operations

For decades, Zava's claims operations relied on traditional processes:
- **Paper-based workflows** with claims adjusters juggling multiple spreadsheets
- **Phone tag between adjusters, inspectors, and contractors** causing delays
- **Manual scheduling** of property inspections leading to bottlenecks
- **Fragmented data** across different systems making it hard to get a complete picture

When the Pacific Northwest experienced severe storms in October 2025, Zava received over 2,000 claims in just 48 hours. Their traditional systems couldn't handle the surge, leading to:
- **3-week delays** in initial claim responses
- **Lost contractor assignments** due to poor coordination
- **Frustrated customers** unable to get status updates
- **Compliance issues** with state insurance regulations

### The Vision: AI-Powered Claims Operations

Zava's CTO, proposed a bold solution: **"What if AI agents could handle routine claims operations, freeing our adjusters to focus on complex cases and customer care?"**

The vision included:
- **AI agents** that could instantly access claims data, schedule inspections, and coordinate with contractors
- **Real-time status updates** for customers through chatbots
- **Automated damage assessments** using computer vision and structured data
- **Intelligent contractor matching** based on specialties, location, and availability

### The Technical Solution: MCP Server Architecture

To enable this AI-powered future, Zava's development team built a **Model Context Protocol (MCP) server** that provides:
- **Standardized access** to claims data for any AI agent
- **Rich contextual information** about damage types, contractor specialties, and inspection requirements
- **Secure, scalable operations** using Azure cloud infrastructure
- **Real-time data synchronization** across all systems

---

## 🎯 Lab Objectives

By completing this lab, you will:
1. Understand how MCP servers enable AI agent integration
2. Build and run a production-ready MCP server for insurance operations
3. Test AI agent interactions with claims data
4. Explore the architecture that powers Zava's digital transformation

---

## 📚 Prerequisites

Before starting this lab, ensure you have:
- **Node.js 18+** installed on your machine
- **npm** package manager
- **Git** for version control
- **VS Code** (recommended) with TypeScript support
- Basic knowledge of **TypeScript/JavaScript**
- Understanding of **REST APIs** and **JSON**

---

# Exercise 1: Set Up Your Development Environment

In this exercise, you'll clone Zava's MCP server codebase and set up your local development environment.

## Step 1.1: Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/microsoft/Ignite25-BRK319-Demos.git
cd Ignite25-BRK319-Demos/src/DA/zava-mcp-server
```

## Step 1.2: Install Dependencies

Install all required packages:

```bash
npm install
```

This installs key dependencies:
- `@modelcontextprotocol/sdk` - MCP protocol implementation
- `@azure/data-tables` - Azure Table Storage client
- `express` - HTTP server framework
- `zod` - Runtime type validation

## Step 1.3: Examine the Project Structure

Explore the codebase structure:

```bash
ls -la
```

Key directories:
- `src/` - TypeScript source code
- `data/` - Sample JSON data files
- `azurite/` - Local Azure Storage emulator data

## Step 1.4: Build the Project

Compile TypeScript to JavaScript:

```bash
npm run build
```

**✅ Checkpoint**: You should see a `dist/` folder created with compiled JavaScript files.

---

# Exercise 2: Start Zava's Local Claims Database

Zava uses Azure Table Storage for their claims database. In this exercise, you'll start a local emulator and load sample data.

## Step 2.1: Start Azure Storage Emulator

In **Terminal 1**, start the Azurite emulator:

```bash
npm run start:azurite
```

You should see:
```
Azurite Blob service is starting at http://127.0.0.1:10000
Azurite Queue service is starting at http://127.0.0.1:10001
Azurite Table service is starting at http://127.0.0.1:10002
```

**Keep this terminal running** - it's your local database server.

## Step 2.2: Load Sample Claims Data

In **Terminal 2**, initialize Zava's sample data:

```bash
npm run init-data
```

This loads realistic data including:
- **Claims**: Storm damage, water damage, fire damage cases
- **Contractors**: Roofing specialists, water restoration, general contractors
- **Inspections**: Scheduled and completed inspection tasks
- **Inspectors**: Available field inspectors with specialties

## Step 2.3: Verify Data Loading

Check the console output. You should see:
```
✅ Claims data loaded: 3 records
✅ Contractors data loaded: 4 records  
✅ Inspections data loaded: 5 records
✅ Inspectors data loaded: 3 records
```

**✅ Checkpoint**: Your local claims database is now running with sample data that mirrors Zava's production environment.

---

# Exercise 3: Launch the MCP Server

Now you'll start Zava's MCP server that enables AI agents to interact with the claims system.

## Step 3.1: Start the MCP Server

In **Terminal 2** (keeping Azurite running in Terminal 1):

```bash
npm run start:mcp-http
```

You should see:
```
🚀 Zava Claims MCP Server running on http://127.0.0.1:3001
🔧 MCP endpoint available at: /mcp/messages
🩺 Health check endpoint: /health
📊 Available tools: 15
🎯 Available prompts: 3
```

## Step 3.2: Test Server Health

Open a new browser tab and visit:
```
http://127.0.0.1:3001/health
```

You should see a JSON response confirming the server is healthy.

## Step 3.3: Explore Available Endpoints

Visit these URLs to explore the API:
- **Health Check**: `http://127.0.0.1:3001/health`
- **API Documentation**: `http://127.0.0.1:3001/docs`
- **MCP Tools List**: `http://127.0.0.1:3001/tools`

**✅ Checkpoint**: Your MCP server is now running and ready to serve AI agents.

---

# Exercise 4: Test AI Agent Interactions

Experience how AI agents interact with Zava's claims system using the MCP Inspector tool.

## Step 4.1: Launch MCP Inspector

In **Terminal 3**, start the interactive MCP testing tool:

```bash
npm run inspector
```

This opens a web interface where you can test MCP tools as if you were an AI agent.

## Step 4.2: Explore Available Tools

In the MCP Inspector interface, you'll see **15 tools** available to AI agents:

**Claims Management Tools:**
- `get_claims` - List all insurance claims
- `get_claim` - Get specific claim details
- `create_claim` - File a new claim
- `update_claim` - Update claim status
- `delete_claim` - Close/delete claims

**Inspection Tools:**
- `get_inspections` - List inspection tasks
- `create_inspection` - Schedule new inspections
- `update_inspection` - Update inspection status

**Contractor & Inspector Tools:**
- `get_contractors` - Find contractors by specialty
- `get_inspectors` - List available inspectors

## Step 4.3: Test the "Get Claims" Tool

1. Click on `get_claims` tool
2. Click **"Call Tool"** (no parameters needed)
3. Observe the JSON response with Zava's current claims

You should see claims like:
```json
{
  "id": "1",
  "claimNumber": "CN202504990", 
  "policyHolderName": "John Smith",
  "property": "123 Main St, Seattle, WA 98101",
  "status": "Open - Claim is under investigation",
  "damageTypes": ["Roof damage - moderate severity", "Storm damage"],
  "estimatedLoss": 15000
}
```

## Step 4.4: Test Creating a New Claim

1. Click on `create_claim` tool
2. Fill in the form with sample data:
   - **claimNumber**: `CN202504995`
   - **policyNumber**: `POL-HO-2025-005`
   - **policyHolderName**: `Alice Johnson`
   - **policyHolderEmail**: `alice@email.com`
   - **property**: `789 Pine St, Seattle, WA 98103`
   - **dateOfLoss**: `2025-11-10T00:00:00Z`
   - **dateReported**: `2025-11-11T09:00:00Z`
   - **status**: `Open`
   - **damageTypes**: `["Hail damage", "Roof damage"]`
   - **description**: `Hail damage to roof and gutters`
   - **estimatedLoss**: `12000`

3. Click **"Call Tool"**
4. Verify the new claim was created successfully

## Step 4.5: Test Smart Prompts

1. Click on the **"Prompts"** tab
2. Try the `damage_assessment_prompt` with:
   - **claimId**: `1`
   - **damageType**: `Roof damage`
3. Observe how the MCP server provides contextual prompts for AI agents

**✅ Checkpoint**: You've successfully tested how AI agents interact with Zava's claims system through the MCP protocol.

---

# Exercise 5: Explore the MCP Server Code

Understand the technical implementation that powers Zava's AI-enabled claims operations.

## Step 5.1: Examine the Main MCP Server File

Open `src/mcp-server-http.ts` in VS Code and explore:

**Lines 160-170: MCP Server Initialization**
```typescript
const server = new Server({
  name: 'zava-claims-mcp-server',
  version: '1.0.0',
}, {
  capabilities: {
    tools: {},
    prompts: {},
  },
});
```

**Lines 175-400: Tool Definitions**
Each tool has a name, description, and JSON schema:
```typescript
{
  name: 'get_claim',
  description: 'Retrieve a specific insurance claim by ID or claim number',
  inputSchema: {
    type: 'object',
    properties: {
      claimId: {
        type: 'string',
        description: 'The claim ID (e.g., "1", "2") or claim number'
      }
    },
    required: ['claimId']
  }
}
```

## Step 5.2: Understand Tool Handlers

Find the `CallToolRequestSchema` handler (around line 800):
```typescript
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;
  
  switch (name) {
    case 'get_claims':
      const claims = await claimsImplementation.getClaims();
      return {
        content: [{ type: 'text', text: JSON.stringify(claims, null, 2) }]
      };
    // ... more cases
  }
});
```

## Step 5.3: Explore Data Layer Implementation

Open `src/implementation/claimsImplementation.ts`:

This file contains the business logic for:
- Retrieving claims from Azure Table Storage
- Creating new claims with validation
- Updating claim status and details
- Integrating with contractor and inspection systems

## Step 5.4: Examine Type Definitions

Open `src/types/index.ts` to see TypeScript interfaces:
```typescript
export interface Claim {
  id: string;
  claimNumber: string;
  policyNumber: string;
  policyHolderName: string;
  property: string;
  status: string;
  damageTypes: string[];
  estimatedLoss: number;
  // ... more properties
}
```

## Step 5.5: Review Sample Data Structure

Open `data/claims.json` to understand the realistic sample data:
- **Real-world claim scenarios**: Storm damage, water damage, fire incidents
- **Complete address information**: Pacific Northwest properties
- **Detailed damage assessments**: Severity levels and damage types
- **Workflow status tracking**: Investigation, approval, settlement stages

**✅ Checkpoint**: You now understand how Zava's MCP server is architected to enable AI agent interactions.

---

# Exercise 6: Test Direct API Interactions

Learn how AI agents make direct HTTP calls to the MCP server.

## Step 6.1: Test with curl Commands

Open **Terminal 4** and test MCP protocol calls:

**List all available tools:**
```bash
curl -X POST http://127.0.0.1:3001/mcp/messages \
  -H "Content-Type: application/json" \
  -d '{"method": "tools/list"}'
```

**Get all claims:**
```bash
curl -X POST http://127.0.0.1:3001/mcp/messages \
  -H "Content-Type: application/json" \
  -d '{"method": "tools/call", "params": {"name": "get_claims", "arguments": {}}}'
```

**Get a specific claim:**
```bash
curl -X POST http://127.0.0.1:3001/mcp/messages \
  -H "Content-Type: application/json" \
  -d '{"method": "tools/call", "params": {"name": "get_claim", "arguments": {"claimId": "1"}}}'
```

## Step 6.2: Test Error Handling

Try calling a tool with invalid parameters:
```bash
curl -X POST http://127.0.0.1:3001/mcp/messages \
  -H "Content-Type: application/json" \
  -d '{"method": "tools/call", "params": {"name": "get_claim", "arguments": {"claimId": "999"}}}'
```

Observe how the MCP server handles errors gracefully.

## Step 6.3: Test Prompt Generation

Request a contextual prompt:
```bash
curl -X POST http://127.0.0.1:3001/mcp/messages \
  -H "Content-Type: application/json" \
  -d '{"method": "prompts/get", "params": {"name": "damage_assessment_prompt", "arguments": {"claimId": "1", "damageType": "roof damage"}}}'
```

**✅ Checkpoint**: You understand how AI agents communicate with the MCP server using standard HTTP protocols.

---

# Exercise 7: Simulate Real-World AI Agent Scenarios

Test scenarios that mirror how Zava's AI agents handle actual claims operations.

## Step 7.1: Scenario - New Storm Damage Claim

Simulate an AI agent processing a new storm damage claim:

1. **Create the claim** using MCP Inspector:
   - claimNumber: `CN202511001`
   - policyHolderName: `Robert Chen`
   - property: `456 Cedar St, Tacoma, WA 98402`
   - damageTypes: `["Storm damage", "Roof damage", "Siding damage"]`
   - estimatedLoss: `25000`

2. **Schedule an inspection** using `create_inspection`:
   - claimId: Use the ID from the created claim
   - taskType: `initial`
   - priority: `high`
   - instructions: `Assess storm damage to roof and siding. Check for structural issues.`

3. **Find contractors** using `get_contractors`:
   - Filter by specialty: `Roofing`

## Step 7.2: Scenario - Update Claim Status

Simulate claim progression:

1. **Update the claim** using `update_claim`:
   - Set status to: `Under Investigation - Inspector assigned`
   - Add notes about contractor recommendations

2. **Update inspection** using `update_inspection`:
   - Change status to: `completed`
   - Set completedDate to current timestamp

## Step 7.3: Scenario - Generate Assessment Report

Use the damage assessment prompt:

1. Call `damage_assessment_prompt` with:
   - claimId: Your test claim ID  
   - damageType: `Storm damage`
   - severity: `major`

2. Observe how the MCP server provides structured prompts for AI report generation

**✅ Checkpoint**: You've successfully simulated real-world AI agent workflows in Zava's claims operations.

---

## 🎉 Lab Summary: Zava's Digital Transformation Success

Congratulations! You've successfully built and tested Zava Insurance's MCP server that enables AI-powered claims operations locally. Select "Next" to add it into a Declarative Agent.

## 🔗 Additional Resources

- **MCP Protocol Documentation**: [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)
- **Azure Table Storage**: [Azure Documentation](https://docs.microsoft.com/en-us/azure/storage/tables/)
- **Zava Insurance Demo**: [GitHub Repository](https://github.com/microsoft/Ignite25-BRK319-Demos/src/DA/zava-mcp-server)
