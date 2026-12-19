# Agents

- `agentRegistry.ts` registers available agents.
- `orchestrator.ts` routes user requests to the right agent.
- `agentTools.ts` defines the tools agents can call.
- The `parse*` helpers in `orchestrator.ts` read weight, height, age, gender and goal from a query.
- UI: `AgentWorkspace` and `FloatingAgentChat`.
