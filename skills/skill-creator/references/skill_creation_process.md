# Skill creation process (step-by-step)

> Part of the skill-creator skill. This text was moved out of `SKILL.md` unchanged, to keep `SKILL.md` under 500 lines. Paths such as `scripts/...`, `references/...`, `agents/...`, `assets/...` and `eval-viewer/...` are relative to the skill-creator root directory.

## Skill Creation Process (Step-by-Step)

When creating or updating a skill, follow these steps in order. Skip steps only when clearly not applicable.

### Step 0: Prerequisites Check

Before starting any skill work, auto-detect all dependencies and proactively install anything missing. Discovering a
missing tool mid-workflow (e.g., gitleaks at packaging time, PyYAML at validation) wastes time and breaks flow.

Run the quick check from [references/prerequisites.md](prerequisites.md), auto-install what you can, and
present the user a summary checklist. Only proceed when all blocking dependencies are satisfied.

Key blockers: Python 3, uv, PyYAML (validation/packaging), gitleaks (security scan), claude CLI (evals). Run Python
tools with explicit uv dependency declarations, for example
`uv run --with PyYAML python -m scripts.quick_validate <skill-path>` from the skill-creator root directory. Bare
`python3` depends on ambient site packages and can miss PyYAML.

### Step 1: Understanding the Skill with Concrete Examples

Skip this step only when the skill's usage patterns are already clearly understood.

To create an effective skill, clearly understand concrete examples of how the skill will be used. This understanding can
come from either direct user examples or generated examples that are validated with user feedback.

For example, when building an image-editor skill, relevant questions include:

- "What functionality should the image-editor skill support? Editing, rotating, anything else?"
- "Can you give some examples of how this skill would be used?"
- "What would a user say that should trigger this skill?"

To avoid overwhelming users, avoid asking too many questions in a single message.

### Step 2: Planning the Reusable Skill Contents

Analyze each example by:

1. Considering how to execute on the example from scratch
2. Determining the appropriate level of freedom for Claude
3. Identifying what scripts, references, and assets would be helpful when executing these workflows repeatedly

**Match specificity to task risk:**

- **High freedom (text instructions)**: Multiple valid approaches exist
- **Medium freedom (pseudocode with parameters)**: Preferred patterns exist with acceptable variation
- **Low freedom (exact scripts)**: Operations are fragile, consistency critical

### Step 3: Initializing the Skill

Skip this step if the skill already exists.

When creating a new skill from scratch, always run the `init_skill.py` script:

```bash
scripts/init_skill.py <skill-name> --path <output-directory>
```

The script creates a template skill directory with proper frontmatter, resource directories, and example files.

### Step 4: Edit the Skill

When editing, remember that the skill is being created for another instance of Claude to use. Focus on information that
would be beneficial and non-obvious to Claude.

**When updating an existing skill**: Scan all existing reference files to check if they need corresponding updates.

**Pipeline check**: Consider whether this skill's output naturally feeds into another skill. If so, add a "Next Step"
handoff section (see "Pipeline Handoff" in the Skill Writing Guide). Also check if any existing skill should chain
*into* this one.

### Step 5: Sanitization Review (mandatory for any public skill)

**Not optional for a skill going to a public repo.** Private content leaks into public skills all the time, and the
leaks a scanner misses are the dangerous ones — a real name in a non-English language, a verbatim line from a real
transcript, a real example dropped into an illustration. Skip only if the skill is genuinely internal-only.

Use **AskUserQuestion** to confirm the depth (not whether to do it):

```
This skill will be public. I'll do a sanitization pass — the core of it is
me reading the whole skill and judging each name/example/snippet, because
scanners miss real content that has no keyword to match.

Options:
A) Full — I replace everything that looks lifted from a real project/person
B) Selective — I show you each finding and you decide (Recommended)
C) This skill is genuinely internal-only — skip
```

**Sanitization process — the read-through is the method, the scan is a helper:**

1. **Read the entire skill yourself and judge semantically** (this is the real check): SKILL.md + every reference +
   every example. For each concrete noun / example / snippet ask "generic-placeholder-or-public-entity, or
   lifted-from-a-real-project/person/transcript?" Replace the latter — even if no scanner flagged it. This is the only
   thing that catches no-keyword leaks. Full guidance + the semantic question
   in [references/sanitization_checklist.md](sanitization_checklist.md).
2. **Run scanners as a cheap first pass**: the checklist's grep patterns + `security_scan.py` (Step 6). They catch
   obvious secrets / paths / known names fast — but "no matches" is not a pass.
3. **Replace** each finding with a generic equivalent that keeps the teaching point (real name → public figure or
   `<placeholder>`, real snippet → `<placeholder>`).
4. **Verify by re-reading, not by re-grepping**: re-read the changed sections and confirm no broken references.

### Step 6: Security Review

Before packaging or distributing a skill, run the security scanner to detect hardcoded secrets and personal information:

```bash
# Required before packaging
python scripts/security_scan.py <path/to/skill-folder>

# Verbose mode includes additional checks for paths, emails, and code patterns
python scripts/security_scan.py <path/to/skill-folder> --verbose
```

**Detection coverage:**

- Hardcoded secrets (API keys, passwords, tokens) via gitleaks
- Personal information (usernames, emails, company names) in verbose mode
- Unsafe code patterns (command injection risks) in verbose mode

**What it does NOT cover** — why Step 5's read-through is still required: gitleaks and the regex rules only match *known
secret formats and patterns you listed*. They are structurally blind to private content with no keyword — a real
person/project name in a non-English language, a verbatim line from a real transcript, a real example lifted from your
own work. A green `security_scan` means "no known-format secret was found", **not** "the skill is sanitized". Never
treat it as the latter.

**First-time setup:** Install gitleaks if not present:

```bash
# macOS
brew install gitleaks

# Linux/Windows - see script output for installation instructions
```

**Exit codes:**

- `0` - Clean (safe to package)
- `1` - High severity issues
- `2` - Critical issues (MUST fix before distribution)
- `3` - gitleaks not installed
- `4` - Scan error

**If issues are found**, present them via **AskUserQuestion**:

```
Security scan found [N] issues in "[skill-name]":
- [SEVERITY] [file]: [description]
- ...

RECOMMENDATION: Fix automatically — these look like [accidental leaks / false positives].

Options:
A) Fix all issues automatically (Recommended)
B) Review each finding — let me decide per-item (some may be intentional)
C) Override and proceed — I accept the risk for internal distribution
```

### Step 7: Packaging a Skill

Once the skill is ready, package it into a distributable file:

```bash
cd <skill-creator-path>
uv run --with PyYAML python -m scripts.package_skill <path/to/skill-folder>
```

Optional output directory:

```bash
cd <skill-creator-path>
uv run --with PyYAML python -m scripts.package_skill <path/to/skill-folder> ./dist
```

The packaging script will:

1. **Validate** the skill automatically (YAML frontmatter, naming conventions, path reference integrity)
2. **Verify security scan** (content hash must match last scan)
3. **Package** the skill into a distributable archive

If validation fails, the script reports errors and exits without creating a package.

### Step 8: Update Marketplace

After packaging, update the marketplace registry to include the new or updated skill.

**For new skills**, add an entry to `.claude-plugin/marketplace.json`:

```json
{
  "name": "skill-name",
  "description": "Copy from SKILL.md frontmatter description",
  "source": "./skill-name",
  "strict": false,
  "version": "1.0.0",
  "category": "developer-tools",
  "keywords": ["relevant", "keywords"]
}
```

**For updated skills**, bump the version in `plugins[].version` following semver.

### Step 9: Ship or Iterate

After completing the skill, use **AskUserQuestion** to determine next steps:

```
Skill "[name]" is complete. Security scan passed, marketplace updated.

Options:
A) Package and export as .skill file for distribution
B) Run description optimization — improve auto-triggering accuracy (~5 min)
C) Expand test set and iterate more — add edge cases before shipping
D) Done for now — I'll test it manually and come back if needed
```

After testing the skill, users may request improvements. Often this happens right after using the skill, with fresh
context of how the skill performed.

**Refinement filter:** Only add what solves observed problems. If best practices already cover it, don't duplicate.

---

### Package and Present (only if `present_files` tool is available)

Check whether you have access to the `present_files` tool. If you don't, skip this step. If you do, package the skill
and present the .skill file to the user:

```bash
uv run --with PyYAML python -m scripts.package_skill <path/to/skill-folder>
```

After packaging, direct the user to the resulting `.skill` file path so they can install it.
