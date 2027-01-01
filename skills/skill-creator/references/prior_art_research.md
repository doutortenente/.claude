# Prior art research

> Part of the skill-creator skill. This text was moved out of `SKILL.md` unchanged, to keep `SKILL.md` under 500 lines. Paths such as `scripts/...`, `references/...`, `agents/...`, `assets/...` and `eval-viewer/...` are relative to the skill-creator root directory.

### Prior Art Research (Do Not Skip)

The user's private methodology — their domain rules, workflow decisions, competitive edge — is what makes a skill
valuable. No public repo can provide that. But the user shouldn't waste time reinventing infrastructure (API clients,
auth flows, rate limiting) when mature tools exist. Prior art research finds building blocks for the infrastructure
layer so the skill can focus on encoding the user's unique methodology.

**Search these channels in order** (use subagents for 4-8 in parallel):

| Priority | Channel                        | What to search                                                                    | How                                                                                                                 |
| -------- | ------------------------------ | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 1        | **Conversation history**       | User's proven workflows, verified API patterns, corrections made during debugging | Grep recent conversations for the service/API name                                                                  |
| 2        | **Local documents & SOPs**     | User's private methodology, runbooks, existing skills                             | Search project directory, `~/.claude/CLAUDE.md`, `~/.claude/references/`                                            |
| 3        | **Installed plugins & MCPs**   | Already-integrated tools                                                          | Check `~/.claude/plugins/`, parse `installed_plugins.json`; check `~/.claude.json` for configured MCP servers       |
| 4        | **skills.sh**                  | Community skills                                                                  | `WebFetch https://skills.sh/?q=<keyword>`                                                                           |
| 5        | **Anthropic official plugins** | Official/partner plugins                                                          | `WebFetch https://github.com/anthropics/claude-plugins-official/tree/main/plugins` and `external_plugins` directory |
| 6        | **MCP servers on GitHub**      | Existing MCP servers for the same API                                             | `WebSearch "<service-name> MCP server site:github.com"`                                                             |
| 7        | **Official API docs**          | The target service's own documentation                                            | `WebSearch "<service-name> API documentation"` or `WebFetch` the docs URL                                           |
| 8        | **npm / PyPI**                 | SDK or CLI packages                                                               | `npm search <keyword>` or `curl https://pypi.org/pypi/<name>/json`                                                  |

Channels 1-3 surface the user's own proven patterns and existing integrations. Channels 4-8 find public infrastructure.
The user's private SOP always takes precedence — public tools are building blocks, not replacements. In competitive
domains (finance, trading, proprietary operations), the valuable methodology will never be public.

**If a public MCP server or skill is found, clone it and verify — don't trust the README:**

1. **Read the actual source code** — many projects have polished READMEs on hollow codebases
2. **Verify auth method** — does it match how the API actually authenticates? (X-Api-Key headers vs Bearer vs OAuth —
   many get this wrong)
3. **Check test coverage** — zero tests = prototype, not production-grade
4. **Check maintenance** — last commit date, open issue count, response to bug reports
5. **Check environment compatibility** — proxy/network assumptions, hardcoded DNS/IPs, region locks
6. **Check license** — MIT/Apache is fine; GPL/SSPL may conflict with proprietary use
7. **Check dependency weight** — huge dependency trees create conflict and security surface

**Decision matrix:**

| Finding                                   | Action                                                                                                                                         |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Mature MCP/SDK handles the infrastructure | **Adopt it, build on top** — install the MCP, then build the skill as a workflow layer encoding the user's methodology                         |
| Partial MCP or SDK exists                 | **Extend** — use for infrastructure, fill gaps in the skill                                                                                    |
| Public skill covers the same domain       | **Use for structural inspiration only** — public skills in competitive domains are generic by definition. The user's edge is their private SOP |
| Nothing public exists                     | **Build from scratch** — validate API access patterns work (auth, endpoints, proxy) before writing the full skill                              |
| Integration cost > build cost             | **Build it** — a 2-hour custom implementation you own beats a "mature" tool with integration friction and upstream risk                        |

After research completes, present findings via **AskUserQuestion**:

```
Research complete for "[skill-name]". Here's what I found:

[1-2 sentence summary of what exists publicly]

RECOMMENDATION: [ADOPT / EXTEND / BUILD] because [one-line reason]

Options:
A) Adopt [tool/MCP X] for infrastructure, build methodology layer on top (Recommended)
B) Extend [partial tool Y] — use what works, fill gaps in the skill
C) Build from scratch — nothing found matches well enough
D) Show me the detailed findings before I decide
```

When in doubt, bias toward adopting mature infrastructure for the plumbing layer and building custom logic for the
methodology layer — that's where the value lives.
