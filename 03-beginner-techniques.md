# Basic Techniques & Examples

> **Level:** Beginner

Now that you understand the fundamentals, let's explore practical techniques you can use immediately. These methods will dramatically improve your results with AI models.

## 🎯 Technique 1: Role Prompting

Assign a specific role or persona to the AI for more targeted responses:

> 📝 **Example: Expert Role**
> 
> ```
> You are a senior software engineer with 15 years of experience 
> in Python development. Review this code and suggest improvements 
> focusing on performance and readability:
> 
> def calc(x):
>     s = 0
>     for i in range(x):
>         s = s + i
>     return s
> ```
> 
> **Why it works:** The AI adopts the expertise and perspective of the assigned role.

> 📝 **Example: Teaching Role**
> 
> ```
> You are a patient math teacher explaining concepts to a 
> struggling student. Explain fractions using real-world 
> examples a 10-year-old would understand.
> ```

## 🎯 Technique 2: Format Specification

Explicitly define the output format you want:

### Lists and Bullet Points

```
List 5 benefits of exercise. Format as a numbered list 
with a brief 1-sentence explanation for each.
```

### Tables

```
Compare Python and JavaScript in a table with columns:
Feature | Python | JavaScript
Include rows for: Typing, Use Cases, Learning Curve, Performance
```

### JSON Output

```
Extract key information from this text and format as JSON:
'The meeting is on March 15th at 2pm in Conference Room B 
with John and Sarah to discuss the Q2 budget.'

Output format:
{
  "date": "",
  "time": "",
  "location": "",
  "attendees": [],
  "purpose": ""
}
```

## 🎯 Technique 3: Constraint Setting

Add constraints to guide the AI's response:

### Length Constraints

```
"Explain photosynthesis in exactly 3 sentences."
"Write a tweet (max 280 characters) about the importance of sleep."
"Summarize this article in 50 words or less."
```

### Style Constraints

```
"Explain blockchain technology using only words a 5-year-old would know."
"Write a product description in the style of a luxury brand."
"Describe your morning routine in Shakespearean English."
```

### Content Constraints

```
Suggest 5 dinner recipes that:
- Take less than 30 minutes
- Use only ingredients from a typical pantry
- Are vegetarian
- Cost under $10 to make
```

## 🎯 Technique 4: Step-by-Step Instructions

Break complex tasks into clear steps:

> 📝 **Example: Process Breakdown**
> 
> ```
> I want to start a vegetable garden. Help me by:
> 1. First, list 5 easiest vegetables for beginners
> 2. Then, explain what each needs to grow (sun, water, soil)
> 3. Next, suggest a layout for a 4x8 foot raised bed
> 4. Finally, create a weekly maintenance checklist
> ```

## 🎯 Technique 5: Example-Based Prompting

Show the AI exactly what you want with examples:

### Classification Example

```
Classify these customer feedback comments:

Examples:
'Great product, fast shipping!' → Positive
'Broke after one week, terrible quality' → Negative
'It's okay, does what it says' → Neutral

Now classify:
'The color was different than expected but works fine'
'Best purchase I've made this year!'
'Customer service never responded to my complaint'
```

### Transformation Example

```
Convert informal text to professional email:

Informal: 'hey, can't make it tomorrow, something came up'
Professional: 'Dear [Name], I regret to inform you that I 
will be unable to attend our scheduled meeting tomorrow due 
to an unforeseen conflict. Please let me know when we can 
reschedule. Best regards'

Now convert:
'yo the project's gonna be late, stuff happened'
```

## 🎯 Technique 6: Question Reframing

Instead of asking directly, frame your request differently:

```
❌ Direct: "What should I write about?"
✅ Reframed: "If you were a content strategist for a tech blog, 
   what 5 trending topics would you recommend covering this week?"

❌ Direct: "Help me with my resume"
✅ Reframed: "What are the top 3 things hiring managers look for 
   in a software engineer resume in 2024?"
```

## 🎯 Technique 7: Negative Prompting

Tell the AI what NOT to do:

```
Explain machine learning, but:
- Do NOT use technical jargon
- Do NOT mention neural networks
- Do NOT exceed 100 words
- Do NOT use analogies to the human brain
```

## 🎯 Technique 8: Perspective Shifting

Ask the AI to consider multiple viewpoints:

```
Analyze the pros and cons of remote work from three perspectives:
1. An employee with young children
2. A startup CEO
3. A commercial real estate investor

For each perspective, provide 2 pros and 2 cons.
```

## 🎯 Technique 9: Iterative Refinement

Build on previous responses:

> 📝 **Example Conversation Flow**
> 
> **Round 1:**
> ```
> "Give me 5 ideas for a mobile app"
> ```
> 
> **Round 2:**
> ```
> "I like idea #3 (fitness tracker). Expand on it with 
> specific features and how it differs from competitors."
> ```
> 
> **Round 3:**
> ```
> "Great! Now create a user persona for the target audience 
> of this app."
> ```

## 🎯 Technique 10: Template Filling

Provide a template for consistent outputs:

```
Fill in this blog post template:

Title: [Catchy title about {topic}]
Introduction: [Hook + 2 sentence overview]
Main Points:
- Point 1: [Topic sentence + explanation]
- Point 2: [Topic sentence + explanation]  
- Point 3: [Topic sentence + explanation]
Conclusion: [Summary + call to action]

Topic: Benefits of learning to code
```

## 📊 Technique Comparison

| Technique | Best For | Difficulty |
|-----------|----------|------------|
| Role Prompting | Specialized knowledge, specific tone | Easy |
| Format Specification | Structured data, consistent output | Easy |
| Constraint Setting | Focused, bounded responses | Easy |
| Step-by-Step | Complex tasks, learning | Medium |
| Example-Based | Classification, transformation | Medium |
| Iterative Refinement | Deep exploration, refinement | Medium |

> 💡 **Pro Tip: Combine Techniques**
> 
> The most effective prompts often combine multiple techniques. For example: Role + Format + Constraints = highly targeted output!

> 📝 **Practice Exercise: Technique Application**
> 
> Create prompts using each technique:
> 1. **Role:** Get cooking advice from a Italian chef
> 2. **Format:** Get a comparison in table format
> 3. **Constraints:** Get a 100-word story with a twist ending
> 4. **Examples:** Classify emotions in text
> 5. **Combined:** Use 3 techniques in one prompt

## 📚 Key Takeaways

- Role prompting gives AI expertise and perspective
- Format specification ensures usable output structure
- Constraints keep responses focused and relevant
- Examples show AI exactly what you want
- Combining techniques creates powerful, precise prompts

## 🎯 Practice Exercises

### Exercise 1: Role Prompting Practice
**Task:** Write 3 different versions of a prompt asking for Python code review, each with a different role:
1. Junior developer
2. Senior software engineer  
3. Security expert

**Compare:** How does the role affect the type of feedback you receive?

### Exercise 2: Format Specification Challenge
**Task:** Ask an AI to explain "machine learning" in these different formats:
1. 5 bullet points
2. A 200-word summary
3. A table with pros/cons
4. A step-by-step guide

**Compare:** Which format gives you the most useful information?

### Exercise 3: Constraint Setting Practice
**Task:** Write prompts with these constraints:
1. "Explain quantum computing in 50 words or less"
2. "Explain quantum computing without using technical jargon"
3. "Explain quantum computing using only analogies"

**Compare:** How do constraints affect the quality and style of responses?

### Exercise 4: Template Creation
**Task:** Create a reusable template for:
- Code review requests
- Content generation
- Problem solving

**Template Structure:**
```xml
<template name="your_template">
<role>[Your role here]</role>
<task>[Your task here]</task>
<format>[Your format here]</format>
<constraints>[Your constraints here]</constraints>
</template>
```

### Exercise 5: Real-World Application
**Task:** Choose a real task you need help with (work, study, personal project) and apply 3 different techniques from this chapter.

**Document:**
- Original prompt
- Improved prompts using different techniques
- Results comparison
- Which technique worked best and why

**Time to complete:** 30-45 minutes

---

**Previous:** [← Core Concepts & Fundamentals](02-beginner-fundamentals.md) | **Next:** [Advanced Techniques →](04-intermediate-advanced.md)