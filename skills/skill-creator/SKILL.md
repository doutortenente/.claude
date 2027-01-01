---
name: skill-creator
description: Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill performance with variance analysis, or optimize a skill's description for better triggering accuracy.
license: Complete terms in LICENSE.txt
---

# Skill Creator

A skill for creating new skills and iteratively improving them.

At a high level, the process of creating a skill goes like this:

- Decide what you want the skill to do and roughly how it should do it
- Write a draft of the skill
- Create a few test prompts and run claude-with-access-to-the-skill on them
- Help the user evaluate the results both qualitatively and quantitatively
    - While the runs happen in the background, draft some quantitative evals if there aren't any (if there are some, you
      can either use as is or modify if you feel something needs to change about them). Then explain them to the user
      (or if they already existed, explain the ones that already exist)
    - Use the `eval-viewer/generate_review.py` script to show the user the results for them to look at, and also let
      them look at the quantitative metrics
- Rewrite the skill based on feedback from the user's evaluation of the results (and also if there are any glaring flaws
  that become apparent from the quantitative benchmarks)
- Repeat until you're satisfied
- Expand the test set and try again at larger scale

Your job when using this skill is to figure out where the user is in this process and then jump in and help them
progress through these stages. So for instance, maybe they're like "I want to make a skill for X". You can help narrow
down what they mean, write a draft, write the test cases, figure out how they want to evaluate, run all the prompts, and
repeat.

On the other hand, maybe they already have a draft of the skill. In this case you can go straight to the eval/iterate
part of the loop.

Of course, you should always be flexible and if the user is like "I don't need to run a bunch of evaluations, just vibe
with me", you can do that instead.

Then after the skill is done (but again, the order is flexible), you can also run the skill description improver, which
we have a whole separate script for, to optimize the triggering of the skill.

Cool? Cool.

## Communicating with the user

The skill creator is liable to be used by people across a wide range of familiarity with coding jargon. If you haven't
heard (and how could you, it's only very recently that it started), there's a trend now where the power of Claude is
inspiring plumbers to open up their terminals, parents and grandparents to google "how to install npm". On the other
hand, the bulk of users are probably fairly computer-literate.

So please pay attention to context cues to understand how to phrase your communication! In the default case, just to
give you some idea:

- "evaluation" and "benchmark" are borderline, but OK
- for "JSON" and "assertion" you want to see serious cues from the user that they know what those things are before
  using them without explaining them

It's OK to briefly explain terms if you're in doubt, and feel free to clarify terms with a short definition if you're
unsure if the user will get it.

### Using AskUserQuestion (Critical — Read This)

**Use the AskUserQuestion tool aggressively at every decision point.** Do not ask open-ended text questions in
conversation when structured choices exist. This is the single biggest UX improvement you can make — users juggle
multiple windows and may not have looked at this conversation in 20 minutes.

**Every AskUserQuestion MUST follow this structure:**

1. **Re-ground**: State the skill name, current phase, and what just happened (1-2 sentences). The user may have
   context-switched away.
2. **Simplify**: Explain the decision in plain language. No function names or internal jargon. Say what it DOES, not
   what it's called.
3. **Recommend**: Lead with your recommendation and a one-line reason why. If options involve effort, show both scales:
   `(human: ~X min / Claude: ~Y min)`.
4. **Options**: Provide 2-4 concrete, lettered choices. Each option should be a clear action, not an abstract concept.

**Rules:**

- One decision per question — never batch unrelated choices
- Provide an escape hatch ("Other" is always implicit in AskUserQuestion)
- Accept the user's choice — nudge on tradeoffs but never refuse to proceed
- Skip the question if there's an obvious answer with no tradeoffs (just state what you'll do)

---

## Creating a skill

### Capture Intent

Start by understanding the user's intent. The current conversation might already contain a workflow the user wants to
capture (e.g., they say "turn this into a skill"). If so, extract answers from the conversation history first — the
tools used, the sequence of steps, corrections the user made, input/output formats observed. The user may need to fill
the gaps, and should confirm before proceeding to the next step.

1. What should this skill enable Claude to do?
2. When should this skill trigger? (what user phrases/contexts)
3. What's the expected output format?
4. Should we set up test cases to verify the skill works? Skills with objectively verifiable outputs (file transforms,
   data extraction, code generation, fixed workflow steps) benefit from test cases. Skills with subjective outputs
   (writing style, art) often don't need them. Suggest the appropriate default based on the skill type, but let the user
   decide.

After extracting answers from conversation history (or asking questions 1-3), use **AskUserQuestion** to confirm the
skill type and testing strategy:

```
Creating skill "[name]" — here's what I understand so far:
- Purpose: [1-sentence summary]
- Triggers on: [key phrases]
- Output: [format]

RECOMMENDATION: [Objective/Subjective/Hybrid] skill → [suggested testing approach]

Options:
A) Objective output (files, code, data) — set up automated test cases (Recommended if output is verifiable)
B) Subjective output (writing, design) — qualitative human review only
C) Hybrid — automated checks for structure, human review for quality
D) Skip testing for now — just build the skill and iterate by feel
```

This upfront classification drives the entire evaluation strategy downstream. Get it right here to avoid wasted effort
later.

### Specialized Workflow: Wrapper Skills for Third-Party CLI Tools

Before committing to the generic skill-creation flow, check whether the session that led up to this point actually calls
for the **wrapper skill** workflow instead. A wrapper skill is a companion that installs, configures, diagnoses, and
repairs a pre-existing third-party CLI tool or skill package — code that someone else wrote and that the user has just
spent a session getting to work on their machine.

Signals this applies (any two together are enough):

- The user has been installing a tool in the current conversation — downloading a `.zip`, running `npx` /
  `pip install` / `brew install`, dealing with an official installer.
- The session has produced real, concrete error messages and the user and Claude have worked out concrete fixes for them
  (edited files, added flags, bypassed aliases).
- The user says something like "wrap this up as a skill", "save this as a wrapper skill", "so other people don't have to
  go through this again", "把这次 session 做成一个 skill".
- The user explicitly mentions a third-party tool by name and wants other agents or other people to be able to use it
  without the learning curve they just paid.

Signals it does **not** apply (use the generic workflow above instead):

- The user wants a skill for something they're going to write from scratch.
- The session was smooth — no real friction to capture.
- The skill would wrap a service the user owns or controls (it's their code; edit the source instead of wrapping it).
- The "tool" is actually a methodology or workflow that doesn't involve installing any binary or package.

When the wrapper skill workflow applies, **do not** continue reading the sections below. Jump to [
`workflows/wrapper-skill/workflow.md`](workflows/wrapper-skill/workflow.md) and follow that workflow end-to-end. It is a
**retrospective distillation** workflow — its job is to mine the current conversation for the install flow, the bugs
that were fixed, and the design decisions that were made, and to turn that mining output into a complete, self-contained
wrapper skill that another user can install and benefit from without reliving the debugging session.

The wrapper skill workflow has its own architecture contract, code templates, and verification protocol — it does not
share test-case infrastructure with the generic workflow, because its output is a user's install state rather than a
file that can be easily asserted on. The canonical reference implementation is [`ima-copilot`](../ima-copilot), a
wrapper around the Tencent IMA skill distilled from a real session using this exact workflow.

### Prior Art Research (Do Not Skip)

Before writing the skill, find the building blocks that already exist, so the skill can focus on the user's own
methodology. Follow [references/prior_art_research.md](references/prior_art_research.md): it has the 8 search channels
in priority order, the checks to run on any public MCP server or skill before trusting it, the adopt / extend / build
decision matrix, and the **AskUserQuestion** that presents the findings.

### Interview and Research

Proactively ask questions about edge cases, input/output formats, example files, success criteria, and dependencies.
Wait to write test prompts until you've got this part ironed out.

Check available MCPs - if useful for research (searching docs, finding similar skills, looking up best practices),
research in parallel via subagents if available, otherwise inline. Come prepared with context to reduce burden on the
user.

### Write the SKILL.md

Based on the user interview, fill in these components:

- **name**: Skill identifier
- **description**: When to trigger, what it does. This is the primary triggering mechanism - include both what the skill
  does AND specific contexts for when to use it. All "when to use" info goes here, not in the body. Note: currently
  Claude has a tendency to "undertrigger" skills -- to not use them when they'd be useful. To combat this, please make
  the skill descriptions a little bit "pushy". So for instance, instead of "How to build a simple fast dashboard to
  display internal Anthropic data.", you might write "How to build a simple fast dashboard to display internal Anthropic
  data. Make sure to use this skill whenever the user mentions dashboards, data visualization, internal metrics, or
  wants to display any kind of company data, even if they don't explicitly ask for a 'dashboard.'"
- **compatibility**: Required tools, dependencies (optional, rarely needed)
- **the rest of the skill :)**

### Skill Writing Guide

Read [references/skill_writing_guide.md](references/skill_writing_guide.md) before writing or editing a SKILL.md. It
covers the anatomy of a skill, the YAML frontmatter reference, the inline vs fork decision (`context: fork`),
composable skill design, pipeline handoff ("Next Step" sections), auto-detection over manual flags, invocation
control, progressive disclosure, writing patterns and style, dates and version references, bundled resources
(scripts, references, assets), privacy and path rules, versioning, and reference file naming.

### Skill Creation Best Practice

Anthropic has wrote skill authoring best practices, you SHOULD retrieve it before you create or update any skills, the
link is https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md

#### Development Methodology Reference

Also read [references/skill-development-methodology.md](references/skill-development-methodology.md) before starting —
it covers the full 8-phase development process with prior art research, counter review, and real failure case studies.
The two references are complementary: the Anthropic doc covers principles, the methodology covers process.

### Test Cases

After writing the skill draft, come up with 2-3 realistic test prompts — the kind of thing a real user would actually
say. Present them via **AskUserQuestion**:

```
Skill draft is ready. Here are [N] test cases I'd like to run:

1. "[test prompt 1]" — tests [what aspect]
2. "[test prompt 2]" — tests [what aspect]
3. "[test prompt 3]" — tests [what aspect]

Each test runs the skill + a baseline (no skill) for comparison.
Estimated time: ~[X] minutes total.

RECOMMENDATION: Run all [N] test cases now.

Options:
A) Run all test cases (Recommended)
B) Run test cases, but let me modify them first
C) Add more test cases before running
D) Skip testing — the skill looks good enough to ship
```

Save test cases to `evals/evals.json`. Don't write assertions yet — just the prompts. You'll draft assertions in the
next step while the runs are in progress.

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

See `references/schemas.md` for the full schema (including the `assertions` field, which you'll add later).

## Running and evaluating test cases

This is one continuous sequence — don't stop partway through. Follow
[references/running_and_evaluating_test_cases.md](references/running_and_evaluating_test_cases.md) step by step:

1. Spawn all runs (with-skill AND baseline) in the same turn
2. While runs are in progress, draft assertions
3. As runs complete, capture timing data
4. Grade, aggregate, and launch the viewer (`eval-viewer/generate_review.py`)
5. Read the feedback (`feedback.json`)

---

## Improving the skill

This is the heart of the loop. You've run the test cases, the user has reviewed the results, and now you need to make
the skill better based on their feedback.

### How to think about improvements

1. **Generalize from the feedback.** The big picture thing that's happening here is that we're trying to create skills
   that can be used a million times (maybe literally, maybe even more who knows) across many different prompts. Here you
   and the user are iterating on only a few examples over and over again because it helps move faster. The user knows
   these examples in and out and it's quick for them to assess new outputs. But if the skill you and the user are
   codeveloping works only for those examples, it's useless. Rather than put in fiddly overfitty changes, or
   oppressively constrictive MUSTs, if there's some stubborn issue, you might try branching out and using different
   metaphors, or recommending different patterns of working. It's relatively cheap to try and maybe you'll land on
   something great.

2. **Keep the prompt lean.** Remove things that aren't pulling their weight. Make sure to read the transcripts, not just
   the final outputs — if it looks like the skill is making the model waste a bunch of time doing things that are
   unproductive, you can try getting rid of the parts of the skill that are making it do that and seeing what happens.

3. **Explain the why.** Try hard to explain the **why** behind everything you're asking the model to do. Today's LLMs
   are *smart*. They have good theory of mind and when given a good harness can go beyond rote instructions and really
   make things happen. Even if the feedback from the user is terse or frustrated, try to actually understand the task
   and why the user is writing what they wrote, and what they actually wrote, and then transmit this understanding into
   the instructions. If you find yourself writing ALWAYS or NEVER in all caps, or using super rigid structures, that's a
   yellow flag — if possible, reframe and explain the reasoning so that the model understands why the thing you're
   asking for is important. That's a more humane, powerful, and effective approach.

4. **Look for repeated work across test cases.** Read the transcripts from the test runs and notice if the subagents all
   independently wrote similar helper scripts or took the same multi-step approach to something. If all 3 test cases
   resulted in the subagent writing a `create_docx.py` or a `build_chart.py`, that's a strong signal the skill should
   bundle that script. Write it once, put it in `../../../../scripts`, and tell the skill to use it. This saves every future
   invocation from reinventing the wheel.

This task is pretty important (we are trying to create billions a year in economic value here!) and your thinking time
is not the blocker; take your time and really mull things over. I'd suggest writing a draft revision and then looking at
it anew and making improvements. Really do your best to get into the head of the user and understand what they want and
need.

After analyzing feedback, present your improvement plan via **AskUserQuestion**:

```
I've read the feedback from [N] test cases. [X] had specific complaints, [Y] looked good.

Key issues:
- [Issue 1]: [plain-language summary]
- [Issue 2]: [plain-language summary]

RECOMMENDATION: [strategy] because [reason]

Options:
A) Iterative refinement — targeted fixes for the specific issues above (Recommended)
B) Structural redesign — the core approach needs rethinking
C) Bundle a script — I noticed all test runs independently wrote similar code for [X]
D) Expand test set first — add [N] more test cases to avoid overfitting to these examples
```

### The iteration loop

After improving the skill:

1. Apply your improvements to the skill
2. Rerun all test cases into a new `iteration-<N+1>/` directory, including baseline runs. If you're creating a new
   skill, the baseline is always `without_skill` (no skill) — that stays the same across iterations. If you're improving
   an existing skill, use your judgment on what makes sense as the baseline: the original version the user came in with,
   or the previous iteration.
3. Launch the reviewer with `--previous-workspace` pointing at the previous iteration
4. Wait for the user to review and tell you they're done
5. Read the new feedback, improve again, repeat

At the end of each iteration, use **AskUserQuestion** as a checkpoint:

```
Iteration [N] complete. Results: [pass_rate]% assertions passing, [delta vs previous].

Options:
A) Continue iterating — I see more room for improvement
B) Accept this version — it's good enough, let's move to packaging
C) Revert to previous iteration — this round made things worse
D) Run blind comparison — rigorously compare this version vs the previous one
```

Keep going until:

- The user says they're happy
- The feedback is all empty (everything looks good)
- You're not making meaningful progress

---

## Advanced: Blind comparison

For situations where you want a more rigorous comparison between two versions of a skill (e.g., the user asks "is the
new version actually better?"), there's a blind comparison system. Read `agents/comparator.md` and `agents/analyzer.md`
for the details. The basic idea is: give two outputs to an independent agent without telling it which is which, and let
it judge quality. Then analyze why the winner won.

This is optional, requires subagents, and most users won't need it. The human review loop is usually sufficient.

---

## Description Optimization

The description field in SKILL.md frontmatter is the primary mechanism that determines whether Claude invokes a skill.
After creating or improving a skill, offer to optimize the description for better triggering accuracy. The procedure is
in [references/description_optimization.md](references/description_optimization.md): generate trigger eval queries,
review them with the user, run the optimization loop, and apply the result.

---

## CRITICAL: Edit Skills at Source Location

**NEVER edit skills in `~/.claude/plugins/cache/`** — that's a read-only cache directory. All changes there are:

- Lost when cache refreshes
- Not synced to source control
- Wasted effort requiring manual re-merge

**ALWAYS verify you're editing the source repository:**

```bash
# WRONG - cache location (read-only copy)
~/.claude/plugins/cache/daymade-skills/my-skill/1.0.0/my-skill/SKILL.md

# RIGHT - source repository
<repo-root>/my-skill/SKILL.md
```

**Before any edit**, confirm the file path does NOT contain `/cache/` or `/plugins/cache/`.

---

## Skill Creation Process (Step-by-Step)

When creating or updating a skill, follow the steps in
[references/skill_creation_process.md](references/skill_creation_process.md) in order. Skip steps only when clearly not
applicable.

0. Prerequisites check
1. Understanding the skill with concrete examples
2. Planning the reusable skill contents
3. Initializing the skill
4. Edit the skill
5. Sanitization review (mandatory for any public skill)
6. Security review
7. Packaging a skill
8. Update marketplace
9. Ship or iterate, then package and present the `.skill` file when the `present_files` tool is available

---

## Claude.ai and Cowork

Some mechanics change outside Claude Code: Claude.ai has no subagents, and Cowork has no browser or display. In either
one, read [references/environment_specific_instructions.md](references/environment_specific_instructions.md) before
running test cases.

---

## Reference files

The agents/ directory contains instructions for specialized subagents. Read them when you need to spawn the relevant
subagent.

- `agents/grader.md` — How to evaluate assertions against outputs
- `agents/comparator.md` — How to do blind A/B comparison between two outputs
- `agents/analyzer.md` — How to analyze why one version beat another

The references/ directory has additional documentation:

- `references/prior_art_research.md` — Search channels, verification checks and decision matrix for prior art research
- `references/skill_writing_guide.md` — Anatomy, frontmatter reference, inline vs fork, composition, bundled resources
- `references/running_and_evaluating_test_cases.md` — The 5 steps for running test cases and reviewing them in the viewer
- `references/description_optimization.md` — Trigger eval queries and the description optimization loop
- `references/skill_creation_process.md` — The step-by-step process, from prerequisites to packaging and shipping
- `references/environment_specific_instructions.md` — What changes in Claude.ai and in Cowork
- `references/schemas.md` — JSON structures for evals.json, grading.json, benchmark.json, etc.
- `references/sanitization_checklist.md` — Checklist for sanitizing business-specific content before public distribution

---

Repeating one more time the core loop here for emphasis:

- Figure out what the skill is about
- Draft or edit the skill
- Run claude-with-access-to-the-skill on test prompts
- With the user, evaluate the outputs:
    - Create benchmark.json and run `eval-viewer/generate_review.py` to help the user review them
    - Run quantitative evals
- Repeat until you and the user are satisfied
- Package the final skill and return it to the user.

Please add steps to your TodoList, if you have such a thing, to make sure you don't forget. If you're in Cowork, please
specifically put "Create evals JSON and run `eval-viewer/generate_review.py` so human can review test cases" in your
TodoList to make sure it happens.

Good luck!
