# Advanced Techniques

> **Level:** Intermediate

Congratulations on reaching the intermediate level! Now we'll explore advanced techniques that give you finer control over AI outputs and enable more sophisticated applications.

## 🎯 Technique 1: Few-Shot Learning Mastery

Few-shot learning goes beyond simple examples. Let's master it:

### Strategic Example Selection

```
Convert these product descriptions to social media posts.
I'll show you examples of good conversions:

Example 1:
Product: 'Ergonomic office chair with lumbar support'
Post: '🪑 Say goodbye to back pain! Our ergonomic chair 
supports your spine all day. Your back will thank you! 
#WorkFromHome #OfficeComfort'

Example 2:
Product: 'Organic green tea, 100 bags'
Post: '🍃 Start your morning right! 100 cups of pure, 
organic zen in every box. Sip your way to wellness! 
#GreenTea #HealthyLiving'

Now convert:
Product: 'Wireless noise-canceling headphones, 30hr battery'
```

> 💡 **Key Insight**
> 
> Choose examples that demonstrate edge cases and variations. Diverse examples help the AI understand the pattern better than similar ones.

## 🎯 Technique 2: Delimiter Usage

Use delimiters to clearly separate different parts of your prompt:

```
Analyze the following customer review and extract key points.

---REVIEW START---
The product quality is excellent but shipping took forever. 
Customer service was helpful when I finally reached them. 
Price is fair for the quality. Would buy again if shipping improves.
---REVIEW END---

Extract:
1. Positive aspects
2. Negative aspects  
3. Overall sentiment
4. Suggestions for improvement
```

Common delimiters:
- `---` or `###` for sections
- `"""` for quoted text
- `<tag>` for XML-style marking
- ` ``` ` for code blocks

## 🎯 Technique 3: Output Priming

Start the AI's response to guide its output:

```
Write a Python function that calculates the factorial of a number.
Include type hints and a docstring.

Here's the start of the function:

def factorial(n: int) -> int:
    """
```

The AI will continue from where you left off, maintaining the style and structure you established.

## 🎯 Technique 4: Meta Prompting

Ask the AI to help you create better prompts:

> 📝 **Example: Prompt Generation**
> 
> ```
> I need to generate creative product names for a new energy drink.
> Help me create a prompt that will give me the best results.
> The prompt should consider:
> - Target audience (young professionals)
> - Brand values (energy, focus, health)
> - Style preferences (modern, catchy)
> - Constraints (under 10 characters, easy to pronounce)
> 
> Generate the optimized prompt for me.
> ```

## 🎯 Technique 5: Self-Consistency Prompting

Generate multiple solutions and find consensus:

```
Solve this problem three different ways, then tell me which 
solution is most likely correct:

A store offers 20% off all items. If you buy 3 or more items,
you get an additional 10% off the discounted price. 
What's the final price for 4 items originally priced at $25 each?

Solution 1: [approach from percentage perspective]
Solution 2: [approach from total savings perspective]  
Solution 3: [approach from per-item perspective]

Most likely correct answer: [consensus]
```

## 🎯 Technique 6: Recursive Prompting

Break complex tasks into recursive sub-tasks:

> 📝 **Example: Research Task**
> 
> ```
> I'm researching the impact of AI on healthcare. Let's break this down:
> 
> Step 1: List 5 major areas where AI is used in healthcare
> [AI responds]
> 
> Step 2: For area #2 (diagnostic imaging), what are the top 3 
> applications and their accuracy rates?
> [AI responds]
> 
> Step 3: For the most promising application, what are the 
> main challenges and limitations?
> [AI responds]
> 
> Step 4: Based on all this, what's the 5-year outlook?
> ```

## 🎯 Technique 7: Analogical Prompting

Use analogies to explain complex concepts:

```
Explain how a database index works using the analogy of 
a book's index. Then extend the analogy to explain:
1. Why too many indexes can slow things down
2. What a composite index is
3. How indexes affect write operations
```

## 🎯 Technique 8: Contrastive Prompting

Show what you want vs. what you don't want:

```
Write a product description for a coffee maker.

DO write like this:
'Wake up to perfection every morning. Our precision-engineered 
coffee maker delivers barista-quality brew at the touch of a button.'

DON'T write like this:
'This coffee maker makes coffee. It has features. Buy it.'

Now write a description for: Smart LED light bulbs
```

## 🎯 Technique 9: Structured Reasoning

Force the AI to follow a specific reasoning structure:

```
Evaluate whether our company should adopt remote work permanently.

Use this framework:
1. FACTS: List only objective, verifiable data
2. ASSUMPTIONS: Identify underlying assumptions
3. PROS: Benefits with evidence
4. CONS: Risks with evidence  
5. STAKEHOLDER IMPACT: How each group is affected
6. RECOMMENDATION: Based on the above analysis

Company context: 200-person tech company, currently hybrid
```

## 🎯 Technique 10: Error Correction Prompting

Ask the AI to find and fix its own mistakes:

```
Write a function to check if a string is a palindrome.

After writing it, review your code for:
1. Edge cases (empty string, single character)
2. Case sensitivity
3. Special characters
4. Performance issues

Fix any problems you find and explain what was wrong.
```

## 📊 Advanced Technique Combinations

| Combination | Use Case | Example |
|-------------|----------|---------|
| Few-Shot + Delimiters | Complex classification | Multi-category sorting |
| Meta + Recursive | Research tasks | Literature review |
| Self-Consistency + Structured | Critical decisions | Business analysis |
| Analogical + Contrastive | Teaching concepts | Training materials |

> ⚠️ **Intermediate Pitfall**
> 
> Don't over-engineer prompts! If a simple prompt works, use it. Advanced techniques are for when basic approaches fall short.

## 🧪 Testing Advanced Prompts

With advanced techniques, testing becomes crucial:

1. **Consistency Check:** Run the same prompt 5+ times
2. **Edge Case Testing:** Try unusual inputs
3. **Comparison:** Test against simpler alternatives
4. **Documentation:** Record what works and why

> 📝 **Practice Exercise: Advanced Application**
> 
> Complete these challenges:
> 1. Use few-shot learning to create a sentiment analyzer that handles sarcasm
> 2. Use meta prompting to generate a prompt for writing technical documentation
> 3. Use recursive prompting to plan a complete marketing campaign
> 4. Combine 3 advanced techniques in a single prompt

## 📚 Key Takeaways

- Few-shot learning works best with diverse, strategic examples
- Delimiters help AI parse complex prompts accurately
- Meta prompting lets AI optimize its own instructions
- Self-consistency improves reliability for critical tasks
- Combine techniques strategically for maximum effectiveness

---

**Previous:** [← Basic Techniques & Examples](03-beginner-techniques.md) | **Next:** [Chain of Thought & Reasoning →](05-intermediate-chain.md)