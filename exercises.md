# 🎯 Prompt Engineering Practice Exercises

> **Comprehensive hands-on exercises to master prompt engineering skills**

This section provides practical exercises organized by skill level to help you apply what you've learned and build real proficiency in prompt engineering.

## 📋 Table of Contents

1. [Foundation Level Exercises](#foundation-level-exercises)
2. [Beginner Level Exercises](#beginner-level-exercises)
3. [Intermediate Level Exercises](#intermediate-level-exercises)
4. [Expert Level Exercises](#expert-level-exercises)
5. [Real-World Scenarios](#real-world-scenarios)
6. [Self-Assessment & Progress Tracking](#self-assessment--progress-tracking)

---

## 🏗️ Foundation Level Exercises

### Exercise 1: Understanding AI Behavior
**Objective:** Learn how AI models respond to different prompt styles

**Task:** Try these three prompts with the same AI model and compare results:

1. **Vague Prompt:** "Tell me about space"
2. **Specific Prompt:** "Explain what black holes are in 3 bullet points for a high school student"
3. **Structured Prompt:** "You are a science teacher. Explain black holes to high school students in exactly 3 bullet points, using simple language and one real-world analogy."

**Questions to Answer:**
- Which prompt gave the most useful response?
- How did specificity affect the quality?
- What was the difference in length and detail?

**Time:** 15 minutes

---

## 🎯 Beginner Level Exercises

### Exercise 2: The CLEAR Framework Practice
**Objective:** Master the CLEAR framework for prompt construction

**Task:** Rewrite these poorly written prompts using the CLEAR framework:

**Original:** "Write something about dogs"
**Your CLEAR version:**
- **C - Concise:** [Make it brief]
- **L - Logical:** [Structure logically]
- **E - Explicit:** [State exactly what you want]
- **A - Adaptive:** [Consider the context]
- **R - Relevant:** [Include only pertinent info]

**Original:** "Help me with coding"
**Your CLEAR version:** [Apply CLEAR framework]

**Time:** 20 minutes

### Exercise 3: Zero-Shot vs Few-Shot Comparison
**Objective:** Understand when to use different prompt types

**Task A - Zero-Shot:** Ask an AI to classify this review without examples:
"Product arrived late but works well. Mixed feelings."

**Task B - Few-Shot:** Provide these examples first, then ask the same question:
- "Great product! Fast delivery!" → Positive
- "Terrible quality, waste of money." → Negative
- "It's okay, nothing special." → Neutral

Then classify: "Product arrived late but works well. Mixed feelings."

**Questions:**
- Which approach gave more consistent results?
- How many examples did you need for few-shot to work well?
- When would you choose each approach?

**Time:** 25 minutes

### Exercise 4: Basic XML Tag Practice
**Objective:** Learn to structure prompts with XML tags

**Task:** Convert this plain prompt into XML format:

"Review this Python code for bugs and suggest improvements:
```python
def calculate_average(numbers):
    sum = 0
    for num in numbers:
        sum += num
    return sum / len(numbers)
```
Provide feedback in a numbered list."

**Your XML version:**
```xml
<context>
[Your context here]
</context>

<instructions>
[Your instructions here]
</instructions>

<code>
[The code here]
</code>

<output_format>
[Your output format here]
</output_format>
```

**Time:** 15 minutes

---

## 🚀 Intermediate Level Exercises

### Exercise 5: Chain of Thought Practice
**Objective:** Master step-by-step reasoning prompts

**Task A - Without CoT:** "What's 15% of 80?"

**Task B - With CoT:** "Solve this step by step: What's 15% of 80? Let me work through this step by step:"

**Task C - Structured CoT:** "Use this format:
Step 1: [First step]
Step 2: [Second step]
...
Answer: [Final answer]

What's 15% of 80?"

**Questions:**
- Which approach shows the clearest reasoning?
- How does structured CoT help with complex problems?
- When would you use each CoT style?

**Time:** 20 minutes

### Exercise 6: Context Management Challenge
**Objective:** Learn to manage context effectively

**Scenario:** You're having a multi-turn conversation with an AI about planning a vacation.

**Turn 1:** Ask about best time to visit Paris
**Turn 2:** Ask for hotel recommendations (reference Turn 1)
**Turn 3:** Ask for restaurant suggestions (reference Turns 1 & 2)
**Turn 4:** Ask for a 3-day itinerary (reference all previous turns)

**Challenge:** Try this conversation twice:
1. **Without explicit context management** - just ask naturally
2. **With explicit context management** - reference previous turns clearly

**Questions:**
- Which approach maintained better conversation continuity?
- How did the AI handle context in each case?
- What strategies worked best for context management?

**Time:** 30 minutes

### Exercise 7: Delimiter Patterns Practice
**Objective:** Master different delimiter techniques

**Task:** Test these delimiter approaches with a long piece of code:

**Approach 1 - Triple Backticks:**
```
Here's code to analyze:
```python
[long code block]
```
Please review it.
```

**Approach 2 - Custom Delimiters:**
```
Here's code to analyze:
<START_CODE>
[long code block]
<END_CODE>
Please review it.
```

**Approach 3 - XML Tags:**
```xml
<code_to_review>
[long code block]
</code_to_review>
```

**Questions:**
- Which delimiter worked best for the AI?
- Did any approach cause parsing issues?
- Which would you use for different types of content?

**Time:** 20 minutes

### Exercise 8: JSON/YAML Structured Prompts
**Objective:** Learn to use structured data formats

**Task:** Create a JSON prompt for code review:

```json
{
  "system": "You are a senior software engineer",
  "task": "Review the following Python function",
  "code": "def process_data(data_list):\n    result = []\n    for item in data_list:\n        if item > 0:\n            result.append(item * 2)\n    return result",
  "requirements": [
    "Check for performance issues",
    "Identify potential bugs",
    "Suggest improvements",
    "Focus on readability"
  ],
  "output_format": "Provide feedback as a structured report with sections for each requirement"
}
```

**Challenge:** Convert this to YAML format and test both versions.

**Questions:**
- Did both formats work equally well?
- Which was easier to read and maintain?
- When would you choose JSON vs YAML?

**Time:** 25 minutes

---

## 🎯 Expert Level Exercises

### Exercise 9: Complex Multi-Step Pipeline
**Objective:** Master pipeline prompting for complex tasks

**Task:** Create a 3-step pipeline to analyze a business problem:

**Step 1 - Problem Analysis:**
"Analyze this business scenario and identify the core problem:
[Business scenario description]"

**Step 2 - Solution Generation:**
"Based on the problem identified in Step 1, generate 5 potential solutions with pros and cons for each."

**Step 3 - Implementation Plan:**
"Create a detailed implementation plan for the best solution from Step 2, including timeline, resources needed, and potential risks."

**Challenge:** Run this as a single multi-step prompt and compare with running each step separately.

**Questions:**
- Did the pipeline approach work better?
- How did you ensure each step built on the previous one?
- What challenges did you encounter?

**Time:** 40 minutes

### Exercise 10: Iterative Refinement Challenge
**Objective:** Master the art of iterative improvement

**Task:** Write a prompt to generate a marketing email, then refine it through 3 iterations:

**Iteration 1:** Generate initial email
**Iteration 2:** Improve based on feedback (make it more engaging)
**Iteration 3:** Optimize for conversions

**Template for iterations:**
```
Current version: [Previous output]
Feedback: [Specific improvement area]
Task: Improve the email based on this feedback while maintaining [specific requirements]
```

**Questions:**
- How did each iteration improve the result?
- What specific feedback led to the best improvements?
- How many iterations do you think are optimal?

**Time:** 35 minutes

### Exercise 11: Token Optimization Challenge
**Objective:** Master token-efficient prompting

**Task:** Take a verbose prompt and optimize it:

**Original (200+ tokens):**
"Please analyze the following piece of code very carefully and thoroughly. I need you to look at it from multiple different angles and perspectives. First, you should check if there are any syntax errors or bugs that might cause the code to not work properly. Then, you should look at the performance aspects and see if there are any ways to make the code run faster or use less memory. After that, you should examine the code style and readability to determine if it follows good programming practices and is easy to understand. Finally, you should provide detailed suggestions for improvements in each of these areas. Please be very comprehensive in your analysis and provide specific examples where possible."

**Challenge:** Rewrite this to be under 100 tokens while maintaining the same requirements.

**Your optimized version:** [Your answer here]

**Questions:**
- How many tokens did you save?
- Did the optimized version produce equally good results?
- What techniques did you use to reduce tokens?

**Time:** 30 minutes

### Exercise 12: Real-World Production Scenario
**Objective:** Apply all skills to a realistic business scenario

**Scenario:** You work for a tech company that needs to automate customer support responses.

**Task:** Create a comprehensive prompt system that:
1. **Classifies** customer emails by issue type
2. **Generates** appropriate responses based on issue type
3. **Maintains** consistent tone and brand voice
4. **Handles** escalation for complex issues

**Requirements:**
- Use pipeline prompting
- Include error handling
- Optimize for token usage
- Ensure consistent quality

**Deliverable:** Complete prompt system with documentation

**Time:** 60 minutes

---

## 🌍 Real-World Scenarios

### Scenario 1: Content Creation Workflow
**Challenge:** Create a prompt system for generating blog posts

**Steps:**
1. Generate topic ideas based on target audience
2. Research and outline the chosen topic
3. Write the first draft
4. Edit for clarity and engagement
5. Optimize for SEO

**Success Criteria:** Complete, publishable blog post

### Scenario 2: Code Review Automation
**Challenge:** Build a prompt system for automated code reviews

**Requirements:**
- Analyze code for security vulnerabilities
- Check for performance issues
- Assess code style and readability
- Provide actionable suggestions
- Generate summary report

**Success Criteria:** Comprehensive code review report

### Scenario 3: Data Analysis Assistant
**Challenge:** Create a prompt system for analyzing datasets

**Steps:**
1. Understand the dataset and its purpose
2. Perform exploratory data analysis
3. Identify key insights and patterns
4. Generate visualizations
5. Create actionable recommendations

**Success Criteria:** Complete data analysis with insights and recommendations

---

## 📊 Self-Assessment & Progress Tracking

### Foundation Level Checklist
- [ ] Can explain how AI language models work
- [ ] Understand the importance of prompt engineering
- [ ] Can identify good vs poor prompts
- [ ] Know basic prompt structure

### Beginner Level Checklist
- [ ] Can apply the CLEAR framework consistently
- [ ] Choose appropriate prompt types (zero-shot vs few-shot)
- [ ] Use basic XML tags for structure
- [ ] Create effective chain of thought prompts
- [ ] Manage context in multi-turn conversations

### Intermediate Level Checklist
- [ ] Use advanced delimiter patterns effectively
- [ ] Create structured prompts with JSON/YAML
- [ ] Implement complex chain of thought reasoning
- [ ] Optimize prompts for better results
- [ ] Handle context management in long conversations

### Expert Level Checklist
- [ ] Design complex multi-step pipeline prompts
- [ ] Implement iterative refinement processes
- [ ] Optimize prompts for token efficiency
- [ ] Create production-ready prompt systems
- [ ] Handle edge cases and error conditions

### Advanced Skills Assessment

**Rate yourself 1-5 (1=Beginner, 5=Expert):**

- [ ] Prompt design and structure: ___/5
- [ ] Context management: ___/5
- [ ] Multi-step reasoning: ___/5
- [ ] Token optimization: ___/5
- [ ] Error handling: ___/5
- [ ] Real-world application: ___/5

**Total Score:** ___/30

**Level Assessment:**
- 6-12: Foundation Level
- 13-20: Beginner Level
- 21-25: Intermediate Level
- 26-30: Expert Level

### Continuous Improvement Plan

**Areas for Improvement:**
1. [List your weakest areas based on self-assessment]
2. [Identify specific skills to work on]
3. [Set goals for next month]

**Practice Schedule:**
- [Plan regular practice sessions]
- [Set specific exercises to repeat]
- [Track progress over time]

---

## 🎓 Graduation Project

**Final Challenge:** Create a comprehensive prompt engineering portfolio that demonstrates mastery of all concepts covered in this tutorial.

**Portfolio Requirements:**
1. **Foundation demonstration:** Explain prompt engineering to a complete beginner
2. **Beginner skills:** Create prompts using all basic techniques
3. **Intermediate skills:** Demonstrate advanced techniques with real examples
4. **Expert skills:** Build a complete prompt system for a real-world problem
5. **Optimization:** Show before/after examples of prompt optimization

**Submission:** Document your portfolio with examples, explanations, and results.

**Completion:** Once finished, you're ready to call yourself a qualified prompt engineer!

---

*Remember: Practice is key to mastery. Return to these exercises regularly and challenge yourself with new scenarios to continue improving your prompt engineering skills!*