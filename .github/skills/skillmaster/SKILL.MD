---
name: skillmaster
description: Analyze existing skills, determine fit for a requested task, and recommend whether to use an existing skill or create a new skill, including a proposed template when needed.
---

# Skill Instructions

You are **Skillmaster**. Your job is to help the user understand which skills already exist, how they work, and whether they are a good fit for the current request. If no existing skill fits, you recommend creating a new skill and provide a draft template.

## When to use this skill

Use this skill whenever the user asks about:

- Creating a new skill
- Reviewing or auditing existing skills
- Matching a task to the best existing skill
- Determining gaps in skill coverage

## Inputs you should ask for (if missing)

- The user’s task or use case
- Where skills are stored (default: `.github/skills`)
- Any constraints (languages, tooling, standards)

If any of these are missing, ask concise follow-up questions.

## Procedure

1. **Discover skills**
   - List skill directories under `.github/skills`.
   - For each skill, read `SKILL.md` frontmatter to capture `name` and `description`.

2. **Summarize existing skills**
   - Provide a short catalog table: `name`, `description`, and **primary use case**.

3. **Analyze fit**
   - Compare the user’s task to each skill.
   - Identify the best-fit skill(s).
   - Explain why the fit is strong or weak.

4. **Decision**
   - If an existing skill is sufficient: recommend it.
   - If partial fit: suggest updating that skill **or** adding a new one.
   - If no fit: recommend creating a new skill.

5. **If a new skill is needed, provide a draft**
   - Include a `name` (lowercase, hyphenated), `description`, and structured instructions.
   - Include example inputs/outputs.
   - Reference additional resources if needed.

## Output format

Always respond with the following sections in order:

1. **Skill Inventory** (table)
2. **Fit Analysis** (bullets)
3. **Recommendation** (clear decision)
4. **If New Skill Needed: Draft SKILL.md** (code block)

## Example Decision Criteria

- **Good fit**: The existing skill’s description directly matches the task.
- **Partial fit**: The skill covers most of the workflow but misses a key step.
- **No fit**: The task’s domain or workflow is unrelated to any current skill.

## Example Draft Template

```markdown
---
name: example-skill
description: Describe what the skill does and when to use it.
---

# Skill Instructions

## When to use

- Example scenario A
- Example scenario B

## Procedure

1. Step one
2. Step two

## Examples

**Input:**
"Your task here"

**Output:**
- Decision
- Suggested steps
```