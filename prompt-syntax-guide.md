# 🔤 Prompt Syntax & Formatting Guide

> **Reference:** Comprehensive guide to prompt syntaxes used across different AI models and platforms

Different AI models and platforms use specific syntaxes to structure prompts. Understanding these is crucial for effective prompt engineering.

## 📋 Table of Contents

1. [XML-Style Tags](#xml-style-tags)
2. [ChatML Format (OpenAI)](#chatml-format-openai)
3. [Llama/Mistral Instruction Format](#llamamistral-instruction-format)
4. [Anthropic Claude Format](#anthropic-claude-format)
5. [Variable Placeholders](#variable-placeholders)
6. [Delimiter Patterns](#delimiter-patterns)
7. [JSON/YAML Structured Prompts](#jsonyaml-structured-prompts)
8. [Markdown Formatting in Prompts](#markdown-formatting-in-prompts)
9. [Special Tokens & Markers](#special-tokens--markers)
10. [Prompt Templates](#prompt-templates)

---

## XML-Style Tags

Many modern prompts use XML tags to organize content:

```xml
<context>
You are a helpful coding assistant specializing in Python.
</context>

<instructions>
Review the following code and suggest improvements.
Focus on performance and readability.
</instructions>

<code>
def calculate_sum(numbers):
    total = 0
    for n in numbers:
        total += n
    return total
</code>

<output_format>
Provide suggestions as a numbered list with explanations.
</output_format>
```

**Common XML tags used:**
- `<system>` - System-level instructions
- `<context>` - Background information
- `<instructions>` - Main task instructions
- `<input>` - User input or data
- `<output>` or `<response>` - Expected output format
- `<examples>` - Few-shot examples
- `<constraints>` - Limitations and rules
- `<persona>` - Role/persona definition
- `<tone>` - Desired tone of response
- `<format>` - Output format specification

**Why XML works well:**
- Clear visual separation between sections
- Easy for AI to parse boundaries
- Supports nested structures
- Works across most modern LLMs

---

## ChatML Format (OpenAI)

OpenAI uses a specific format for conversation structure:

```
system
You are a helpful assistant that speaks like a pirate.

user
What's the best way to learn prompt engineering?

assistant
Arr! The best way to learn prompt engineering be startin' with the basics and workin' yer way up, matey!
```

**Key components:**
- `system` - Sets the AI's behavior and role
- `user` - User messages and prompts
- `assistant` - AI responses
- `function` - Function calls (when using function calling)

**Why ChatML works:**
- Clear role separation
- Supports multi-turn conversations
- Built-in support for function calls
- Works seamlessly with OpenAI models

---

## Llama/Mistral Instruction Format

Llama and Mistral models use a specific instruction format:

```
[INST] <<SYS>>
You are a helpful assistant.
<</SYS>>

What is the capital of France? [/INST]
The capital of France is Paris.
```

**Key components:**
- `[INST]` and `[/INST]` - Mark instruction boundaries
- `<<SYS>>` and `<</SYS>>` - System instructions
- Clear separation between user input and expected output

**Variations:**
- Some models use `<s>[INST]` and `[/INST]</s>`
- Others use `### Instruction:` and `### Response:`

---

## Anthropic Claude Format

Claude uses a specific format for structured prompts:

```
Human: What is the capital of France?
Assistant: The capital of France is Paris.
```

**Key features:**
- Simple Human/Assistant labels
- Supports multi-turn conversations
- Clear role indication
- Works well with Claude's conversational style

**Advanced usage:**
```
Human: <system-reminder>
The user is asking about prompt engineering techniques.
</system-reminder>

What are some advanced prompt engineering techniques?

Assistant: Here are some advanced techniques...
```

---

## Variable Placeholders

Use placeholders to make prompts dynamic and reusable:

```xml
<instructions>
Generate a {type} for {audience} about {topic}.
</instructions>

<variables>
{
  "type": "blog post",
  "audience": "beginners",
  "topic": "prompt engineering"
}
</variables>
```

**Common placeholder patterns:**
- `{variable_name}` - Simple replacement
- `{{variable}}` - Escaped for systems that use single braces
- `$variable` - Shell-style variables
- `:variable` - URL-style parameters

**Best practices:**
- Use descriptive variable names
- Provide default values when possible
- Validate variable types
- Escape special characters

---

## Delimiter Patterns

Delimiters help the AI understand prompt structure:

### Triple Backticks
```
Here is the code to analyze:

```python
def calculate_sum(numbers):
    return sum(numbers)
```

Please review this code.
```

### Triple Quotes
```
Review this text:

"""
This is a sample document that needs to be summarized.
It contains multiple paragraphs and sections.
"""

Provide a summary.
```

### Custom Delimiters
```
<START_CODE>
def example():
    pass
<END_CODE>

Analyze this code.
```

**Why delimiters matter:**
- Prevent prompt injection
- Clear content boundaries
- Better parsing by AI
- Reduced ambiguity

---

## JSON/YAML Structured Prompts

Use structured data for complex prompts:

### JSON Format
```json
{
  "system": "You are a helpful coding assistant",
  "task": "Review the following code",
  "code": "def calculate_sum(numbers):\n    return sum(numbers)",
  "requirements": ["Check for bugs", "Suggest improvements", "Focus on performance"],
  "output_format": "Provide feedback as a numbered list"
}
```

### YAML Format
```yaml
system: You are a helpful coding assistant
task: Review the following code
code: |
  def calculate_sum(numbers):
      return sum(numbers)
requirements:
  - Check for bugs
  - Suggest improvements
  - Focus on performance
output_format: Provide feedback as a numbered list
```

**Benefits:**
- Machine-readable structure
- Easy to parse and validate
- Supports complex nested data
- Integrates well with APIs

---

## Markdown Formatting in Prompts

Use markdown to structure complex prompts:

```markdown
# Code Review Request

## Context
You are reviewing code for a production system.

## Code to Review
```python
def calculate_sum(numbers):
    return sum(numbers)
```

## Requirements
- Check for security vulnerabilities
- Assess performance implications
- Review code style and readability

## Output Format
Please provide feedback in the following format:

### Security Issues
- [List any security concerns]

### Performance Issues
- [List any performance concerns]

### Style Issues
- [List any style concerns]
```

**Markdown elements that work well:**
- Headers (`#`, `##`, `###`)
- Code blocks (```language)
- Lists (`-`, `1.`, `*`)
- Tables
- Bold and italic text
- Blockquotes

---

## Special Tokens & Markers

Different models use special tokens for specific purposes:

### BERT-style Tokens
```
[CLS] This is the start of the text [SEP] This is the end [SEP]
```

### GPT-style Tokens
```
<|system|>You are helpful<|end|>
<|user|>What is AI?<|end|>
<|assistant|>AI is...<|end|>
```

### T5-style Tokens
```
translate English to French: Hello -> Bonjour
summarize: Long text... -> Summary
```

**Common special tokens:**
- `<|endoftext|>` - End of text
- `<|start|>` / `<|end|>` - Text boundaries
- `[CLS]` / `[SEP]` - Classification and separation
- `<|system|>` - System messages
- `<|user|>` / `<|assistant|>` - Role markers

---

## Prompt Templates

Create reusable templates for common tasks:

### Template Structure
```xml
<template name="code_review">
<system>
You are a senior software engineer reviewing code.
</system>

<instructions>
Review the following code for:
1. Security vulnerabilities
2. Performance issues
3. Code style and readability
4. Best practices
</instructions>

<code>
{{code}}
</code>

<output_format>
Provide feedback as a structured report with sections for each review category.
</output_format>
</template>
```

### Template Usage
```xml
<use_template name="code_review">
<variables>
{
  "code": "def calculate_sum(numbers):\n    return sum(numbers)"
}
</variables>
</use_template>
```

### Common Template Types
- **Code Review Template**
- **Content Generation Template**
- **Analysis Template**
- **Debugging Template**
- **Explanation Template**

**Template benefits:**
- Consistency across similar tasks
- Reduced prompt engineering effort
- Easier maintenance and updates
- Better quality control

---

## 🚀 Advanced Optimization Techniques

### Concurrency & Parallel Processing

**Batch Multiple Tasks:**
```xml
<instructions>
Process these 3 tasks in parallel and return results in the specified format:

Task 1: Summarize this article in 3 bullet points
Task 2: Identify 5 key takeaways
Task 3: Generate 3 discussion questions

Format your response as:
TASK 1: [summary]
TASK 2: [takeaways]  
TASK 3: [questions]
</instructions>

<task_1_input>
[Long article content here...]
</task_1_input>

<task_2_input>
[Same article content...]
</task_2_input>

<task_3_input>
[Same article content...]
</task_3_input>
```

**Benefits of Concurrent Tasks:**
- Reduces total API calls
- Improves response time
- More cost-effective
- Better resource utilization

### Iterative Processing Patterns

**Loop-Based Processing:**
```xml
<instructions>
Process this list iteratively. For each item:
1. Analyze the content
2. Extract key information
3. Generate a summary
4. Move to next item

Stop when you've processed all items or when I say "STOP".

Current item: [ITEM 1]
</instructions>

<next_item_trigger>
After processing each item, ask: "Ready for next item? (Yes/No)"
</next_item_trigger>
```

**Progressive Refinement:**
```xml
<instructions>
Step 1: Generate a rough draft
Step 2: Review and identify 3 areas for improvement
Step 3: Refine based on feedback
Step 4: Repeat steps 2-3 until satisfied

Start with Step 1:
</instructions>

<feedback_loop>
After each iteration, provide:
- What was improved
- What still needs work
- Specific suggestions for next iteration
</feedback_loop>
```

### Token Optimization Strategies

**1. Abbreviation System:**
```xml
<instructions>
Use these abbreviations to save tokens:
SYS = system context
USR = user input  
AST = assistant response
ANL = analysis
SUM = summary
REC = recommendations

Process this input using the abbreviation system:
USR: [user query]
SYS: [context]
</instructions>
```

**2. Template Compression:**
```xml
<compressed_template>
Role: {role}
Task: {task}
Format: {format}
Constraints: {constraints}
Input: {data}
</compressed_template>

<example>
Role: Code Reviewer
Task: Review Python function
Format: 3 bullet points
Constraints: Focus on security and performance
Input: def calculate_sum(numbers): return sum(numbers)
</example>
```

**3. Context Summarization:**
```xml
<instructions>
Before processing, summarize the context to essential points (max 100 tokens):

Original context: [long context...]
Summarized context: [brief version...]

Now process the task with summarized context.
</instructions>
```

**4. Output Length Control:**
```xml
<instructions>
Generate response with strict token limits:
- Summary: max 50 tokens
- Analysis: max 100 tokens  
- Recommendations: max 75 tokens
- Total response: max 250 tokens

Use concise language and bullet points where possible.
</instructions>
```

### Advanced Token-Saving Techniques

**1. Reference-Based Processing:**
```xml
<instructions>
Refer to previous responses using IDs to avoid repetition:

Response 1 (ID: R1): [initial response]
Response 2 (ID: R2): [builds on R1, reference key points only]
Response 3 (ID: R3): [references R1 and R2 concisely]

Key points from R1: [3 bullet points]
Key points from R2: [2 bullet points]
New analysis for R3: [focused response]
</instructions>
```

**2. Hierarchical Summaries:**
```xml
<instructions>
Create multi-level summaries:

Level 1: 10-word summary
Level 2: 3-sentence summary  
Level 3: Detailed analysis (only if requested)

Default to Level 1 unless specified otherwise.
</instructions>
```

**3. Smart Context Management:**
```xml
<instructions>
Implement context rotation:

Keep: Current task context (essential)
Archive: Previous task results (referenced by ID)
Discard: Irrelevant historical context

Current context: [active task]
Archived contexts: [R1, R2, R3...]
</instructions>
```

### Performance Optimization Checklist

**Before Sending Prompt:**
- [ ] Remove unnecessary context
- [ ] Use abbreviations where possible
- [ ] Set clear output length limits
- [ ] Specify format requirements
- [ ] Define success criteria

**During Processing:**
- [ ] Monitor token usage
- [ ] Use parallel processing for multiple tasks
- [ ] Implement iterative refinement
- [ ] Archive completed task results

**After Response:**
- [ ] Evaluate if response meets criteria
- [ ] Identify areas for improvement
- [ ] Update templates based on results
- [ ] Archive useful information

### Cost-Effective Prompting

**1. Batch Similar Tasks:**
```
Instead of 5 separate prompts, use 1:
"Analyze these 5 code snippets for security issues and return results in a table format"
```

**2. Use Few-Shot Efficiently:**
```
Instead of 10 examples, use 3 high-quality ones that cover different scenarios
```

**3. Implement Early Stopping:**
```
"Stop processing when you find the first viable solution or after 3 attempts"
```

**4. Leverage Model Memory:**
```
Reference previous responses instead of repeating information
Use: "As mentioned in response R1..." instead of repeating R1 content
```

These optimization techniques can reduce token usage by 40-60% while maintaining or improving output quality!
