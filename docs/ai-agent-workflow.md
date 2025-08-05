# AI Agent-Driven Workflow in Visual Studio Code

This living document describes the general process and best practices for working with AI agents (such as Roo Code or Copilot) in Visual Studio Code (VSCode), leveraging Model Context Protocol (MCP) tools and servers for research, planning, coding, and review.

---

## Prerequisites

- **Visual Studio Code** installed.
- An **AI agent extension** (e.g., Roo Code, GitHub Copilot) or access to an agent via MCP.
- (Optional but recommended) **MCP servers** configured for research, search, or other context-aware tools (e.g., Brave Search).

---

## General Workflow

### 1. Provide Clear Context

- Start by giving the agent a detailed description of the task, including goals, constraints, and any relevant background.
- If research is needed, use MCP tools (e.g., Brave Search) to gather information and enrich the context.
- The quality of the context directly impacts the quality of the agent’s output.

### 2. Plan the Task

- Instruct the agent to break down the task into actionable steps or a checklist.
- Review and refine the plan as needed before execution.
- Planning helps the agent (and the user) understand the workflow and anticipate dependencies.

### 3. Execute Step by Step

- Ask the agent to carry out the plan incrementally, one step at a time.
- After each step, review the output, suggest improvements, or request changes as needed.
- This iterative approach allows for partial reviews, corrections, and learning.

### 4. Final Review

- Once all steps are complete, perform a comprehensive review of the results.
- For code, this may include code review, testing, and validation.
- For documents, review structure, clarity, and completeness.

---

## Intermediate Steps and Tools

- The process may involve:
  - Researching information (using MCP servers or web search tools)
  - Creating or editing files
  - Installing libraries or dependencies
  - Looking up references or documentation
  - Performing preliminary analysis or design
  - Using the browser or other MCP tools for validation or exploration

- The agent can dynamically adapt its tools and workflow based on the context and project state.

---

## Best Practices

- **Context is Key:** The more precise and comprehensive the context, the better the agent’s performance.
- **Leverage MCP Tools:** Use MCP servers for research, search, and context enrichment.
- **Iterative Planning:** Always start with a plan and update it as the task evolves.
- **Incremental Execution:** Work step by step, reviewing and improving at each stage.
- **Collaborative Review:** Treat the agent as a collaborator—review, question, and refine its output.
- **Document Everything:** Keep a log of decisions, changes, and outcomes for transparency and learning.

---

## Future Updates

This document will be updated as new tools, workflows, and best practices emerge. Contributions and suggestions are welcome.
