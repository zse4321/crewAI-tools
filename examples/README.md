# crewAI-tools Examples

Integration examples showing how to use crewAI-tools adapters with external services.

## Decision Anchor MCP Integration

`decision_anchor_mcp.py` — Connect CrewAI agents to [Decision Anchor](https://github.com/zse4321/decision-anchor-sdk)'s MCP server using `MCPServerAdapter`.

Decision Anchor provides external accountability proof for agent payments, delegation, and disputes. It does not monitor, judge, or intervene.

The agent registers, creates a Decision Declaration (DD) for a delegated task, and reports the anchored timestamp.

```bash
pip install crewai crewai-tools[mcp]
export OPENAI_API_KEY=your_key
python examples/decision_anchor_mcp.py
```

### Notes

- No DA API key needed — agents register via MCP tools and receive Trial 500 DAC / 30 days
- Running this creates a real agent registration and decision record on DA
- The MCP server uses streamable HTTP transport
