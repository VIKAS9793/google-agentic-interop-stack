# Contributing to Google Agentic Interoperability Stack Knowledge Base

Thank you for your interest in improving this educational research project!

---

## 🎯 Project Philosophy

This knowledge base follows strict principles:

1. **No Hallucinations**: Every factual claim must be sourced from official documentation
2. **Clarity First**: Write for both technical and non-technical audiences
3. **Honest Uncertainty**: Mark unverified information as "Not confirmed in official documentation"
4. **Source Priority**: Official docs > Official GitHub > Official blogs > Community sources

---

## 🤝 How to Contribute

### Reporting Inaccuracies

If you find factual errors:

1. **Open an Issue** with:
   - Document name and section
   - Incorrect statement (quote it)
   - Correct information with source link
   - Why it matters (impact on readers)

**Example**:
```
Document: docs/components/adk.md
Section: "Multi-Agent Patterns"
Issue: States ADK supports 4 patterns, but official docs show 5
Source: https://google.github.io/adk-docs/patterns
Impact: Developers may miss the "Conditional" pattern
```

### Suggesting Improvements

For clarifications or additional analysis:

1. **Open an Issue** with:
   - What's unclear or missing
   - Suggested improvement
   - Target audience (PMs, engineers, executives)
   - Optional: Draft text

**Example**:
```
Suggestion: Add cost comparison table in Reference Architecture
Audience: Engineering leaders evaluating build vs. buy
Draft: [attach markdown snippet]
```

### Sharing Real-World Use Cases

Have you used these technologies in production?

1. **Open an Issue** with:
   - Company/project (can be anonymized)
   - Which components you used (ADK, MCP, A2A, etc.)
   - Use case description
   - Lessons learned (what worked, what didn't)
   - Metrics (if shareable)

**We may feature your case study** (with permission) in Product Journeys!

---

## ✅ Contribution Guidelines

### What We Accept

- ✅ **Corrections** backed by official sources
- ✅ **Clarifications** that improve readability
- ✅ **Additional diagrams** (Mermaid format)
- ✅ **Real-world examples** with verifiable details
- ✅ **Updated metrics** (if official numbers change)

### What We Don't Accept

- ❌ **Speculative content** (e.g., "Google will probably add X feature")
- ❌ **Marketing language** (e.g., "revolutionary," "game-changing")
- ❌ **Unverified claims** (e.g., "Most developers prefer ADK over Swarm")
- ❌ **Promotional content** (e.g., "Use our consulting service")

---

## 📝 Writing Style Guide

### Tone

- **Hybrid**: Understandable for PMs, actionable for engineers
- **Honest**: Acknowledge limitations and unknowns
- **Practical**: Focus on "so what?" and "now what?"

### Structure (Every Document Section)

1. **Plain-English Summary**: What is this?
2. **Product Value / "So What?"**: Why does it matter?
3. **Technical Breakdown**: How does it work?
4. **End-to-End Workflow Example**: Show it in action
5. **Risks / Open Questions**: What are the caveats?
6. **Sources**: Where did this information come from?

### Terminology

- ✅ Use: "ecosystem-like interconnection," "interoperability stack"
- ❌ Avoid: "Google Agentic Ecosystem" (as if it's an official product name)
- ✅ Clarify: "MCP (Model Context Protocol) is an open standard created by Anthropic. Google provides official MCP server implementations."

### Formatting

- Use **short paragraphs** (3-4 lines max)
- Use **bullet points** for lists
- Use **tables** for comparisons
- Use **Mermaid diagrams** for architecture
- Use **code blocks** for examples
- Use **alerts** (GitHub-style) for critical info:

```markdown
> [!IMPORTANT]
> This is critical information.

> [!WARNING]
> This could cause issues.

> [!NOTE]
> Additional context.
```

---

## 🔍 Source Verification Process

Before submitting a contribution:

1. **Find Official Source**:
   - Google official docs (google.github.io, cloud.google.com, developers.google.com)
   - Official GitHub repos (github.com/google/*)
   - Official blogs (developers.googleblog.com, cloud.google.com/blog)
   - Linux Foundation announcements (for A2A, MCP)

2. **Verify Freshness**:
   - Check publication date (prefer 2024-2026)
   - Mark older sources as "historical"

3. **Quote Accurately**:
   - Use short excerpts (not entire paragraphs)
   - Link to source (not just domain)

4. **Mark Uncertainty**:
   - If you can't verify: "Not confirmed in official documentation."
   - If it's your analysis: "Based on [source], this suggests..."

---

## 🛠️ Technical Contributions

### Updating Diagrams

We use **Mermaid** for all diagrams. To update:

1. Edit the Mermaid code block in the markdown file
2. Test rendering at [mermaid.live](https://mermaid.live/)
3. Ensure labels are quoted if they contain special characters:
   ```mermaid
   graph LR
       A["Label (with parens)"]
   ```

### Adding Code Examples

- Use **real, runnable code** (not pseudocode)
- Include **language identifier** in code blocks
- Add **comments** explaining non-obvious parts
- Test code before submitting (if applicable)

**Example**:
````markdown
```python
from google.adk import Agent

# Define a simple agent with one tool
agent = Agent(
    name="WeatherBot",
    model="gemini-2.5-flash",
    tools=[get_weather],  # Custom tool (defined elsewhere)
    instruction="Help users check weather."
)
```
````

---

## 📋 Pull Request Process

> **Note**: This is a personal research project. Direct PRs are not currently accepted. Please open an issue first to discuss your contribution.

If PRs are enabled in the future:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b fix/adk-pattern-count`
3. **Make your changes** (follow style guide)
4. **Add sources** (update Sources section)
5. **Test links** (ensure all markdown links work)
6. **Submit PR** with:
   - Clear description of changes
   - Links to official sources
   - Why this improves the knowledge base

---

## 🏆 Recognition

Contributors who provide valuable corrections or additions will be acknowledged in:

- **CONTRIBUTORS.md** (if we create one)
- **Document footer** (for major contributions)
- **GitHub Releases** (for version updates)

---

## 📧 Contact

Have questions about contributing?

- **Email**: vikassahani17@gmail.com
- **GitHub Issues**: [Open an issue](https://github.com/VIKAS9793/VIKAS9793.github.io/issues)

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License (same as this project).

---

**Thank you for helping improve this knowledge base!**

---

**Maintained by**: Vikas Sahani  
**Last Updated**: January 16, 2026
