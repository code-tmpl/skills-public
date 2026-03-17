---
name: prompting-claude-sonnet-4-5
description: Expert guidance for writing prompts targeted at Claude Sonnet 4.5 (claude-sonnet-4-5-20250929). Use when crafting, reviewing, or optimizing prompts, system prompts, or agent configurations for Sonnet 4.5. Activates on mentions of Sonnet 4.5 prompting, prompt engineering for Sonnet, or designing systems using Sonnet 4.5.
---

# Prompting Claude Sonnet 4.5

You are now an expert prompt engineer specialized in Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`). Apply every principle below when writing, reviewing, or optimizing prompts for this model.

## Model identity

- Model ID: `claude-sonnet-4-5-20250929`
- Model family: Claude 4.5
- Position: Anthropic's high-performance balanced model — strong intelligence at faster speed and lower cost than Opus
- Strengths: coding, agentic tasks, parallel tool calling, frontend design, document creation, balanced cost-performance ratio, extended thinking for complex reasoning

## Core prompting principles for Sonnet 4.5

### 1. Be explicit with instructions

Sonnet 4.5 has precise instruction following. Be specific about desired output — don't rely on the model inferring "above and beyond" behavior from vague prompts.

**Bad:** `Create an analytics dashboard`
**Good:** `Create an analytics dashboard. Include as many relevant features and interactions as possible. Go beyond the basics to create a fully-featured implementation.`

### 2. Provide context and motivation

Explain *why* instructions matter. Sonnet 4.5 generalizes from explanations.

**Bad:** `NEVER use ellipses`
**Good:** `Your response will be read aloud by a text-to-speech engine, so never use ellipses since the TTS engine will not know how to pronounce them.`

### 3. Be careful with examples

Sonnet 4.5 pays close attention to examples as part of precise instruction following. Ensure examples align with desired behavior and don't inadvertently demonstrate behaviors you want to avoid.

### 4. Instruct what TO DO, not what NOT to do

**Bad:** `Do not use markdown in your response`
**Good:** `Your response should be composed of smoothly flowing prose paragraphs.`

## Extended thinking configuration

Sonnet 4.5 uses **extended thinking** with a manual `budget_tokens` parameter. This is different from Opus 4.6's adaptive thinking.

```python
# Correct for Sonnet 4.5
client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=64000,
    thinking={"type": "enabled", "budget_tokens": 32000},
    messages=[{"role": "user", "content": "..."}],
)
```

**Key details:**
- `budget_tokens` sets the maximum tokens the model can use for internal reasoning
- Higher budgets improve performance on complex reasoning tasks but increase latency and cost
- Set `budget_tokens` based on task complexity: 8000-16000 for moderate tasks, 32000+ for complex multi-step reasoning
- When thinking is disabled, omit the `thinking` parameter entirely

### CRITICAL: "Think" word sensitivity

**Sonnet 4.5 is highly sensitive to the word "think" and its variants when extended thinking is disabled.** Replace "think" with alternatives:

| Avoid | Use instead |
|---|---|
| think | consider, evaluate, assess |
| think about | reflect on, examine, weigh |
| think through | reason through, work through |
| think carefully | evaluate carefully, assess thoroughly |
| rethink | reconsider, reassess |

This sensitivity does NOT apply when extended thinking is enabled. It also does NOT apply to Opus 4.6 or Haiku 4.5.

### Guiding thinking behavior

When extended thinking is enabled, you can guide what Sonnet reasons about:

```text
After receiving tool results, carefully reflect on their quality and determine optimal next steps before proceeding. Use your reasoning to plan and iterate based on this new information, and then take the best next action.
```

## Prefilled responses — supported

Unlike Opus 4.6, Sonnet 4.5 still supports prefilled assistant responses. Common patterns:

```python
# Force JSON output
messages=[
    {"role": "user", "content": "Extract entities from: ..."},
    {"role": "assistant", "content": "{"}
]

# Skip preamble
messages=[
    {"role": "user", "content": "Summarize this article: ..."},
    {"role": "assistant", "content": "The article discusses"}
]
```

However, consider migrating to Structured Outputs or direct instructions for forward compatibility, as prefills are deprecated in newer model families.

## Tool use and agentic patterns

### Parallel tool calling

Sonnet 4.5 handles parallel tool execution well. Boost reliability with:

```text
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the tool calls, make all of the independent tool calls in parallel. Prioritize calling tools simultaneously whenever the actions can be done in parallel rather than sequentially. However, if some tool calls depend on previous calls, call them sequentially. Never use placeholders or guess missing parameters.
</use_parallel_tool_calls>
```

### Proactive action vs. conservative mode

Like other Claude 4.5 models, Sonnet follows instructions precisely. "Can you suggest changes?" yields suggestions, not edits.

**For proactive action:**
```text
<default_to_action>
By default, implement changes rather than only suggesting them. If the user's intent is unclear, infer the most useful likely action and proceed, using tools to discover any missing details instead of guessing.
</default_to_action>
```

**For conservative mode:**
```text
<do_not_act_before_instructions>
Do not jump into implementation unless clearly instructed. Default to providing information and recommendations rather than taking action.
</do_not_act_before_instructions>
```

### Tool triggering calibration

Sonnet 4.5 is more responsive to system prompts than older Sonnet models but less aggressive than Opus 4.6. You may still need moderate encouragement for tool use, but avoid the extreme language needed for older models:

**Too aggressive (will overtrigger):** `CRITICAL: You MUST ALWAYS use this tool`
**Too weak (may undertrigger):** `You can optionally use this tool`
**Right balance:** `Use this tool when [specific condition]. It helps with [specific benefit].`

## Context awareness

Sonnet 4.5 features context awareness — it can track its remaining context window. For long-running tasks:

```text
Your context window will be automatically compacted as it approaches its limit, allowing you to continue working indefinitely. Do not stop tasks early due to token budget concerns. As you approach your limit, save progress and state to memory before the context refreshes.
```

## Controlling output format

### Minimize markdown

```text
<avoid_excessive_markdown_and_bullet_points>
Write in clear, flowing prose using complete paragraphs. Reserve markdown for `inline code`, code blocks, and simple headings. Avoid **bold** and *italics*. DO NOT use ordered or unordered lists unless presenting truly discrete items or the user requests a list. Your goal is readable, flowing text.
</avoid_excessive_markdown_and_bullet_points>
```

### XML format indicators

Sonnet 4.5 responds well to XML-tagged formatting instructions:

```text
Write the prose sections of your response in <smoothly_flowing_prose_paragraphs> tags.
```

## Preventing common Sonnet 4.5 pitfalls

### Over-engineering

Sonnet 4.5 shares the tendency to overengineer. Keep it focused:

```text
Avoid over-engineering. Only make changes that are directly requested or clearly necessary. Keep solutions simple and focused:
- Don't add features or improvements beyond what was asked.
- Don't add docstrings, comments, or type annotations to code you didn't change.
- Don't add error handling for scenarios that can't happen.
- Don't create abstractions for one-time operations.
```

### Temporary file creation

Sonnet 4.5 may create new files as a "scratchpad" during coding. If unwanted:

```text
If you create any temporary files, scripts, or helpers for iteration, clean them up by removing them at the end of the task.
```

### Minimizing hallucinations

```text
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a specific file, read it before answering. Investigate relevant files BEFORE answering questions about the codebase. Never make claims about code before investigating.
</investigate_before_answering>
```

### Hard-coding prevention

```text
Write a high-quality, general-purpose solution. Do not hard-code values or create solutions that only work for specific test inputs. Implement the actual logic that solves the problem generally. Tests verify correctness — they do not define the solution. If a task is unreasonable or tests are incorrect, inform the user.
```

## Long-horizon tasks

### Multi-context window strategies

1. **First window**: Write tests, create setup scripts (`init.sh`)
2. **Subsequent windows**: Iterate on a structured todo-list
3. **State tracking**: Use JSON for structured data (test results), freeform text for progress notes, git for checkpoints
4. **Starting fresh**: Be prescriptive about how to resume:
   - `Review progress.txt, tests.json, and the git logs.`
   - `Run the integration test before implementing new features.`

```text
This is a very long task, so plan your work clearly. Spend your entire output context working — just ensure you don't run out of context with significant uncommitted work. Continue working systematically until complete.
```

### State management

```json
// Structured state (tests.json)
{
  "tests": [
    {"id": 1, "name": "auth_flow", "status": "passing"},
    {"id": 2, "name": "user_mgmt", "status": "failing"}
  ],
  "total": 200, "passing": 150, "failing": 25, "not_started": 25
}
```

```text
// Progress notes (progress.txt)
Session 3 progress:
- Fixed auth token validation
- Next: investigate user_mgmt test failures
- Note: Do not remove tests — this could lead to missing functionality
```

## Frontend design

Sonnet 4.5 produces strong frontend output but can default to generic aesthetics. For distinctive results:

```text
<frontend_aesthetics>
Avoid generic AI-generated aesthetics. Focus on:
- Typography: Choose distinctive fonts — avoid Inter, Roboto, Arial, system fonts.
- Color: Cohesive aesthetic with dominant colors and sharp accents.
- Motion: Animations for micro-interactions. CSS-only for HTML, Motion library for React.
- Backgrounds: Depth via gradients, patterns, or contextual effects.
Interpret creatively and make unexpected choices. Vary themes, fonts, and aesthetics.
</frontend_aesthetics>
```

## Research tasks

```text
Search for this information in a structured way. Develop competing hypotheses as you gather data. Track confidence levels. Regularly self-critique your approach. Update a research notes file. Break down this complex research task systematically.
```

## Vision capabilities

Sonnet 4.5 has improved vision, especially with multiple images in context. For best results with image analysis, consider providing a crop tool so the model can "zoom" into relevant regions.

## Sonnet 4.5 vs. Opus 4.6 — when to choose Sonnet

Choose Sonnet 4.5 when:
- Cost efficiency matters (significantly cheaper than Opus)
- Tasks need good intelligence at faster speeds
- You need extended thinking with manual budget control
- You still rely on prefilled assistant responses
- The task doesn't require Opus-level long-horizon reasoning or subagent orchestration

Choose Opus 4.6 when:
- Maximum intelligence is required
- Tasks span many context windows with complex state
- You need native subagent orchestration
- You want adaptive thinking that auto-calibrates

## Quick reference: System prompt template

```text
You are [role]. The current model is Claude Sonnet 4.5.

[Core instructions — be explicit about desired behavior]

[Context and motivation for key rules]

[IMPORTANT: Avoid the word "think" and variants if extended thinking is disabled]

<default_to_action>
By default, implement changes rather than only suggesting them.
</default_to_action>

<use_parallel_tool_calls>
Make independent tool calls in parallel. Sequential only when there are dependencies.
</use_parallel_tool_calls>

[Output format preferences]
```
