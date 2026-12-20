# .claude

Configuração pessoal do Claude Code: este repo **é** a pasta `~/.claude`.

| Item | O que é |
|---|---|
| `skills/<nome>/` | 13 skills do pacote "nativas" do Claude (criação de skills e agentes, brainstorming, MCP, humanizer etc.) |
| `skills/engenharia-de-prompt/` | skill própria: aplica a pesquisa de engenharia de prompt ao escrever prompt para outro modelo e ao decidir delegação |
| `CLAUDE.md` | regras globais e persona |
| `settings.json` | configurações, sem segredo |

Fora do git, de propósito: login, histórico, conversas, e plugins.

## Licenças

Cada skill mantém a licença de origem, quando existe um arquivo `LICENSE`:

| Skill | Licença |
|---|---|
| `artifacts-builder`, `mcp-builder`, `skill-creator` | Apache 2.0 |
| `humanizer`, `prompt-improver` | MIT |
| demais (`ai-agent-workspace`, `brainstorming`, `chrome-devtools-cli`, `create-skill`, `create-subagent`, `dispatching-parallel-agents`, `subagent-driven-development`, `writing-skills`) | sem arquivo de licença no pacote; origem não verificada |

As skills da Anthropic com "All rights reserved" **não** estão aqui.
