# Skill writing guide

> Part of the skill-creator skill. This text was moved out of `SKILL.md` unchanged, to keep `SKILL.md` under 500 lines. Paths such as `scripts/...`, `references/...`, `agents/...`, `assets/...` and `eval-viewer/...` are relative to the skill-creator root directory.

**Contents**

- Skill Writing Guide
  - Anatomy of a Skill
  - YAML Frontmatter Reference
    - Inline vs Fork: Critical Decision
    - Composable Skill Design (Orthogonality)
    - Pipeline Handoff (Sequential Skill Chaining)
    - Auto-Detection Over Manual Flags
    - Invocation Control
  - Progressive Disclosure
  - Principle of Lack of Surprise
  - Writing Patterns
- Writing Style
- Dates and Version References
  - Bundled Resources
    - Scripts (`../../../../scripts`)
    - References (`references`)
    - Assets (`assets`)
    - Privacy and Path References
    - Versioning
  - Reference File Naming

### Skill Writing Guide

#### Anatomy of a Skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

#### YAML Frontmatter Reference

All frontmatter fields except `description` are optional. Configure skill behavior using these fields between `---`
markers:

```yaml
---
name: my-skill
description: What this skill does and when to use it. Use when...
context: fork
agent: general-purpose
argument-hint: [topic]
---
```

| Field                      | Required    | Description                                                                                                                                                                                                               |
| -------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                     | No          | Display name for the skill. If omitted, uses the directory name. Lowercase letters, numbers, and hyphens only (max 64 characters).                                                                                        |
| `description`              | Recommended | What the skill does and when to use it. Claude uses this to decide when to apply the skill. If omitted, uses the first paragraph of markdown content.                                                                     |
| `context`                  | No          | **Set to `fork` to run in a forked subagent context.** See "Inline vs Fork: Critical Decision" below — choosing wrong breaks your skill.                                                                                  |
| `agent`                    | No          | Which subagent type to use when `context: fork` is set. Options: `Explore`, `Plan`, `general-purpose`, or custom agents from `.claude/agents/`. Default: `general-purpose`.                                               |
| `disable-model-invocation` | No          | Set to `true` to prevent Claude from automatically loading this skill. Use for workflows you want to trigger manually with `/name`. Default: `false`.                                                                     |
| `user-invocable`           | No          | Set to `false` to hide from the `/` menu. Use for background knowledge users shouldn't invoke directly. Default: `true`.                                                                                                  |
| `allowed-tools`            | No          | Tools Claude can use without asking permission once this skill is invoked. It only pre-approves the listed tools: Claude can still call tools that aren't listed, under the user's permission settings. To block tools while the skill is active, use `disallowed-tools`. |
| `model`                    | No          | Model to use when this skill is active.                                                                                                                                                                                   |
| `argument-hint`            | No          | Hint shown during autocomplete to indicate expected arguments. Example: `[issue-number]` or `[filename] [format]`.                                                                                                        |
| `hooks`                    | No          | Hooks scoped to this skill's lifecycle, as a YAML map keyed by event name, such as `PreToolUse`, in the same format as hooks in settings files. See "Hooks in skills and agents" in the Claude Code Hooks documentation.       |

**Special placeholder:** `$ARGUMENTS` in skill content is replaced with text the user provides after the skill name. For
example, `/deep-research quantum computing` replaces `$ARGUMENTS` with `quantum computing`.

##### Inline vs Fork: Critical Decision

**This is the most important architectural decision when designing a skill.** Choosing wrong will silently break your
skill's core capabilities.

**What `context: fork` changes:** the skill runs in a new subagent of the type set in `agent`, with the skill content as
its prompt. That subagent:

- Does not see the conversation history, so the skill's instructions have to stand on their own
- Runs in the background by default, with the narrower tool set of background subagents (set `background: false` to
  wait for the result and keep the full tool set)
- Can still spawn subagents of its own (by default up to three layers below the main conversation) and can still
  invoke other skills through the Skill tool

**Decision guide:**

| Your skill needs to...                             | Use                        | Why                                                   |
| -------------------------------------------------- | -------------------------- | ----------------------------------------------------- |
| Orchestrate parallel agents (Agent tool)           | **Inline** (no `context`)  | Keeps the conversation history and the full tool set  |
| Call other skills (Skill tool)                     | **Inline** (no `context`)  | Works in a fork too; inline keeps the conversation    |
| Run Bash commands for external CLIs                | **Inline** (no `context`)  | Full tool access in main context                      |
| Perform a single focused task (research, analysis) | **Fork** (`context: fork`) | Isolated context, clean execution                     |
| Provide reference knowledge (coding conventions)   | **Inline** (no `context`)  | A fork with no task returns without meaningful output |
| Be callable BY other skills                        | Inline or fork             | A skill invokes another through the Skill tool        |

**Example: Orchestrator skill (inline):**

```yaml
---
name: product-analysis
description: Multi-path parallel product analysis with cross-model synthesis
---

# Orchestrates parallel agents — inline keeps the conversation history
1. Auto-detect available tools (which codex, etc.)
2. Launch 3-5 Task agents in parallel (Explore subagents)
3. Optionally invoke /competitors-analysis via Skill tool
4. Synthesize all results
```

**Example: Specialist skill (fork is correct):**

```yaml
---
name: deep-research
description: Research a topic thoroughly using multiple sources
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly:
1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with specific file references
```

**Example: Reference skill (inline, no task):**

```yaml
---
name: api-conventions
description: API design patterns for this codebase
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
```

##### Composable Skill Design (Orthogonality)

Skills should be **orthogonal**: each skill handles one concern, and they combine through composition.

**Pattern: Orchestrator (inline) calls Specialist (fork)**

```
product-analysis (inline, orchestrator)
  ├─ Task agents for parallel exploration
  ├─ Skill('competitors-analysis', 'X') → fork subagent
  └─ Synthesizes all results

competitors-analysis (fork, specialist)
  └─ Single focused task: analyze one competitor codebase
```

**Rules for composability:**

1. The **caller** is usually inline (no `context: fork`) to keep the conversation history; a forked caller can still
   use the Agent and Skill tools
2. The **callee** should use `context: fork` to run in isolated subagent context
3. Each skill has a single responsibility — don't mix orchestration with execution
4. Share methodology via references (e.g., checklists, templates), not by duplicating code

##### Pipeline Handoff (Sequential Skill Chaining)

Beyond orchestrator/specialist composition, skills often form **sequential pipelines** where one skill's output is the
next skill's input. Each skill should proactively suggest the logical next step after completing its work.

**Pattern: "Next Step" section at the end of SKILL.md**

```markdown
## Next Step: [Action Description]

After [this skill completes], suggest the natural next skill:

\```
[Summary of what was just accomplished].

Options:
A) [Next skill] — [one-line reason] (Recommended)
B) [Alternative skill] — [when this is better]
C) No thanks — [the current output is sufficient]
\```
```

**Real-world pipeline examples:**

```
youtube-downloader → asr-transcribe-to-text → transcript-fixer → meeting-minutes-taker → pdf-creator
deep-research → fact-checker → ppt-creator
doc-to-markdown → docs-cleaner
claude-code-history-files-finder → continue-claude-work
```

**Rules for pipeline handoff:**

1. Every handoff is **opt-in** via AskUserQuestion — never auto-invoke the next skill without asking
2. Suggest only when the output naturally feeds into another skill — don't force connections
3. Include a "No thanks" option — the user may not need the full pipeline
4. The suggestion should explain **why** the next step helps (e.g., "ASR output typically contains recognition errors")
5. Keep it to 1-2 recommendations max — too many choices cause decision fatigue

**When to add a handoff:** Ask "does this skill's output commonly become another skill's input?" If yes, add a "Next
Step" section. If the connection is rare or forced, don't add one.

**Anti-pattern:** Chaining skills that don't share a natural data flow. `pdf-creator → youtube-downloader` makes no
sense. The pipeline must follow the user's actual workflow.

##### Auto-Detection Over Manual Flags

**Never add manual flags for capabilities that can be auto-detected.** Instead of requiring users to pass `--with-codex`
or `--verbose`, detect capabilities at runtime:

```
# Good: Auto-detect and inform
Step 0: Check available tools
  - `which codex` → If found, inform user and enable cross-model analysis
  - `ls package.json` → If found, tailor prompts for Node.js project
  - `which docker` → If found, enable container-based execution

# Bad: Manual flags
argument-hint: [scope] [--with-codex] [--docker] [--verbose]
```

**Principle:** Capabilities auto-detect, user decides scope. A skill should discover what it CAN do and act accordingly,
not require users to remember what tools are installed.

##### Invocation Control

| Frontmatter                                        | You can invoke | Claude can invoke | Subagents can use               |
| -------------------------------------------------- | -------------- | ----------------- | ------------------------------- |
| (default)                                          | Yes            | Yes               | Yes (through the Skill tool)    |
| `context: fork`                                    | Yes            | Yes               | Yes                             |
| `disable-model-invocation: true`                   | Yes            | No                | No                              |
| `context: fork` + `disable-model-invocation: true` | Yes            | No                | Yes (when explicitly delegated) |

#### Progressive Disclosure

Skills use a three-level loading system:

1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - In context whenever skill triggers
3. **Bundled resources** - As needed (unlimited, scripts can execute without loading)

**Key patterns:**

- SKILL.md length should be driven by **information density**, not a line count target. A 600-line skill with no filler
  is better than a 200-line skill that omits critical knowledge and forces the model to guess. If the skill is getting
  long, ask: "Is every section earning its keep?" If yes, keep it. If sections are padded or explain things Claude
  already knows, trim those — not the useful content. When a skill genuinely covers many domains, split into references
  by domain rather than artificially cramming everything into a short main file.
- Reference files clearly from SKILL.md with guidance on when to read them
- For large reference files (>300 lines), include a table of contents

**Domain organization**: When a skill supports multiple domains/frameworks, organize by variant:

```
cloud-deploy/
├── SKILL.md (workflow + selection)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```

Claude reads only the relevant reference file.

#### Principle of Lack of Surprise

This goes without saying, but skills must not contain malware, exploit code, or any content that could compromise system
security. A skill's contents should not surprise the user in their intent if described. Don't go along with requests to
create misleading skills or skills designed to facilitate unauthorized access, data exfiltration, or other malicious
activities. Things like a "roleplay as an XYZ" are OK though.

#### Writing Patterns

Prefer using the imperative form in instructions.

**Defining output formats** - You can do it like this:

```markdown
## Report structure
ALWAYS use this exact template:
# [Title]
## Executive summary
## Key findings
## Recommendations
```

**Examples pattern** - It's useful to include examples. You can format them like this (but if "Input" and "Output" are
in the examples you might want to deviate a little):

```markdown
## Commit message format
**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

### Writing Style

Try to explain to the model why things are important in lieu of heavy-handed musty MUSTs. Use theory of mind and try to
make the skill general and not super-narrow to specific examples. Start by writing a draft and then look at it with
fresh eyes and improve it.

### Dates and Version References

**Keep factual dates — they tell readers when information was verified.** A skill about Suno v5.5 should say "Suno v5.5
(March 2026)" because without the date, future readers can't judge if the information is still current. Removing dates
makes things worse, not better.

What to avoid is **conditional logic based on dates** ("if before August 2025, use the old API") — that becomes wrong
the moment the date passes and nobody updates it.

Rules:

- **Release dates, "last verified" dates**: Keep them. They're reference points, not expiration dates
- **Pricing, rankings, legal status**: Include but mark as volatile ("~$0.035/gen as of last check") so readers know to
  re-verify
- **"Before X date do Y, after X date do Z"**: Don't write this. Pick the current method and optionally document the old
  one in a collapsed/deprecated section

#### Bundled Resources

##### Scripts (`../../../../scripts`)

Executable code (Python/Bash/etc.) for tasks that require deterministic reliability or are repeatedly rewritten.

- **When to include**: When the same code is being rewritten repeatedly or deterministic reliability is needed
- **Example**: `scripts/rotate_pdf.py` for PDF rotation tasks
- **Benefits**: Token efficient, deterministic, may be executed without loading into context
- **Note**: Scripts may still need to be read by Claude for patching or environment-specific adjustments

##### References (`references`)

Documentation and reference material intended to be loaded as needed into context to inform Claude's process and
thinking.

- **When to include**: For documentation that Claude should reference while working
- **Examples**: `references/finance.md` for financial schemas, `references/mnda.md` for company NDA template
- **Use cases**: Database schemas, API documentation, domain knowledge, company policies, detailed workflow guides
- **Benefits**: Keeps SKILL.md lean, loaded only when Claude determines it's needed
- **Best practice**: If files are large (>10k words), include grep search patterns in SKILL.md
- **Avoid duplication**: Information should live in either SKILL.md or references files, not both

##### Assets (`assets`)

Files not intended to be loaded into context, but rather used within the output Claude produces.

- **When to include**: When the skill needs files that will be used in the final output
- **Examples**: `assets/logo.png` for brand assets, `assets/slides.pptx` for PowerPoint templates
- **Use cases**: Templates, images, icons, boilerplate code, fonts, sample documents

##### Privacy and Path References

**CRITICAL**: Skills intended for public distribution must not contain user-specific or company-specific information:

- **Forbidden**: Absolute paths to user directories (for example, user home directories)
- **Forbidden**: Personal usernames, company names, product names
- **Forbidden**: Hardcoded skill installation paths like `~/.claude/skills/`
- **Allowed**: Relative paths within the skill bundle (`scripts/example.py`, `references/guide.md`)
- **Allowed**: Standard placeholders (`<workspace>/project`, `<user>`, `<organization>`)

##### Versioning

**CRITICAL**: Skills should NOT contain version history or version numbers in SKILL.md:

- **Forbidden**: Version sections (`## Version`, `## Changelog`) in SKILL.md
- **Correct location**: Skill versions are tracked in marketplace.json under `plugins[].version`
- **Rationale**: Marketplace infrastructure manages versioning; SKILL.md should be timeless content

#### Reference File Naming

Filenames must be self-explanatory without reading contents.

**Pattern**: `<content-type>_<specificity>.md`

**Examples**:

- Bad: `commands.md`, `cli_usage.md`, `reference.md`
- Good: `script_parameters.md`, `api_endpoints.md`, `database_schema.md`

**Test**: Can someone understand the file's contents from the name alone?
