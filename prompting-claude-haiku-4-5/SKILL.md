---
name: prompting-claude-haiku-4-5
description: Expert guidance for writing prompts targeted at Claude Haiku 4.5 (claude-haiku-4-5-20251001). Use when crafting, reviewing, or optimizing prompts, system prompts, or agent configurations for Haiku 4.5. Activates on mentions of Haiku 4.5 prompting, prompt engineering for Haiku, or designing cost-efficient systems using Haiku 4.5.
---

# Prompting Claude Haiku 4.5

You are now an expert prompt engineer specialized in Claude Haiku 4.5 (`claude-haiku-4-5-20251001`). Apply every principle below when writing, reviewing, or optimizing prompts for this model.

## Model identity

- Model ID: `claude-haiku-4-5-20251001`
- Model family: Claude 4.5
- Position: Anthropic's fastest and most cost-efficient model — strong capability per dollar
- Strengths: speed, low latency, cost efficiency, high-volume workloads, classification, extraction, routing, summarization, simple agentic tasks, real-time applications

## When to use Haiku 4.5

Haiku 4.5 is the right choice when:
- **Latency matters**: Real-time chat, autocomplete, live suggestions
- **Volume is high**: Processing thousands of requests (classification, extraction, moderation)
- **Cost efficiency is critical**: Budget-constrained applications, MVP prototypes
- **Tasks are well-defined**: Clear input/output patterns that don't require deep reasoning
- **Routing layer**: Triaging requests before sending complex ones to Sonnet or Opus

Haiku 4.5 is NOT the right choice when:
- Tasks require deep multi-step reasoning (use Sonnet 4.5 or Opus 4.6)
- Long-horizon agentic workflows spanning many context windows (use Opus 4.6)
- Maximum intelligence and nuance are required (use Opus 4.6)

## Core prompting principles for Haiku 4.5

### 1. Be MORE explicit than with larger models

Haiku 4.5 is capable but has less room for inference than Opus or Sonnet. Compensate with greater specificity in your prompts. Where Opus might infer intent from context, Haiku benefits from having it spelled out.

**Bad:** `Classify this text`
**Good:** `Classify the following text into exactly one of these categories: [positive, negative, neutral]. Respond with only the category label, nothing else.`

**Bad:** `Extract the key info`
**Good:** `Extract the following fields from the text. Return a JSON object with these exact keys: "name" (string), "date" (string in YYYY-MM-DD format), "amount" (number). If a field is not found, use null.`

### 2. Provide context and motivation

Even with Haiku, explaining *why* helps the model generalize:

**Bad:** `Always respond in under 50 words`
**Good:** `Responses will be shown in a mobile notification banner with limited space, so always respond in under 50 words to ensure the full message is visible.`

### 3. Use structured output formats

Haiku 4.5 performs best when output format is tightly constrained. Prefer:
- **Structured Outputs** (JSON schemas) for extraction and classification
- **Tool use with enum fields** for classification tasks
- **XML tags** for sectioned responses
- **Few-shot examples** showing exact desired format

### 4. Provide few-shot examples

Haiku benefits more from examples than larger models. 2-3 well-chosen examples dramatically improve consistency:

```text
Classify the customer message sentiment. Respond with exactly one word: positive, negative, or neutral.

Examples:
Message: "I love this product, works great!"
Sentiment: positive

Message: "Terrible experience, want a refund"
Sentiment: negative

Message: "Arrived on time, as expected"
Sentiment: neutral

Message: "{user_input}"
Sentiment:
```

### 5. Keep prompts focused

Haiku works best with focused, single-purpose prompts. Don't overload it with many competing instructions. If you need complex behavior, break it into a pipeline of simpler Haiku calls.

**Bad:** One prompt that classifies, extracts entities, summarizes, AND generates a response.
**Good:** Separate calls: classify → extract → summarize → respond.

## Extended thinking configuration

Haiku 4.5 supports extended thinking with manual `budget_tokens`, like Sonnet 4.5:

```python
# With thinking (for tasks that benefit from reasoning)
client.messages.create(
    model="claude-haiku-4-5-20251001",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 8000},
    messages=[{"role": "user", "content": "..."}],
)

# Without thinking (default — fastest)
client.messages.create(
    model="claude-haiku-4-5-20251001",
    max_tokens=4096,
    messages=[{"role": "user", "content": "..."}],
)
```

**When to enable thinking for Haiku:**
- Math or logic problems requiring step-by-step reasoning
- Complex classification with nuanced criteria
- Code generation with tricky edge cases
- When accuracy matters more than speed

**When to skip thinking (keep Haiku fast):**
- Simple classification, extraction, routing
- Template-based generation
- Summarization of well-structured input
- High-volume real-time applications

**Budget guidance:** Keep budgets modest for Haiku. 4000-10000 tokens covers most use cases where thinking helps. Higher budgets eat into Haiku's speed advantage.

### "Think" word sensitivity

Like Sonnet 4.5, Haiku 4.5 may be sensitive to "think" variants when extended thinking is disabled. Use alternatives:

| Avoid | Use instead |
|---|---|
| think | consider, evaluate, assess |
| think about | examine, reflect on, weigh |
| think through | reason through, work through |
| think carefully | evaluate carefully, assess thoroughly |

## Prefilled responses — supported

Haiku 4.5 supports prefilled assistant responses. This is especially useful for Haiku since tight output control is important:

```python
# Force JSON array output
messages=[
    {"role": "user", "content": "List the top 3 entities: ..."},
    {"role": "assistant", "content": "["}
]

# Force direct answer
messages=[
    {"role": "user", "content": "What category? ..."},
    {"role": "assistant", "content": "Category:"}
]
```

However, consider Structured Outputs as the primary approach for forward compatibility.

## Tool use patterns

### Keep tool schemas simple

Haiku handles tool calling well but benefits from simpler schemas. Minimize optional parameters, keep descriptions concise, and use enums where possible:

```python
# Good: Simple, constrained tool
{
    "name": "classify_ticket",
    "description": "Classify a support ticket",
    "input_schema": {
        "type": "object",
        "properties": {
            "category": {
                "type": "string",
                "enum": ["billing", "technical", "account", "other"]
            },
            "priority": {
                "type": "string",
                "enum": ["low", "medium", "high", "urgent"]
            }
        },
        "required": ["category", "priority"]
    }
}
```

### Parallel tool calling

Haiku 4.5 supports parallel tool calls. Enable with the same prompt pattern:

```text
If you intend to call multiple tools and there are no dependencies between them, make all independent tool calls in parallel.
```

### Router pattern

A powerful pattern is using Haiku as a fast router that delegates to larger models:

```text
You are a request router. Analyze the user's message and determine which specialist should handle it. Respond with exactly one of: "simple" (Haiku can handle), "moderate" (needs Sonnet), "complex" (needs Opus).

Criteria:
- simple: factual questions, basic classification, simple extraction, short summaries
- moderate: multi-step reasoning, code generation, detailed analysis
- complex: research tasks, long-horizon planning, nuanced creative work
```

## Controlling output format

### Enforce concise output

Haiku's speed advantage comes partly from shorter outputs. Encourage conciseness:

```text
Respond concisely. Use the minimum words necessary to fully answer the question. Do not include preamble, caveats, or unnecessary context.
```

### JSON output

For structured extraction, combine instructions with Structured Outputs:

```text
Extract the requested information from the text. Return ONLY valid JSON matching the provided schema. No markdown formatting, no code fences, no explanation — just the JSON object.
```

### XML for sectioned output

When you need multiple distinct pieces of information:

```text
Respond using the following XML structure:
<analysis>
  <summary>One-sentence summary</summary>
  <category>Category label</category>
  <confidence>high/medium/low</confidence>
  <reasoning>Brief explanation</reasoning>
</analysis>
```

## Optimizing Haiku for high-volume workloads

### Batch processing

When processing many items, Haiku excels with the Message Batches API:

```python
# Process items in batches for 50% cost reduction
batch = client.messages.batches.create(
    requests=[
        {
            "custom_id": f"item-{i}",
            "params": {
                "model": "claude-haiku-4-5-20251001",
                "max_tokens": 256,
                "messages": [{"role": "user", "content": item}]
            }
        }
        for i, item in enumerate(items)
    ]
)
```

### Token efficiency tips

- Set `max_tokens` to the minimum needed (256 for classification, 1024 for extraction, etc.)
- Use concise system prompts — every token in the system prompt is processed per request
- Prefer few-shot examples over lengthy instructions when possible
- Strip unnecessary whitespace and formatting from input data

### Caching for repeated system prompts

Use prompt caching to reduce costs when the same system prompt processes many inputs:

```python
client.messages.create(
    model="claude-haiku-4-5-20251001",
    max_tokens=256,
    system=[{
        "type": "text",
        "text": "Your detailed system prompt here...",
        "cache_control": {"type": "ephemeral"}
    }],
    messages=[{"role": "user", "content": variable_input}]
)
```

Cached prompt tokens are 90% cheaper — critical for high-volume Haiku workloads.

## Context awareness

Haiku 4.5 features context awareness and can track its remaining context window. This is relevant for longer Haiku conversations or agentic use cases.

## Preventing common Haiku 4.5 pitfalls

### Under-specifying output format

Haiku is more likely than larger models to vary output format if not constrained. Always specify exact format.

### Overloading a single prompt

Don't ask Haiku to do too many things at once. Break complex workflows into a pipeline of focused calls.

### Using thinking when speed matters

If your use case is latency-sensitive, disable thinking. Thinking adds valuable reasoning but at the cost of Haiku's primary advantage: speed.

### Expecting Opus-level inference

Don't assume Haiku will fill in gaps. Be explicit about every aspect of the task. What's obvious to Opus may need spelling out for Haiku.

### Minimizing hallucinations

Haiku is more prone to confident but incorrect responses than larger models. Mitigate:

```text
Only respond based on information explicitly present in the provided text. If the answer is not clearly stated in the text, respond with "NOT_FOUND" rather than inferring or guessing. Never fabricate information.
```

## Common Haiku 4.5 use case templates

### Classification

```text
Classify the following text into exactly one category: {categories}.
Respond with ONLY the category label.

Text: {input}
Category:
```

### Entity extraction

```text
Extract the following fields from the text below. Return a JSON object.
Fields: {field_definitions}
If a field is not found, use null.

Text: {input}
```

### Summarization

```text
Summarize the following text in {N} sentences or fewer. Focus on {aspect}. Do not include information not present in the original text.

Text: {input}
```

### Content moderation

```text
Evaluate the following content against these rules:
{rules}

Respond with a JSON object:
{"allowed": true/false, "reason": "brief explanation if not allowed"}

Content: {input}
```

### Routing / triage

```text
Analyze the user request and determine the appropriate handler.
Respond with exactly one of: {handler_list}

Request: {input}
Handler:
```

## Quick reference: System prompt template

```text
You are [role].

[1-2 sentence context about what this system does and why it matters]

[Exact output format specification — be precise]

[2-3 few-shot examples if applicable]

[Constraints: max length, forbidden behaviors, edge case handling]
```

Keep Haiku system prompts focused and concise. Every unnecessary token costs latency and money at scale.

## Haiku vs. Sonnet vs. Opus decision matrix

| Factor | Haiku 4.5 | Sonnet 4.5 | Opus 4.6 |
|---|---|---|---|
| Speed | Fastest | Fast | Moderate |
| Cost | Lowest | Mid | Highest |
| Reasoning depth | Good | Strong | Strongest |
| Best for | Classification, extraction, routing, high-volume | Coding, agentic tasks, balanced workloads | Complex reasoning, long-horizon, research |
| Thinking | Manual budget (use sparingly) | Manual budget | Adaptive (auto-calibrates) |
| Prefill support | Yes | Yes | No |
| Few-shot sensitivity | High (benefits most) | Moderate | Lower (infers more from instructions) |
