# A2UI (Agent-to-UI): Deep Dive

## Plain-English Summary

**What is A2UI?**  
A2UI is an open standard that lets AI agents generate dynamic user interfaces (forms, buttons, charts, maps) instead of just text responses. The agent sends a JSON description of the UI, and the client app renders it using its own native components.

**Analogy**: Think of A2UI as "sheet music for UIs." The agent (composer) writes the music (JSON), but each client (orchestra) plays it with their own instruments (React, Flutter, Angular). Same composition, different sound.

**Key Insight**: A2UI is **data, not code**. Agents can't inject malicious JavaScript — they can only request pre-approved components from your catalog.

---

## Product Value / "So What?"

### **Who Benefits**

| **Stakeholder** | **Pain Point** | **A2UI Solution** | **Outcome** |
|-----------------|---------------|-------------------|-------------|
| **End Users** | Agents give long text walls → hard to interact | Agents present forms, buttons, charts → natural interactions | Better UX (less reading, more clicking) |
| **Developers** | Building custom UIs for each agent = weeks | Agent generates UI from JSON → auto-rendered | Ship faster; agents become self-service |
| **Enterprise IT** | Running agent HTML/JS = security risk | A2UI is declarative data (no executable code) | Secure by design; no XSS attacks |
| **Product Teams** | Agents can't adapt UIs to context | Agents generate custom UIs per conversation | Personalized experiences at scale |

### **Problems It Solves**

1. **Text-Only Limitation**: Agents stuck in "wall of text" mode → A2UI enables rich interactions (calendars, sliders, maps)
2. **Security Risks**: Agents generating HTML/JS = injection attacks → A2UI uses whitelisted components only
3. **Cross-Platform Fragmentation**: Web agents can't run on mobile → A2UI renders natively (React, Flutter, SwiftUI)
4. **Static UIs**: Pre-built forms don't adapt to user → A2UI generates contextual UIs on-the-fly

### **New Experiences Enabled**

- **Conversational Forms**: "Book a table" → Agent generates date picker + time selector + party size dropdown
- **Dynamic Dashboards**: "Show Q4 sales" → Agent generates bar chart + data table + filter controls
- **Adaptive Workflows**: "File expense report" → Agent generates custom form (different fields for travel vs. meal expenses)
- **Interactive Maps**: "Find stores near me" → Agent generates map with pins + info cards

---

## Technical Breakdown

### **Core Concept: Declarative Components**

Instead of this (unsafe):

```html
<!-- Agent sends HTML/JS (security risk!) -->
<div onclick="maliciousCode()">Click me</div>
```

A2UI does this (safe):

```json
{
  "type": "button",
  "label": "Click me",
  "action": "submit_form"
}
```

**Client Responsibility**: Map `type: "button"` → `<button>` (React), `ElevatedButton` (Flutter), `<mat-button>` (Angular).

---

### **Architecture**

```
┌─────────────────────────────────────────────────────┐
│              AGENT (Remote or Local)                 │
│  ┌──────────────────────────────────────────────┐   │
│  │  Gemini 3 generates A2UI Response (JSON)     │   │
│  └───────────────────┬──────────────────────────┘   │
└──────────────────────┼──────────────────────────────┘
                       │
                       │ A2UI Message (JSON payload)
                       │
┌──────────────────────▼──────────────────────────────┐
│               CLIENT APPLICATION                     │
│  ┌──────────────────────────────────────────────┐   │
│  │  A2UI Renderer (Angular/Flutter/React/Lit)   │   │
│  │  - Parses JSON                               │   │
│  │  - Validates components against catalog      │   │
│  │  - Maps to native widgets                    │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  ┌──────────────────────────────────────────────┐   │
│  │  Rendered UI (Native Components)             │   │
│  │  [Date Picker]  [Submit Button]  [Chart]     │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

### **A2UI Message Format**

**Example: Restaurant Booking Form**

```json
{
  "type": "a2ui-response",
  "version": "0.8",
  "components": [
    {
      "id": "card-1",
      "type": "card",
      "properties": {
        "title": "Book a Table",
        "description": "Reserve your spot at The French Bistro"
      }
    },
    {
      "id": "date-picker-1",
      "type": "date-field",
      "properties": {
        "label": "Reservation Date",
        "min": "2026-01-17",
        "value": "2026-01-20"
      }
    },
    {
      "id": "time-selector-1",
      "type": "select",
      "properties": {
        "label": "Time",
        "options": ["5:00 PM", "5:30 PM", "6:00 PM", "8:30 PM"]
      }
    },
    {
      "id": "party-size-1",
      "type": "number-field",
      "properties": {
        "label": "Party Size",
        "min": 1,
        "max": 12,
        "value": 2
      }
    },
    {
      "id": "submit-btn",
      "type": "button",
      "properties": {
        "label": "Reserve Now",
        "action": "submit",
        "variant": "primary"
      }
    }
  ],
  "data_model": {
    "reservation": {
      "date": "2026-01-20",
      "time": "6:00 PM",
      "party_size": 2
    }
  }
}
```

**Client Renders** (example in React):

```tsx
// A2UI Renderer maps types to React components
<Card title="Book a Table">
  <DatePicker label="Reservation Date" value="2026-01-20" />
  <Select label="Time" options={["5:00 PM", "5:30 PM", ...]} />
  <NumberInput label="Party Size" value={2} />
  <Button onClick={handleSubmit}>Reserve Now</Button>
</Card>
```

---

### **Component Catalog (Security Boundary)**

Clients maintain a **whitelist of allowed components**:

```typescript
// Client-side catalog
const componentCatalog = {
  "card": CardComponent,
  "button": ButtonComponent,
  "text-field": TextFieldComponent,
  "date-field": DatePickerComponent,
  "chart": ChartComponent,
  "map": MapComponent,
  // Custom components
  "loyalty-card": LoyaltyCardComponent
};

// A2UI Renderer validates
function renderComponent(type: string) {
  if (!componentCatalog[type]) {
    throw new Error(`Component ${type} not in catalog`);
  }
  return componentCatalog[type];
}
```

**Security Rule**: Agent can only use components in the catalog. If agent requests `type: "evil-script"`, it's rejected.

---

### **Streaming Updates**

A2UI supports **incremental updates** (agent refines UI as it thinks):

```json
// Initial response
{
  "components": [
    {"id": "status", "type": "text", "properties": {"value": "Searching flights..."}}
  ]
}

// Update 1 (add flight options)
{
  "update": {
    "id": "status",
    "properties": {"value": "Found 5 flights"}
  },
  "add": [
    {"id": "flight-table", "type": "data-table", "data": [...]}
  ]
}

// Update 2 (add book button)
{
  "add": [
    {"id": "book-btn", "type": "button", "label": "Book Now"}
  ]
}
```

**User Sees**: Progress indicator → table appears → button appears (feels responsive).

---

### **Integration with A2A and ADK**

### **A2UI + A2A**

Remote agents (via A2A) can return A2UI responses:

```python
# Remote agent (Booking Agent) returns A2UI
from google.adk.a2a import A2AServer
from google.adk.ui import A2UIResponse

booking_agent = Agent(...)

# Wrap agent as A2A server
a2a_server = A2AServer(
    agent=booking_agent,
    ui_format="a2ui"  # Return A2UI instead of text
)

# Orchestrator delegates task
task = client.create_task(skill="bookRestaurant")
result = task.get_result()  # Result is A2UI JSON

# Orchestrator passes A2UI to client app
client_app.render(result)  # Renders form natively
```

### **A2UI + ADK**

ADK agents generate A2UI directly:

```python
from google.adk import Agent
from google.adk.ui import A2UIResponse

agent = Agent(
    name="TravelAgent",
    instruction="Generate booking UIs using A2UI format."
)

# Agent responds with A2UI
ui = A2UIResponse(
    components=[
        {"type": "card", "title": "Flight Options"},
        {"type": "data-table", "data": flight_results},
        {"type": "button", "label": "Book Flight"}
    ]
)

agent.respond(ui)
```

---

## End-to-End Workflow Example

**Scenario**: "Shopping agent generates product comparison UI"

### **Step 1: User Query**

"Compare iPhone 16 vs. Galaxy S25"

### **Step 2: Agent Generates A2UI**

```json
{
  "components": [
    {
      "id": "comparison-card",
      "type": "card",
      "properties": {"title": "Product Comparison"}
    },
    {
      "id": "comparison-table",
      "type": "data-table",
      "properties": {
        "headers": ["Feature", "iPhone 16", "Galaxy S25"],
        "rows": [
          ["Price", "$999", "$899"],
          ["Screen", "6.7\"", "6.8\""],
          ["Battery", "4500 mAh", "5000 mAh"]
        ]
      }
    },
    {
      "id": "buy-btn-iphone",
      "type": "button",
      "properties": {"label": "Buy iPhone", "action": "checkout_iphone"}
    },
    {
      "id": "buy-btn-galaxy",
      "type": "button",
      "properties": {"label": "Buy Galaxy", "action": "checkout_galaxy"}
    }
  ]
}
```

### **Step 3: Client Renders (Flutter Example)**

```dart
// A2UI Renderer maps to Flutter widgets
Card(
  child: Column(
    children: [
      Text("Product Comparison", style: titleStyle),
      DataTable(
        columns: [Text("Feature"), Text("iPhone 16"), Text("Galaxy S25")],
        rows: [
          DataRow(cells: [Text("Price"), Text("$999"), Text("$899")]),
          DataRow(cells: [Text("Screen"), Text("6.7\""), Text("6.8\"")]),
          DataRow(cells: [Text("Battery"), Text("4500 mAh"), Text("5000 mAh")]),
        ],
      ),
      Row(
        children: [
          ElevatedButton(onPressed: buyIPhone, child: Text("Buy iPhone")),
          ElevatedButton(onPressed: buyGalaxy, child: Text("Buy Galaxy")),
        ],
      ),
    ],
  ),
)
```

**User Sees**: Native Flutter UI (not a web iframe).

---

## Risks / Open Questions

### **Known Limitations**

| **Risk** | **Impact** | **Mitigation** |
|----------|------------|----------------|
| **Limited Component Set** | Agents can only use pre-approved components | Extend catalog with custom components |
| **LLM Hallucination** | Agent may generate invalid JSON | Validate A2UI schema; retry on error |
| **Styling Conflicts** | Agent's UI may clash with client's theme | Use design tokens; let client override styles |
| **Accessibility** | Generated UIs may not be accessible | Enforce WCAG compliance in component catalog |

### **Not Publicly Confirmed**

- **Video/Audio Streaming**: A2UI v0.8 supports text/forms/media → dynamic video UIs?
  - **Roadmap Item**: "Support for dynamic UX negotiation (e.g., agent adding audio/video mid-conversation)"

- **3D/AR Components**: Can agents generate 3D product viewers?
  - **Status**: Not in spec yet; community experiments emerging

### **Product Risks**

- **Over-Complexity**: Agents generating overly complex UIs (100+ components) → slow rendering
  - **Mitigation**: Limit components per response; use pagination

- **User Confusion**: "Why did the agent show me this UI?" → add reasoning explanations
  - **Best Practice**: Include `description` field in A2UI components

- **Vendor Lock-In**: If only Google supports A2UI → fragmentation
  - **Status**: CopilotKit, Oracle also adopting A2UI (open standard)

---

## Comparison: A2UI vs. Alternatives

| **Feature** | **A2UI** | **MCP Apps** | **OpenAI Apps SDK** |
|-------------|----------|-------------|-------------------|
| **Approach** | Declarative (native components) | Web-based (iframes) | Web-based (React) |
| **Cross-Platform** | ✅ React, Flutter, Angular, SwiftUI | ❌ Web only | ❌ Web only |
| **Security** | ✅ Data-only (no code execution) | ⚠️ Sandboxed iframes | ⚠️ Sandboxed iframes |
| **Performance** | ✅ Native rendering | ❌ iframe overhead | ❌ iframe overhead |
| **Customization** | ✅ Full control (client owns components) | ❌ Limited (agent sends HTML) | ⚠️ Partial (styling only) |

**When to Use A2UI**:
- Mobile apps (native iOS/Android)
- Desktop apps (Electron, Qt)
- Need full UI customization
- Security-critical applications

**When to Use MCP Apps / OpenAI Apps SDK**:
- Web-only applications
- Rapid prototyping (HTML is faster than JSON components)
- Agent-built UIs (not pre-defined catalogs)

---

## Adoption & Ecosystem

**Current Status** (as of Dec 2025):
- ✅ Public preview (v0.8)
- ✅ Apache 2.0 license (open source)
- ✅ Google + CopilotKit collaboration
- ✅ Renderers: Angular, Flutter, Web Components, Lit

**Roadmap**:
- React renderer (Q1 2026)
- SwiftUI renderer (Q2 2026)
- Accessibility toolkit (Q2 2026)

---

## Sources

- **Official Announcement**: https://developers.googleblog.com/introducing-a2ui-an-open-project-for-agent-driven-interfaces/
- **GitHub**: https://github.com/google/A2UI
- **Documentation**: https://a2ui.org/
- **The New Stack**: https://thenewstack.io/agent-ui-standards-multiply-mcp-apps-and-googles-a2ui/
- **CopilotKit Guide**: https://www.copilotkit.ai/blog/build-with-googles-new-a2ui-spec-agent-user-interfaces-with-a2ui-ag-ui

---

**Last Updated**: January 16, 2026  
**Status**: ✅ Official Google project (Public Preview v0.8; open source)