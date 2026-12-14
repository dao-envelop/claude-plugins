# Envelop plugins for Claude

A Claude Code plugin marketplace from [Envelop](https://envelop.is).

```
/plugin marketplace add dao-envelop/claude-plugins
```

| Plugin | What it does | Install |
|---|---|---|
| `unisafe-insight` | Read-only data on [unisafe](https://unisafe.envelop.is) Uniswap v4 LP managers: which managers a wallet owns, their operators, position history and collected fees, Think Tank strategies. No keys, no transactions, no payments. Source: [dao-envelop/unisafe-plugin](https://github.com/dao-envelop/unisafe-plugin). | `/plugin install unisafe-insight@envelop` |
| `unisafe` | The full operator plugin: the `envelop-mcp-lp` skill, the hosted server (history, pool ranking, move suggestions, the cloud executor) and the local MCP operator server that signs allocate, recenter, move, claim and reinvest. The operator can never withdraw funds. | `/plugin install unisafe@envelop` |

`unisafe-insight` is also published in the Anthropic plugin directory; its read-only server is the [unisafe connector](https://claude.ai/directory/connectors/unisafe).
Documentation for agents: https://unisafe.envelop.is/agents. Support: tech@niftsy.io.
