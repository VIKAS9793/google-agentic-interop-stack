# A2A (Agent2Agent Protocol): Deep Dive

## Plain-English Summary

**What is A2A?**  
A2A is an open protocol that allows AI agents from different vendors (Google, Microsoft, Salesforce, Anthropic) to communicate and collaborate without exposing their internal logic, tools, or memory.

**Analogy**: Think of A2A as "HTTP for AI agents." Just like websites can link to each other without knowing each other's code, agents can delegate tasks to other agents without sharing proprietary details.

**Key Insight**: A2A breaks down agent silos. Your Google-built agent can coordinate with a Salesforce agent, a ServiceNow agent, and an Anthropic Claude agent — all using the same protocol.

---

## Product Value / "So What?"

### **Who Benefits**

| **Stakeholder** | **Pain Point** | **A2A Solution** | **Outcome** |
|-----------------|---------------|------------------|-------------|
| **Enterprises** | Agents from different vendors can't work together | A2A enables cross-platform agent collaboration | No vendor lock-in; mix-and-match agents |
| **Developers** | Custom integrations for every agent pair (N² problem) | One standard protocol for all agents | Build once, connect to 100+ agents |
| **End Users** | Fragmented experiences (switch between apps) | Agents coordinate behind the scenes | Seamless workflows (e.g., HR agent → payroll agent → compliance agent) |
| **Platform Vendors** | Hard to attract agent ecosystem | A2A makes platforms interoperable | More agents = more value |

### **Problems It Solves**

1. **Vendor Silos**: Salesforce agent can't talk to SAP agent → A2A enables cross-vendor delegation
2. **Security Risks**: Sharing internal memory/tools between agents = data leaks → A2A keeps agents opaque (no shared state)
3. **Brittle Integrations**: Each vendor has custom API → A2A provides standard interface
4. **Discovery Problem**: How does an agent find the right specialist? → Agent Cards advertise capabilities

### **New Experiences Enabled**

- **Cross-Platform Workflows**: "File expense report" → HR agent (Workday) → approval agent (ServiceNow) → payment agent (Stripe)
- **Specialized Agent Marketplaces**: Browse agent catalog, pick specialist agents (like AWS Marketplace for agents)
- **Autonomous Delegation**: Primary agent delegates to sub-agents without human intervention
- **Multi-Cloud Orchestration**: Agents coordinate across Google Cloud, AWS, Azure

---

## Technical Breakdown

### **Core Primitives**

A2A defines four key capabilities:

| **Capability** | **What It Does** | **Example** |
|----------------|-----------------|-------------|
| **Agent Discovery** | Agents advertise capabilities via Agent Cards | "I'm a travel agent; I can book flights, hotels, cars" |
| **Task Management** | Agents create, manage, and track tasks with lifecycle states | "Task #123: Book flight → Status: in-progress → completed" |
| **Agent Collaboration** | Agents share context and delegate subtasks | "Hiring agent sends candidate profile to background-check agent" |
| **UX Negotiation** | Agents agree on how to present UIs (text, forms, audio, video) | "Can you display a calendar picker? Yes/No" |

---

### **How It Works: Agent Cards**

**Agent Cards** are JSON files (like "business cards" for agents) that describe:
- What the agent does
- What skills it has
- How to reach it
- What authentication it requires

**Example Agent Card**:

```json
{
  "name": "TravelBookingAgent",
  "version": "1.0",
  "description": "Books flights, hotels, and rental cars",
  "service_endpoint": "https://api.travelagent.com/a2a",
  "skills": [
    {"name": "searchFlights", "description": "Find flights by route and date"},
    {"name": "bookFlight", "description": "Complete flight booking"},
    {"name": "cancelBooking", "description": "Cancel existing reservation"}
  ],
  "modalities": ["text", "forms"],  // What UIs it supports
  "authentication": "oauth2"
}
```

**Discovery Process**:

```
Agent A → searches Agent Registry → finds TravelBookingAgent → reads Agent Card → delegates task
```

---

### **Architecture**

```
┌─────────────────────────────────────────────────────┐
│         CLIENT AGENT (Orchestrator)                  │
│  "Book me a trip to Paris"                           │
└───────────────────┬─────────────────────────────────┘
                    │
                    │ A2A Protocol (HTTP + JSON-RPC)
                    │
┌───────────────────▼─────────────────────────────────┐
│         REMOTE AGENT (Specialist)                    │
│  ┌──────────────────────────────────────────────┐   │
│  │  Agent Server (Travel Booking Agent)         │   │
│  │  - Receives task                             │   │
│  │  - Processes (uses internal tools)           │   │
│  │  - Returns result (no internal state shared) │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

**Key Properties**:
- **Opaque**: Remote agent doesn't expose internal tools, memory, or prompts
- **Stateless**: Each task is independent (no session state shared)
- **Async**: Long-running tasks supported (status polling via task ID)

---

### **Task Lifecycle**

A2A tasks follow a state machine:

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Created │ ──> │ Accepted │ ──> │  Running │ ──> │Completed │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                                        │
                                        ▼
                                   ┌─────────┐
                                   │ Failed  │
                                   └─────────┘
```

**Code Example**:

```python
from google.adk.a2a import A2AClient

# Client agent delegates task to remote agent
client = A2AClient(agent_card_url="https://api.travelagent.com/agent-card.json")

task = client.create_task(
    skill="bookFlight",
    parameters={
        "origin": "SFO",
        "destination": "CDG",
        "date": "2026-06-15"
    }
)

# Poll task status
while task.status != "completed":
    task.refresh()
    print(f"Status: {task.status}")  # "running" → "completed"

# Get result
result = task.get_result()
print(f"Flight booked: {result['confirmation_number']}")
```

---

### **Security Model**

A2A enforces **zero-trust collaboration**:

1. **No Shared State**: Agents don't access each other's memory, tools, or prompts
2. **Signed Agent Cards**: Cryptographic signatures verify agent identity
3. **OAuth/API Keys**: Remote agents authenticate via standard protocols
4. **Task Scoping**: Client only sends minimal context needed for task
5. **Audit Trails**: All A2A calls logged (who delegated to whom, when)

**Example Security Card** (v0.3+):

```json
{
  "agent_id": "travel-agent-123",
  "public_key": "-----BEGIN PUBLIC KEY-----...",
  "signature": "signed_hash_of_agent_card",
  "valid_until": "2027-01-01"
}
```

---

### **Integration with MCP and ADK**

### **A2A + MCP**

- **A2A**: Coordinates between agents
- **MCP**: Provides tools to agents

**Example**: Travel agent uses **MCP** to access airline APIs, then **A2A** to delegate to hotel agent.

```python
# Travel agent (uses MCP for tools)
travel_agent = Agent(
    tools=[mcp_airline_tool, mcp_car_rental_tool]  # MCP servers
)

# Expose as A2A server
a2a_server = A2AServer(agent=travel_agent)
a2a_server.run()

# Now other agents can delegate via A2A:
# client_agent → (A2A) → travel_agent → (MCP) → airline API
```

### **A2A + ADK**

ADK has **native A2A support** (v0.3+):

```python
from google.adk.a2a import A2AAgent

# Use remote A2A agent as a tool
remote_agent = A2AAgent.from_card("https://api.travelagent.com/agent-card.json")

orchestrator = Agent(
    name="TripPlanner",
    tools=[remote_agent],  # Treat A2A agent as a tool
    instruction="Plan multi-city trips."
)

# orchestrator can now delegate to remote_agent
result = orchestrator.run("Plan a trip to Paris and London")
```

---

## End-to-End Workflow Example

**Scenario**: "Hiring workflow across multiple systems"

### **Agents Involved**

| **Agent** | **Platform** | **Role** |
|-----------|-------------|----------|
| Hiring Agent | Google ADK | Orchestrates entire workflow |
| ATS Agent | Workday | Sources candidates |
| Calendar Agent | Microsoft Graph API | Schedules interviews |
| Background Check Agent | Checkr | Runs background checks |

### **Workflow**

```
1. User: "Find candidates for Senior Engineer role"
   
2. Hiring Agent (Google ADK)
   ├─> (A2A) delegates to ATS Agent (Workday)
   │   └─> Returns: [Candidate A, Candidate B, Candidate C]
   │
   ├─> (A2A) delegates to Calendar Agent (Microsoft)
   │   └─> Books 3 interview slots
   │
   └─> (A2A) delegates to Background Check Agent (Checkr)
       └─> Initiates background checks

3. Hiring Agent consolidates results
   └─> Returns: "3 candidates sourced, interviews scheduled, checks in progress"
```

### **Code**

```python
from google.adk import Agent
from google.adk.a2a import A2AAgent

# Connect to remote A2A agents
ats_agent = A2AAgent.from_card("https://workday.com/ats-agent-card.json")
calendar_agent = A2AAgent.from_card("https://graph.microsoft.com/calendar-agent-card.json")
bgcheck_agent = A2AAgent.from_card("https://checkr.com/agent-card.json")

# Orchestrator
hiring_agent = Agent(
    name="HiringOrchestrator",
    tools=[ats_agent, calendar_agent, bgcheck_agent],
    instruction="""
    You coordinate hiring workflows:
    1. Source candidates via ATS
    2. Schedule interviews via Calendar
    3. Initiate background checks
    """
)

result = hiring_agent.run("Find candidates for Senior Engineer")

# Behind the scenes:
# hiring_agent → (A2A) → ats_agent.searchCandidates()
# hiring_agent → (A2A) → calendar_agent.scheduleInterviews()
# hiring_agent → (A2A) → bgcheck_agent.initiate()
```

**Result**: Entire workflow executed across **3 different platforms** (Workday, Microsoft, Checkr) via A2A.

---

## Risks / Open Questions

### **Known Limitations**

| **Risk** | **Impact** | **Mitigation** |
|----------|------------|----------------|
| **Latency** | Each A2A call = network hop → slower than local agent | Use async tasks; batch requests |
| **Reliability** | If remote agent is down, workflow fails | Implement retries; fallback agents |
| **Cost** | Each A2A call may incur API charges from remote agent | Set quotas; monitor spend |
| **Versioning** | Remote agent updates breaking changes | Use versioned Agent Cards; compatibility checks |

### **Not Publicly Confirmed**

- **Agent Marketplaces**: Will Google/Microsoft build official agent registries?
  - **Status**: Not confirmed; community-driven registries emerging

- **Pricing Models**: How do remote agents charge for services?
  - **Options**: Free (open-source), subscription, pay-per-call (not standardized yet)

### **Product Risks**

- **Trust**: How do users know remote agent is legitimate? → Verify signed Agent Cards
- **Privacy**: Remote agent may log sensitive data → check Agent Card privacy policy
- **Vendor Lock-In (Ironic)**: If all agents use one registry (e.g., Google's) → still centralized
  - **Mitigation**: A2A is open standard (Linux Foundation); anyone can build registries

---

## Adoption & Ecosystem

**Partners Supporting A2A** (as of June 2025):

- **Tech Giants**: Google, Microsoft, Salesforce, SAP, ServiceNow, Workday
- **Payments**: PayPal, Stripe, Visa, Mastercard, American Express
- **Retailers**: Walmart, Target, Best Buy, Etsy
- **Consultancies**: Accenture, Deloitte, PwC, McKinsey, KPMG

**Current Status**:
- ✅ Version 0.3 released (July 2025)
- ✅ Donated to Linux Foundation (June 2025)
- ✅ 150+ organizations supporting
- ✅ Production deployments at Google (Agentspace, Gemini Enterprise)

---

## Comparison: A2A vs. Alternatives

| **Feature** | **A2A** | **LangGraph Multi-Agent** | **Autogen** |
|-------------|---------|-------------------------|------------|
| **Vendor-Neutral** | ✅ Open standard (Linux Foundation) | ❌ LangChain ecosystem only | ❌ Microsoft-specific |
| **Opaque Agents** | ✅ No shared state | ❌ Agents share memory | ❌ Agents share context |
| **Cross-Platform** | ✅ Works across Google, Microsoft, Salesforce | ❌ Requires LangChain runtime | ❌ Requires Autogen runtime |
| **Production SLA** | ✅ Enterprise-ready (IAM, audit logs) | ❌ Self-hosted | ❌ Research-focused |

**When to Use A2A**:
- Enterprise workflows across vendors
- Need vendor-neutral interoperability
- Production security requirements

**When NOT to Use A2A**:
- All agents in same system (use ADK workflows instead)
- Prototyping (overhead not worth it)

---

## Sources

- **Official Announcement**: https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
- **Linux Foundation**: https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project
- **GitHub**: https://github.com/a2aproject/A2A
- **Documentation**: https://a2a-protocol.org/latest/
- **IBM Explainer**: https://www.ibm.com/think/topics/agent2agent-protocol

---

**Last Updated**: January 16, 2026  
**Status**: ✅ Official open standard (Linux Foundation); v0.3 production-ready