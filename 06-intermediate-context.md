# Context & Memory Management

> **Level:** Intermediate

Understanding how to manage context is crucial for effective prompt engineering. In this section, you'll learn how to work with AI's context window and maintain coherent conversations.

## 🧠 Understanding Context Windows

Every AI model has a limited "context window" - the amount of text it can consider at once:

| Model | Context Window | Approximate Words |
|-------|----------------|-------------------|
| GPT-3.5 | 4K-16K tokens | 3,000-12,000 words |
| GPT-4 | 8K-128K tokens | 6,000-96,000 words |
| Claude 3 | 200K tokens | ~150,000 words |
| Gemini Pro | 32K tokens | ~24,000 words |

> 💡 **Token Estimation**
> 
> 1 token ≈ 4 characters in English ≈ 0.75 words. A typical paragraph is about 100 tokens.

## 🎯 Context Management Strategies

### 1. Front-Loading Important Information

Put the most important information at the beginning:

```
IMPORTANT CONTEXT:
- You are a medical AI assistant
- Always recommend consulting a doctor
- Never provide specific dosage information
- Focus on general health information

Now answer this question: What helps with headaches?
```

### 2. Hierarchical Context

Organize context from general to specific:

```
CONTEXT HIERARCHY:

[ROLE] You are an expert Python developer
[GOAL] Help me optimize this code for production
[CONSTRAINTS] Must maintain backward compatibility
[STYLE] Follow PEP 8 standards
[TASK] Review and improve this function:

def process_data(data):
    result = []
    for item in data:
        if item != None:
            result.append(item * 2)
    return result
```

### 3. Context Summarization

Summarize previous context when it gets long:

```
SUMMARY OF PREVIOUS DISCUSSION:
- We're building a task management app
- Using React frontend, Node.js backend
- Decided on PostgreSQL database
- Current focus: user authentication

Now, let's discuss the login flow implementation...
```

## 🔄 Maintaining Conversation State

### Technique 1: Explicit State Tracking

```
CURRENT STATE:
- Topic: Planning a wedding
- Budget: $30,000
- Guest count: 150
- Date: June 2025
- Venue: Not decided
- Catering: Not decided

Based on this state, help me choose a venue.
```

### Technique 2: Reference Previous Messages

```
As we discussed earlier, the project has three phases.
Now focusing on Phase 2 (the one we identified as most 
critical), what are the specific deliverables?
```

### Technique 3: Checkpoint Creation

```
Let's create a checkpoint of our progress:

DECISIONS MADE:
1. Using Python for backend
2. PostgreSQL for database
3. REST API architecture

OPEN QUESTIONS:
1. Authentication method?
2. Deployment platform?

Now let's address question #1...
```

## 📚 Context Window Optimization

### Strategy 1: Remove Redundancy

```
❌ "The user John Smith, who is a user of our system, 
   the user wants to update his user profile..."

✅ "John Smith wants to update his profile..."
```

### Strategy 2: Use Abbreviations

```
Context: PE = Product Engineering, QA = Quality Assurance, 
PM = Product Manager

The PE team needs to coordinate with QA before the PM 
can schedule the release.
```

### Strategy 3: Structured Data

```
User Profile:
Name: John Doe
Role: Developer
Skills: Python, JavaScript, SQL
Experience: 5 years
Current Project: E-commerce platform

Based on this profile, suggest learning resources.
```

## 🎯 Long Conversation Management

### The Rolling Summary Technique

> 📝 **Example: Multi-Turn Conversation**
> 
> **Turn 1:**
> ```
> "I'm planning a mobile app for fitness tracking"
> ```
> 
> **Turn 2:**
> ```
> "Context: Planning fitness tracking mobile app.
> New topic: What features should it have?"
> ```
> 
> **Turn 3:**
> ```
> "Context: Fitness app with step counting, workout logging, 
> and progress charts.
> New topic: What tech stack should I use?"
> ```
> 
> **Turn 4:**
> ```
> "Context: Fitness app, features: steps/workouts/charts, 
> tech: React Native + Firebase.
> New topic: How to monetize it?"
> ```

### Context Pruning

Remove irrelevant context as conversation evolves:

```
UPDATED CONTEXT (removed outdated info):
- Project: E-commerce platform
- Current phase: Payment integration
- Tech stack: Node.js, Stripe API
- Deadline: 2 weeks

[Previous discussion about UI design is no longer relevant]
Now let's discuss error handling for payments...
```

## 🔧 Context for Different Use Cases

### Code Review Context

```
CODE REVIEW CONTEXT:
Language: Python 3.11
Framework: FastAPI
Standards: PEP 8, type hints required
Focus areas: Security, performance, error handling

Review this endpoint:
[paste code]
```

### Content Creation Context

```
CONTENT BRIEF:
Audience: Small business owners (non-technical)
Tone: Friendly, encouraging, practical
Goal: Explain benefits of cloud computing
Length: 800 words
Format: Blog post with subheadings
Keywords to include: cost savings, scalability, security

Write the blog post:
```

### Analysis Context

```
ANALYSIS FRAMEWORK:
Data: Q3 sales figures
Metrics to analyze: Revenue, growth rate, customer acquisition
Comparison: vs Q2 and vs same quarter last year
Output: Executive summary with 3 key insights

Data:
[paste data]

Analyze:
```

## ⚠️ Context Pitfalls

> **Common Mistakes**
> 
> - **Context overload:** Too much irrelevant information
> - **Context starvation:** Not enough information
> - **Context drift:** Losing track of original goal
> - **Context conflict:** Contradictory information
> - **Context decay:** Important details getting "forgotten"

## 📊 Context Management Checklist

- [ ] Is the context relevant to the current task?
- [ ] Is important information at the beginning?
- [ ] Is the context concise and non-redundant?
- [ ] Are there clear boundaries between sections?
- [ ] Is previous context summarized when needed?
- [ ] Are abbreviations and references clear?

> 📝 **Practice Exercise: Context Management**
> 
> Complete these challenges:
> 1. Write a prompt with hierarchical context for a code review
> 2. Create a rolling summary for a 5-turn conversation
> 3. Optimize a verbose prompt to use fewer tokens
> 4. Design a context template for a specific use case

## 📚 Key Takeaways

- Context windows are limited - use them wisely
- Front-load important information
- Use hierarchical structure for complex context
- Summarize previous context in long conversations
- Remove redundancy and use structured formats
- Track state explicitly for multi-turn conversations

---

**Previous:** [← Chain of Thought & Reasoning](05-intermediate-chain.md) | **Next:** [Complex Multi-Step Prompts →](07-expert-complex.md)