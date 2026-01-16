# Product Readiness Checklist: Deploying Agent Systems Safely

## Introduction

Before deploying AI agents using Google's stack (ADK, MCP, A2A, A2UI, UCP) to production, ensure your system meets these trust, safety, governance, and user experience requirements.

---

## 1. Trust & Security

### **Authentication & Authorization**

- [ ] **User Authentication**
  - [ ] Implement OAuth 2.0 for user login
  - [ ] Support multi-factor authentication (MFA) for sensitive operations
  - [ ] Verify JWT tokens on every agent request

- [ ] **Agent Identity Verification**
  - [ ] Validate signed Agent Cards (A2A) before delegation
  - [ ] Check certificate expiration dates
  - [ ] Maintain allowlist of trusted agent endpoints

- [ ] **Access Control**
  - [ ] Implement IAM policies for MCP servers (which users can access which data)
  - [ ] Use OAuth scopes to limit agent permissions (read-only vs. read-write)
  - [ ] Enforce principle of least privilege (agents only access what they need)

**Example IAM Policy (BigQuery MCP)**:
```yaml
role: roles/bigquery.dataViewer
members:
  - agent:sales-agent@project.iam.gserviceaccount.com
condition:
  expression: "resource.type == 'bigquery.table' && resource.name.startsWith('projects/my-project/datasets/public_data')"
```

---

### **Data Protection**

- [ ] **Encryption**
  - [ ] All data in transit uses TLS 1.3+
  - [ ] Sensitive data at rest is encrypted (AES-256)
  - [ ] Payment tokens use industry-standard tokenization (PCI-DSS compliant)

- [ ] **Data Minimization**
  - [ ] Agents only send minimal context to remote agents (A2A)
  - [ ] User PII is redacted from logs
  - [ ] Implement data retention policies (auto-delete after 90 days)

- [ ] **Consent Management**
  - [ ] Explicit user consent for data access (e.g., "Agent will read your emails")
  - [ ] Allow users to revoke permissions at any time
  - [ ] Show active agent sessions in user dashboard

---

### **Secure Code Execution**

- [ ] **A2UI Component Whitelisting**
  - [ ] Maintain strict catalog of allowed UI components
  - [ ] Reject any components not in catalog
  - [ ] Sanitize all component properties (prevent XSS)

- [ ] **MCP Tool Sandboxing**
  - [ ] Run code execution tools in isolated sandboxes (e.g., Vertex AI Code Sandbox)
  - [ ] Limit network access (agents can't exfiltrate data)
  - [ ] Set resource limits (CPU, memory, timeout)

- [ ] **Input Validation**
  - [ ] Validate all user inputs (max length, allowed characters)
  - [ ] Sanitize inputs before passing to LLMs (prevent injection attacks)
  - [ ] Use structured outputs (Pydantic, JSON Schema) to enforce response format

---

## 2. Safety & Governance

### **Hallucination Mitigation**

- [ ] **Grounding Strategies**
  - [ ] Use MCP servers for real-time data (don't rely on LLM training data)
  - [ ] Cite sources in agent responses ("According to BigQuery...")
  - [ ] Implement fact-checking agents (verify claims against trusted sources)

- [ ] **Output Validation**
  - [ ] Use structured outputs (e.g., JSON Schema) to enforce format
  - [ ] Validate agent-generated SQL queries before execution
  - [ ] Reject responses that don't meet quality thresholds

**Example SQL Validation**:
```python
def validate_sql(query: str) -> bool:
    # Block dangerous operations
    dangerous_keywords = ["DROP", "DELETE", "TRUNCATE", "ALTER"]
    if any(kw in query.upper() for kw in dangerous_keywords):
        return False
    # Ensure read-only
    if not query.strip().upper().startswith("SELECT"):
        return False
    return True
```

---

### **Guardrails & Policy Enforcement**

- [ ] **Content Filtering**
  - [ ] Block harmful outputs (hate speech, violence, illegal content)
  - [ ] Use Google's Model Armor (or equivalent) for prompt injection defense
  - [ ] Implement profanity filters for user-facing text

- [ ] **Business Logic Constraints**
  - [ ] Agents can't issue refunds >$1000 without manager approval
  - [ ] Limit API call rates (e.g., max 100 BigQuery queries/day per user)
  - [ ] Enforce budget caps (max $50/month per user in LLM costs)

- [ ] **Regulatory Compliance**
  - [ ] GDPR: Users can export/delete their data
  - [ ] CCPA: Opt-out of data sales (if applicable)
  - [ ] HIPAA: PHI is encrypted and access-logged (healthcare only)
  - [ ] SOC 2: Audit controls in place

---

### **Human-in-the-Loop (HITL)**

- [ ] **High-Stakes Actions**
  - [ ] Require human approval for:
    - [ ] Payments >$500
    - [ ] Deleting data
    - [ ] Changing security settings
    - [ ] Sending external communications (emails, messages)

- [ ] **Confirmation Flows**
  - [ ] Use A2UI confirmation dialogs ("Are you sure you want to delete 1,000 records?")
  - [ ] Show consequences before execution ("This will charge $X to your account")

**Example HITL Flow**:
```python
if action.type == "delete" and action.count > 100:
    # Generate A2UI confirmation
    ui = A2UIResponse(
        components=[
            {"type": "alert", "severity": "warning", "message": f"This will delete {action.count} records. Are you sure?"},
            {"type": "button", "label": "Cancel", "action": "cancel"},
            {"type": "button", "label": "Confirm Delete", "action": "confirm", "variant": "danger"}
        ]
    )
    return ui  # Wait for user confirmation
```

---

## 3. Reliability & Performance

### **Error Handling & Resilience**

- [ ] **Graceful Degradation**
  - [ ] If MCP server is down, fall back to cached data (show staleness warning)
  - [ ] If A2A agent times out, retry with exponential backoff
  - [ ] If UCP checkout fails, show error message with support contact

- [ ] **Circuit Breakers**
  - [ ] After 3 consecutive failures, pause agent calls for 5 minutes
  - [ ] Alert on-call team if error rate >5%

- [ ] **Retry Logic**
  - [ ] Retry transient errors (network timeouts, 503 errors)
  - [ ] Don't retry non-idempotent operations (payments, deletions)

**Example Circuit Breaker**:
```python
from circuitbreaker import circuit

@circuit(failure_threshold=3, recovery_timeout=300)
def call_mcp_server(endpoint: str):
    # If this fails 3 times, circuit opens → calls blocked for 5 min
    response = requests.post(endpoint, ...)
    return response
```

---

### **Performance Optimization**

- [ ] **Latency Targets**
  - [ ] A2UI rendering: <200ms
  - [ ] ADK agent response: <3s (p95)
  - [ ] MCP tool call: <2s (p95)
  - [ ] UCP checkout: <5s end-to-end

- [ ] **Caching**
  - [ ] Cache MCP tool results (e.g., product catalog valid for 1 hour)
  - [ ] Cache Agent Cards (A2A) for 24 hours
  - [ ] Use CDN for A2UI component definitions

- [ ] **Parallel Execution**
  - [ ] Use ADK's `ParallelAgent` for independent tasks
  - [ ] Batch MCP requests where possible

- [ ] **Streaming**
  - [ ] Enable A2UI streaming (show progress indicators)
  - [ ] Stream LLM outputs (show partial responses)

---

### **Monitoring & Alerting**

- [ ] **Metrics to Track**
  - [ ] Agent success rate (% of requests completed without errors)
  - [ ] Latency (p50, p95, p99 for each component)
  - [ ] Cost per request (LLM tokens, MCP calls)
  - [ ] User satisfaction (thumbs up/down, Net Promoter Score)

- [ ] **Alerts**
  - [ ] Alert if success rate drops below 95%
  - [ ] Alert if p95 latency >10s
  - [ ] Alert if daily cost exceeds budget

- [ ] **Dashboards**
  - [ ] Real-time agent activity (requests/sec, active sessions)
  - [ ] Error breakdown (by type: MCP failures, A2A timeouts, etc.)
  - [ ] User funnel (discovery → comparison → checkout)

**Recommended Stack**:
- **Tracing**: OpenTelemetry + Jaeger (trace multi-agent workflows)
- **Metrics**: Prometheus + Grafana
- **Logs**: Cloud Logging + BigQuery (for analytics)

---

## 4. User Experience

### **Transparency & Explainability**

- [ ] **Reasoning Traces**
  - [ ] Show why agent made a decision ("I chose Flight A because it's cheapest and fastest")
  - [ ] Expose agent's thought process (ADK's event log)
  - [ ] Cite sources ("According to Google Maps, traffic is heavy")

- [ ] **Progress Indicators**
  - [ ] Use A2UI streaming to show status ("Searching flights... Comparing prices... Done")
  - [ ] Display spinner/skeleton while waiting for agent response

- [ ] **Error Messages**
  - [ ] User-friendly errors ("Sorry, I couldn't find flights. Try different dates?")
  - [ ] Include actionable next steps ("Contact support" or "Try again")

---

### **Fallback Experiences**

- [ ] **When Agents Fail**
  - [ ] Provide manual override (link to traditional web UI)
  - [ ] Offer human support (live chat, phone)
  - [ ] Save partial progress (don't lose user's work)

- [ ] **Accessibility**
  - [ ] A2UI components meet WCAG 2.1 AA standards
  - [ ] Screen reader support (proper ARIA labels)
  - [ ] Keyboard navigation (no mouse required)

---

### **User Control & Consent**

- [ ] **Opt-In by Default**
  - [ ] Users explicitly enable agent features (not auto-enabled)
  - [ ] Show onboarding tutorial (how agents work)

- [ ] **Granular Permissions**
  - [ ] Users can revoke tool access (e.g., "Stop reading my calendar")
  - [ ] Show active permissions in settings

- [ ] **Feedback Mechanisms**
  - [ ] Thumbs up/down on agent responses
  - [ ] "Report this response" button
  - [ ] Periodic satisfaction surveys

---

## 5. Testing & Evaluation

### **Pre-Deployment Testing**

- [ ] **Unit Tests**
  - [ ] Test each ADK agent in isolation
  - [ ] Validate A2UI component rendering
  - [ ] Mock MCP/A2A calls (don't hit production APIs)

- [ ] **Integration Tests**
  - [ ] Test end-to-end workflows (discovery → comparison → checkout)
  - [ ] Verify A2A delegation (orchestrator → sub-agents)
  - [ ] Test UCP payment flows (use sandbox/test mode)

- [ ] **LLM Evaluation**
  - [ ] Use ADK's evaluation framework
  - [ ] Test on diverse prompts (edge cases, ambiguous queries)
  - [ ] Measure hallucination rate (<5% target)

**Example Evaluation**:
```python
from google.adk.evaluation import Evaluator

eval = Evaluator(agent=shopping_agent)
results = eval.run([
    {"input": "Find cheap flights to Paris", "expected_action": "search_flights"},
    {"input": "Buy the cheapest option", "expected_action": "checkout"}
])
print(f"Accuracy: {results.accuracy}")  # >95%
```

---

### **Staged Rollout**

- [ ] **Phase 1: Internal Beta**
  - [ ] Deploy to employees only
  - [ ] Collect feedback via surveys
  - [ ] Fix critical bugs

- [ ] **Phase 2: Limited Public Beta**
  - [ ] 5-10% of users
  - [ ] Monitor metrics closely
  - [ ] Implement feature flags (can disable if issues arise)

- [ ] **Phase 3: General Availability**
  - [ ] 100% rollout
  - [ ] Continue monitoring; iterate based on feedback

---

## 6. Compliance & Legal

### **Data Governance**

- [ ] **Data Classification**
  - [ ] Label data by sensitivity (public, internal, confidential)
  - [ ] Restrict agents from accessing confidential data (unless authorized)

- [ ] **Audit Logging**
  - [ ] Log all agent actions (who, what, when, why)
  - [ ] Store logs for ≥1 year (compliance requirement)
  - [ ] Enable tamper-proof logging (write-once storage)

- [ ] **Data Residency**
  - [ ] Ensure data stays in required region (e.g., EU data in EU datacenters)
  - [ ] Use regional MCP servers (e.g., `europe-west1.mcp.googleapis.com`)

---

### **Terms of Service & Privacy**

- [ ] **User Agreements**
  - [ ] Terms of Service clearly state agent capabilities/limitations
  - [ ] Privacy Policy explains data usage (what agents access, how long stored)

- [ ] **GDPR/CCPA Compliance**
  - [ ] Right to access: Users can export agent conversation history
  - [ ] Right to deletion: Users can delete all data
  - [ ] Right to rectification: Users can correct incorrect data

---

## 7. Deployment Checklist

### **Pre-Launch**

- [ ] Security review completed (penetration testing, vulnerability scan)
- [ ] Load testing passed (system handles 10x expected traffic)
- [ ] Disaster recovery plan documented (how to rollback)
- [ ] On-call rotation scheduled (24/7 support for first 2 weeks)

### **Launch Day**

- [ ] Monitor dashboards (success rate, latency, errors)
- [ ] Check alert thresholds (no false positives)
- [ ] Prepare incident response runbook (how to handle outages)

### **Post-Launch**

- [ ] Review metrics daily (first week)
- [ ] Conduct retrospective (what went well, what didn't)
- [ ] Iterate based on user feedback

---

## Example: Completed Checklist for Shopping Agent

**Product**: Coffee machine shopping agent (from Product Journey 1)

✅ **Trust & Security**
- OAuth login required
- IAM policies limit MCP access (BigQuery read-only, Maps read-only)
- Payment tokens encrypted (PCI-DSS compliant)

✅ **Safety & Governance**
- Grounded in BigQuery product data (no hallucinated prices)
- Payments >$200 require 2FA confirmation
- Content filtered (no harmful outputs)

✅ **Reliability & Performance**
- p95 latency: 4.2s (target: <5s) ✅
- Success rate: 97% (target: >95%) ✅
- Circuit breaker enabled (after 3 MCP failures)

✅ **User Experience**
- A2UI shows progress ("Searching... Comparing... Done")
- Manual fallback (link to Best Buy website)
- Accessible (WCAG 2.1 AA compliant)

✅ **Testing**
- Unit tests: 100% coverage
- Integration tests: 25 scenarios passed
- Load test: Handled 1,000 concurrent users

✅ **Compliance**
- GDPR-compliant (users can export/delete data)
- Audit logs enabled (stored for 2 years)
- Privacy policy updated (agent data usage disclosed)

---

## Sources

This checklist is based on:
- **Google Cloud Best Practices**: https://cloud.google.com/architecture/framework
- **OWASP AI Security**: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- **PCI-DSS Requirements**: https://www.pcisecuritystandards.org/
- **WCAG 2.1 Accessibility**: https://www.w3.org/WAI/WCAG21/quickref/

---

**Last Updated**: January 16, 2026  
**Use This Checklist**: Before every production deployment of agent systems