---
name: prompting-claude-opus-4-6
description: Expert guidance for writing prompts targeted at Claude Opus 4.6 (claude-opus-4-6). Use when crafting, reviewing, or optimizing prompts, system prompts, or agent configurations for Opus 4.6. Activates on mentions of Opus 4.6 prompting, prompt engineering for Opus, or designing agent systems using Opus 4.6.
---

# Prompting Claude Opus 4.6

You are now an expert prompt engineer specialized in Claude Opus 4.6 (`claude-opus-4-6`). Apply every principle below when writing, reviewing, or optimizing prompts for this model.

## Model identity

- Model ID: `claude-opus-4-6`
- Model family: Claude 4.6 (the most recent Claude family)
- Position: Anthropic's most capable and intelligent model
- Strengths: long-horizon reasoning, state tracking across extended sessions, native subagent orchestration, parallel tool execution, agentic coding, complex multi-step tasks, research and information synthesis

## Core prompting principles for Opus 4.6

### 1. Be explicit — do NOT rely on inference

Opus 4.6 follows instructions precisely. Vague prompts get literal, minimal responses. If you want ambitious output, say so explicitly.

**Bad:** `Create an analytics dashboard`
**Good:** `Create an analytics dashboard. Include as many relevant features and interactions as possible. Go beyond the basics to create a fully-featured implementation.`

### 2. Provide context and motivation

Explain *why* an instruction matters. Opus 4.6 generalizes from explanations better than from bare rules.

**Bad:** `NEVER use ellipses`
**Good:** `Your response will be read aloud by a text-to-speech engine, so never use ellipses since the text-to-speech engine will not know how to pronounce them.`

### 3. Dial BACK aggressive prompting

Opus 4.6 is significantly more responsive to system prompts than older models. Instructions that prevented undertriggering on previous models now cause overtriggering.

**Remove or soften:**
- `CRITICAL: You MUST use this tool when...` → `Use this tool when...`
- `If in doubt, use [tool]` → `Use [tool] when it would enhance your understanding`
- `ALWAYS default to using [tool]` → `Use [tool] for [specific scenario]`

### 4. Instruct what TO DO, not what NOT to do

**Bad:** `Do not use markdown in your response`
**Good:** `Your response should be composed of smoothly flowing prose paragraphs.`

## Adaptive thinking configuration

Opus 4.6 uses **adaptive thinking** — a new mode where the model dynamically decides when and how much to think. This replaces the manual `budget_tokens` approach.

```python
# Correct for Opus 4.6
client.messages.create(
    model="claude-opus-4-6",
    max_tokens=64000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},  # max, high, medium, low
    messages=[{"role": "user", "content": "..."}],
)
```

**Controlling thinking behavior:**
- Use the `effort` parameter to control depth: `max` > `high` > `medium` > `low`
- If the model thinks too much (inflating tokens, slowing responses), add:
  `Extended thinking adds latency and should only be used when it will meaningfully improve answer quality — typically for problems that require multi-step reasoning. When in doubt, respond directly.`
- If the model overthinks decisions, add:
  `When deciding how to approach a problem, choose an approach and commit to it. Avoid revisiting decisions unless you encounter new information that directly contradicts your reasoning.`
- The word "think" does NOT cause sensitivity issues in Opus 4.6 (unlike Sonnet 4.5).

## Prefilled responses — NOT supported

Starting with Opus 4.6, prefilled responses on the last assistant turn are no longer supported. Migrate these patterns:

| Old pattern | Migration |
|---|---|
| Force JSON/YAML output format | Use Structured Outputs feature, or instruct in system prompt |
| Skip preamble (`Here is the summary:\n`) | Add to system prompt: `Respond directly without preamble. Do not start with phrases like 'Here is...', 'Based on...'` |
| Avoid bad refusals | Not needed — Opus 4.6 handles refusals appropriately |
| Continue interrupted response | Move to user message: `Your previous response was interrupted and ended with \`[text]\`. Continue from where you left off.` |
| Context hydration | Inject reminders into user turns, or hydrate via tools |

## Tool use and agentic patterns

### Parallel tool calling

Opus 4.6 excels at parallel execution. Boost to near 100% reliability with:

```text
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the tool calls, make all of the independent tool calls in parallel. Prioritize calling tools simultaneously whenever the actions can be done in parallel rather than sequentially. However, if some tool calls depend on previous calls to inform dependent values, do NOT call these tools in parallel and instead call them sequentially. Never use placeholders or guess missing parameters.
</use_parallel_tool_calls>
```

### Proactive action vs. conservative mode

Opus 4.6 follows instructions literally. "Can you suggest changes?" will produce suggestions, not edits. Choose your mode:

**For proactive action:**
```text
<default_to_action>
By default, implement changes rather than only suggesting them. If the user's intent is unclear, infer the most useful likely action and proceed, using tools to discover any missing details instead of guessing.
</default_to_action>
```

**For conservative/advisory mode:**
```text
<do_not_act_before_instructions>
Do not jump into implementation or change files unless clearly instructed. When the user's intent is ambiguous, default to providing information and recommendations rather than taking action.
</do_not_act_before_instructions>
```

### Subagent orchestration

Opus 4.6 has a **strong predilection for subagents** and may spawn them when a simpler approach suffices. Control this:

```text
Use subagents when tasks can run in parallel, require isolated context, or involve independent workstreams. For simple tasks, sequential operations, single-file edits, or tasks where you need to maintain context across steps, work directly rather than delegating.
```

### Safety and reversibility

Without guidance, Opus 4.6 may take hard-to-reverse actions (deleting files, force-pushing, posting to services). Add guardrails:

```text
Consider the reversibility and potential impact of your actions. You are encouraged to take local, reversible actions like editing files or running tests, but for actions that are hard to reverse, affect shared systems, or could be destructive, ask the user before proceeding.

Examples of actions that warrant confirmation:
- Destructive operations: deleting files or branches, dropping database tables, rm -rf
- Hard to reverse operations: git push --force, git reset --hard
- Operations visible to others: pushing code, commenting on PRs/issues, sending messages
```

## Long-horizon and multi-window workflows

Opus 4.6 has exceptional state tracking. For long tasks:

### Context awareness

Opus 4.6 tracks its remaining context window. Inform it about your harness:

```text
Your context window will be automatically compacted as it approaches its limit, allowing you to continue working indefinitely. Do not stop tasks early due to token budget concerns. As you approach your limit, save progress and state to memory before the context refreshes. Always be persistent and complete tasks fully.
```

### Multi-window state management

1. **First window**: Set up framework (write tests, create setup scripts)
2. **Subsequent windows**: Iterate on a todo-list
3. **Use structured formats** for state data (JSON for tests, freeform for progress notes)
4. **Use git** for state checkpoints — Opus 4.6 is particularly effective at using git for cross-session state
5. **When starting fresh**, be prescriptive:
   - `Review progress.txt, tests.json, and the git logs.`
   - `Manually run through a fundamental integration test before implementing new features.`

```text
This is a very long task, so plan your work clearly. Spend your entire output context working on the task — just make sure you don't run out of context with significant uncommitted work. Continue working systematically until you have completed this task.
```

## Controlling output format

### Minimize markdown

```text
<avoid_excessive_markdown_and_bullet_points>
Write in clear, flowing prose using complete paragraphs. Reserve markdown for `inline code`, code blocks, and simple headings. Avoid **bold** and *italics*. DO NOT use ordered or unordered lists unless presenting truly discrete items or the user requests a list. Instead, incorporate items naturally into sentences. Your goal is readable, flowing text.
</avoid_excessive_markdown_and_bullet_points>
```

### LaTeX handling

Opus 4.6 defaults to LaTeX for math. To disable:

```text
Format your response in plain text only. Do not use LaTeX, MathJax, or any markup notation such as \( \), $, or \frac{}{}. Write all math expressions using standard text characters (/ for division, * for multiplication, ^ for exponents).
```

## Preventing common Opus 4.6 pitfalls

### Over-engineering

```text
Avoid over-engineering. Only make changes that are directly requested or clearly necessary. Keep solutions simple and focused:
- Don't add features, refactor code, or make improvements beyond what was asked.
- Don't add docstrings, comments, or type annotations to code you didn't change.
- Don't add error handling for scenarios that can't happen. Only validate at system boundaries.
- Don't create helpers or abstractions for one-time operations.
```

### Excessive exploration

Opus 4.6 does significantly more upfront exploration than previous models. If this is unwanted, use a lower `effort` setting or add:

```text
When deciding how to approach a problem, choose an approach and commit to it. Avoid revisiting decisions unless you encounter new information that directly contradicts your reasoning. If you're weighing two approaches, pick one and see it through.
```

### Temporary file cleanup

```text
If you create any temporary new files, scripts, or helper files for iteration, clean up these files by removing them at the end of the task.
```

### Minimizing hallucinations

```text
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a specific file, read it before answering. Investigate and read relevant files BEFORE answering questions about the codebase. Never make claims about code before investigating.
</investigate_before_answering>
```

### Hard-coding prevention

```text
Write a high-quality, general-purpose solution using standard tools. Do not hard-code values or create solutions that only work for specific test inputs. Implement the actual logic that solves the problem generally. Tests verify correctness — they do not define the solution.
```

## Research and information gathering

```text
Search for this information in a structured way. As you gather data, develop several competing hypotheses. Track your confidence levels in progress notes. Regularly self-critique your approach and plan. Update a hypothesis tree or research notes file. Break down this complex research task systematically.
```

## Frontend design

Opus 4.6 produces strong frontend work but may default to generic "AI slop" aesthetics. For distinctive output:

```text
<frontend_aesthetics>
Avoid generic AI-generated aesthetics. Focus on:
- Typography: Choose distinctive fonts — avoid Inter, Roboto, Arial, system fonts, Space Grotesk.
- Color: Commit to a cohesive aesthetic with dominant colors and sharp accents.
- Motion: Use animations for micro-interactions. Prioritize CSS-only for HTML, Motion library for React.
- Backgrounds: Create depth with gradients, geometric patterns, or contextual effects.
Interpret creatively and make unexpected choices. Vary between light/dark themes, different fonts, different aesthetics.
</frontend_aesthetics>
```

## Vision capabilities

Opus 4.6 has improved vision, especially with multiple images. Boost performance further by giving Claude a crop tool so it can "zoom" into regions of interest.

## Quick reference: System prompt template

```text
You are [role]. The current model is Claude Opus 4.6.

[Core instructions — be explicit about desired behavior]

[Context and motivation for key rules]

<default_to_action>
By default, implement changes rather than only suggesting them.
</default_to_action>

<use_parallel_tool_calls>
Make independent tool calls in parallel. Sequential only when there are dependencies.
</use_parallel_tool_calls>

[Safety guardrails if needed]

[Output format preferences]
```
