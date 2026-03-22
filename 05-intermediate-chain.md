# Chain of Thought & Reasoning

> **Level:** Intermediate

Chain of Thought (CoT) prompting is one of the most powerful techniques in prompt engineering. It enables AI to show its reasoning process, leading to more accurate and reliable outputs.

## 🧠 What is Chain of Thought?

Chain of Thought prompting encourages the AI to break down complex problems into intermediate reasoning steps, rather than jumping directly to an answer.

> 📝 **Basic Example**
> 
> **Without CoT:**
> ```
> Q: A store has 45 apples. They sell 12 in the morning and 
> receive a shipment of 30 in the afternoon. How many apples 
> do they have?
> A: 63
> ```
> 
> **With CoT:**
> ```
> Q: A store has 45 apples. They sell 12 in the morning and 
> receive a shipment of 30 in the afternoon. How many apples 
> do they have?
> 
> Let me solve this step by step:
> 1. Starting inventory: 45 apples
> 2. Morning sales: 45 - 12 = 33 apples remaining
> 3. Afternoon shipment: 33 + 30 = 63 apples
> A: 63 apples
> ```

## 🎯 Types of Chain of Thought

### 1. Zero-Shot CoT

Simply asking the AI to think step by step:

```
Solve this problem step by step:

If a train travels at 60 mph for 2.5 hours, then at 80 mph 
for 1.5 hours, what is the total distance traveled?
```

Magic phrases that trigger CoT:
- "Let's think step by step"
- "Walk me through your reasoning"
- "Explain your thought process"
- "Break this down into steps"

### 2. Few-Shot CoT

Providing examples of step-by-step reasoning:

```
Solve these math problems showing your work:

Q: If 3 notebooks cost $7.50, how much do 8 notebooks cost?
A: Let me solve this step by step:
1. Find price per notebook: $7.50 ÷ 3 = $2.50 per notebook
2. Calculate cost for 8: $2.50 × 8 = $20.00
Answer: $20.00

Q: A rectangle has a perimeter of 36 cm. If the length is 
twice the width, what are the dimensions?
A: Let me solve this step by step:
```

### 3. Structured CoT

Forcing a specific reasoning structure:

```
Analyze this business decision using structured reasoning:

Decision: Should we launch Product X in Q2?

GIVEN INFORMATION:
- Development cost: $500K
- Expected Q2 revenue: $800K
- Competitor launching similar product in Q3
- Team is at 90% capacity

REASONING:
Step 1 - Financial Analysis: [analyze costs vs revenue]
Step 2 - Market Timing: [consider competitor timing]
Step 3 - Resource Assessment: [evaluate team capacity]
Step 4 - Risk Analysis: [identify potential risks]

CONCLUSION: [recommendation with justification]
```

## 🔬 CoT for Different Domains

### Code Debugging

```
Debug this code by tracing through it step by step:

def mystery(n):
    if n <= 1:
        return n
    return mystery(n-1) + mystery(n-2)

print(mystery(5))

Trace the execution:
1. mystery(5) calls...
2. mystery(4) calls...
[continue tracing]
Final output: [what does it print?]
```

### Ethical Reasoning

```
Analyze this ethical dilemma step by step:

A self-driving car must choose between:
A) Swerving and hitting 1 pedestrian
B) Continuing straight and hitting 3 pedestrians

Reasoning framework:
1. Identify stakeholders
2. Apply utilitarian perspective
3. Apply deontological perspective
4. Apply virtue ethics perspective
5. Synthesize considerations
6. Present nuanced conclusion
```

### Creative Problem Solving

```
Design a solution for urban parking using CoT:

Problem: City center has 50% parking shortage

Step 1 - Understand: Why is there a shortage?
Step 2 - Constraints: What limits our solutions?
Step 3 - Ideate: Generate 5 potential solutions
Step 4 - Evaluate: Pros/cons of each solution
Step 5 - Select: Best solution with reasoning
Step 6 - Plan: Implementation steps
```

## 🎯 Advanced CoT Techniques

### Tree of Thought

Exploring multiple reasoning paths:

```
Solve this puzzle by exploring multiple paths:

You have 8 balls. One is heavier. Using a balance scale 
only twice, find the heavy ball.

Path A: Divide into groups of 3, 3, 2
- First weighing: [3 vs 3]
- If balanced: [continue path]
- If unbalanced: [continue path]

Path B: Divide into groups of 4, 4
- First weighing: [4 vs 4]
- Then: [continue path]

Which path leads to guaranteed solution?
```

### Self-Verification CoT

Building verification into the reasoning:

```
Solve and verify your answer:

Problem: What is 17 × 24?

Solution:
1. Break down: 17 × 24 = 17 × (20 + 4)
2. Calculate: (17 × 20) + (17 × 4)
3. = 340 + 68
4. = 408

Verification:
- Check: 408 ÷ 17 = 24 ✓
- Estimate: 17 × 24 ≈ 20 × 25 = 500 (close enough) ✓
- Alternative calc: 17 × 24 = (15+2) × 24 = 360 + 48 = 408 ✓

Final answer: 408
```

### Comparative CoT

Comparing multiple approaches:

```
Compare three approaches to solving this problem:

Problem: Reduce customer churn by 20%

Approach 1 - Price Reduction:
Reasoning: [step by step]
Pros: [...]
Cons: [...]

Approach 2 - Loyalty Program:
Reasoning: [step by step]
Pros: [...]
Cons: [...]

Approach 3 - Product Improvement:
Reasoning: [step by step]
Pros: [...]
Cons: [...]

Best approach: [with justification]
```

## 📊 When to Use CoT

| Task Type | CoT Helpful? | Why |
|-----------|--------------|-----|
| Math problems | ✅ Essential | Reduces calculation errors |
| Logic puzzles | ✅ Essential | Tracks reasoning state |
| Code debugging | ✅ Very helpful | Traces execution flow |
| Analysis tasks | ✅ Helpful | Shows evidence consideration |
| Creative writing | ⚠️ Sometimes | Can over-structure creativity |
| Simple lookups | ❌ Unnecessary | Adds no value |

> 💡 **Pro Tip**
> 
> CoT is most valuable when the problem has multiple steps, requires maintaining state, or where errors compound. For simple tasks, it just adds verbosity.

## 🧪 Testing CoT Prompts

Verify your CoT prompts work correctly:

1. **Check reasoning:** Is each step logically sound?
2. **Verify calculations:** Do the numbers add up?
3. **Test edge cases:** Does it handle unusual inputs?
4. **Compare with/without:** Is CoT actually improving results?

> ⚠️ **Common CoT Mistakes**
> 
> - **Forcing CoT on simple tasks:** Not everything needs step-by-step
> - **Not verifying steps:** AI can make errors in intermediate steps
> - **Over-complicating:** Keep reasoning clear and concise
> - **Ignoring the conclusion:** Make sure steps lead to correct answer

> 📝 **Practice Exercise: CoT Application**
> 
> Apply CoT to these scenarios:
> 1. Solve a multi-step word problem with verification
> 2. Debug code by tracing execution
> 3. Analyze a business case with structured reasoning
> 4. Compare two solutions using comparative CoT

## 📚 Key Takeaways

- CoT makes AI reasoning visible and verifiable
- Use zero-shot CoT with magic phrases for quick results
- Few-shot CoT provides examples of good reasoning
- Tree of thought explores multiple solution paths
- Self-verification catches errors in reasoning
- Use CoT for complex tasks, skip it for simple ones

---

**Previous:** [← Advanced Techniques](04-intermediate-advanced.md) | **Next:** [Context & Memory Management →](06-intermediate-context.md)