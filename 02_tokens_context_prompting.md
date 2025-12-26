# Chapter 3: Tokens, Context, and Prompt Engineering

## 1. Concept Overview

### The Foundation of LLM Communication

Before building any AI-powered application, you must understand four fundamental concepts that form the bedrock of Large Language Model interactions: **tokens**, **context**, **context windows**, and **inference**. These concepts appear everywhere—across every third-party LLM service, every API, and every production system.

### Why These Concepts Matter

The problem is deceptively simple: humans communicate in sentences and words, but LLMs operate in an entirely different domain. When you send text to an LLM, a complex transformation occurs behind the scenes. The model doesn't "read" your input the way humans do—it processes numerical representations through tokenization, respects strict memory boundaries through context windows, and generates output through inference processes.

For developers building AI applications, ignorance of these fundamentals leads to:
- **Unexpected API costs** - You're billed by tokens, not words or characters
- **Truncated data** - Exceeding context windows silently drops information
- **Inconsistent outputs** - Poor prompting techniques yield unreliable results
- **Performance bottlenecks** - Misunderstanding inference speeds impacts user experience

These aren't academic details—they're practical constraints that directly affect your application's reliability, cost, and user experience.

### The Economics of Tokens

When you use services like OpenAI, Groq, or Anthropic, pricing is token-based. For example:
- **Groq**: $0.75 per 1 million input tokens, $1.00 per 1 million output tokens
- **OpenAI GPT-4o**: $2.00 per 1 million input tokens, $8.00 per 1 million output tokens

Smaller models are cheaper because they require fewer computational resources. This economic reality forces architectural decisions: do you use a powerful but expensive model for every request, or optimize with smaller, faster models where possible?

### From Playgrounds to Production

Before writing a single line of code, you experiment. Platforms like **Groq Playground** and **OpenAI Playground** let you test prompts, compare models, and iterate on prompt engineering strategies without infrastructure setup. This experimentation phase is critical—it's where you discover which prompting techniques (zero-shot, few-shot, chain-of-thought) work for your specific use case.

Once validated in playgrounds, you integrate LLMs into your codebase via APIs. This chapter walks you through the entire journey: from understanding tokens to crafting effective prompts to making your first API call with Node.js and Groq's SDK.


## 2. Core Theory

### 2.1 Tokens: The Smallest Unit of Text

#### What Are Tokens?

A **token** is the smallest unit of text that an LLM can process. When you send input to a model, the text undergoes **tokenization**—a preprocessing step that breaks your sentence into pieces before it reaches the neural network.

**Critical Insight**: LLMs don't understand text directly. Internally, everything operates on numbers. A component called a **tokenizer** converts your string into tokens, then maps each token to an integer representation. This numerical format is what the model actually processes.

#### Tokenization Process

Consider the input: `"What is ChatGPT?"`

A tokenizer might break this into:
1. `What` → Token ID 1234
2. `is` → Token ID 5678
3. `Chat` → Token ID 9012
4. `G` → Token ID 3456
5. `PT` → Token ID 7890
6. `?` → Token ID 1111

**Six tokens total** for this six-word question. Notice that "ChatGPT" was split into three tokens (`Chat`, `G`, `PT`)—this demonstrates that tokens can be:
- Complete words (`What`, `is`)
- Parts of words (`Chat`, `G`, `PT`)
- Punctuation (`?`)

The tokenizer's algorithm decides these boundaries. Different models use different tokenizers (e.g., TikToken library is commonly used), and the tokenization strategy is baked into the model during training.

#### Token-to-Word Ratio

There's no fixed conversion between tokens and words. As a rough approximation:
- **English**: ~1.3 tokens per word on average
- **Code**: Often more tokens due to special characters, indentation, and syntax

This variability matters for cost estimation. If your prompt contains 1,000 words, expect roughly 1,300-1,500 tokens depending on complexity.

#### Why Developers Need to Understand Tokens

**Reason 1: Pricing is Token-Based**
You don't pay per word or per API call—you pay per token. If a model charges $2 per 1 million input tokens, and your prompt contains 2,000 tokens, each API call costs approximately $0.004.

**Reason 2: Context Windows are Measured in Tokens**
Models have strict limits on how many tokens they can process at once. Understanding tokens helps you estimate whether your input will fit.

**Reason 3: Output Generation is Token-by-Token**
LLMs generate responses one token at a time. Inference speed (tokens per second) determines perceived latency in your application.

#### Implementation Detail: You Don't Tokenize Manually

As a developer building AI applications, you typically don't manually tokenize. The model's infrastructure handles this automatically when you send text via API. However, **you must know tokens exist** because:
- API pricing references tokens
- Context window limits are expressed in tokens
- Debug logs often show token counts

### 2.2 Context: The Information Envelope

#### What is Context?

**Context** refers to all the surrounding text or information that an LLM uses to understand and generate its response. It's the "envelope" of data you provide to the model.

Context typically includes four components:

**1. User Input**
The direct question or request from the user:
```
"Write me an email to my manager about project delays"
```

**2. Instructions**
Explicit directives telling the model what task to perform:
```
"Summarize this text"
"Analyze this review"
"Translate to French"
```

**3. Additional Information**
Data the model doesn't inherently know, such as:
- **Personal data**: User preferences, history, profile information
- **Company-internal data**: Proprietary documents, databases, internal wikis
- **Retrieved context**: Relevant documents fetched via Retrieval-Augmented Generation (RAG)

This is critical for **agentic systems** where LLMs need domain-specific knowledge beyond their training data.

**4. Message History**
The conversational record in chatbot scenarios:
```
User: "What's the capital of France?"
AI: "The capital of France is Paris."
User: "What's its population?"
```

For the second question to make sense, the AI needs the previous exchange.

#### Why Message History Matters: Statelessness

**LLMs are stateless by design**. Each API call is independent. If you ask a question, receive an answer, then ask a follow-up, the model has **no memory** of the first question unless you explicitly send the entire conversation history with each request.

**Pattern for Maintaining Context:**
```javascript
const conversationHistory = [
  { role: "user", content: "What is generative AI?" },
  { role: "assistant", content: "Generative AI refers to..." },
  { role: "user", content: "Give me examples" }
];

// Send ALL previous messages with each new request
const response = await llm.chat.completions.create({
  messages: conversationHistory
});
```

This ensures continuity. The model "remembers" by re-reading the entire conversation every time.

#### Context as the LLM's Working Memory

Think of context as the model's **working memory** for a single request. Everything it needs to generate an accurate response must be included in that context. If critical information is missing, the model can't infer it—it will hallucinate, refuse to answer, or provide generic responses.

### 2.3 Context Windows: Memory Limitations

#### Definition

A **context window** is the maximum number of tokens an LLM can read and use at the same time. It's a hard memory constraint.

**Formal Definition:**
> The context window is the maximum number of tokens an LLM can process (input + output) in a single request.

#### Historical Evolution

Context windows have expanded dramatically:

**Early Models (2020-2021):**
- **GPT-3**: 2,048 tokens
  - Extremely limiting—roughly 1,500 words of total input/output
  - Forced aggressive truncation strategies
  - Made multi-document analysis nearly impossible

**Modern Models (2024-2025):**
- **GPT-4o**: 128,000 tokens
- **Claude 3.5 Sonnet**: 200,000 tokens  
- **GPT-4.1 Turbo**: 1,047,576 tokens (over 1 million!)
- **Gemini 1.5 Pro**: 2,000,000 tokens

The expansion from 2,048 to over 1 million tokens represents a **500x increase** in just a few years. This unlocks entirely new use cases: analyzing entire codebases, processing multiple PDFs simultaneously, maintaining long conversational contexts.

#### Why Context Window Limits Matter

**Scenario: Exceeding the Limit**
Suppose you send 3,000 tokens to a model with a 2,048-token context window. What happens?

**Answer: Truncation from the back.**

The model will:
1. Accept the first 2,048 tokens
2. **Silently discard** the remaining 952 tokens
3. Process the truncated input

**Critical information at the end is lost**, and you won't receive an error—just incomplete or incorrect results.

#### Choosing Models Based on Context Windows

**Use Case Considerations:**

**Small Context Window Models (8K-32K tokens):**
- Simple chatbots with short conversations
- Single-document summarization
- Direct Q&A without extensive context
- Cost-effective for high-volume, simple tasks

**Large Context Window Models (100K-2M tokens):**
- Code generation tools analyzing entire repositories
- Multi-document research and synthesis
- Long-running conversations with extensive history
- Complex agentic workflows requiring broad context

**Example: Groq Model Comparison**
- **Meta LLaMA 3 70B**: 131,072 tokens
- **Google Gemma 2 9B**: 8,192 tokens

If your application involves sending large documents, the 8K model will truncate data. You must verify context window capacity during model selection.

#### Checking Context Window Specifications

**OpenAI Example (GPT-4.1):**
- **Context Window**: 1,047,576 tokens
- **Max Output Tokens**: 32,768 tokens
- **Knowledge Cutoff**: June 1, 2024 (training data stops here)

**Groq Example (LLaMA 3 70B):**
- **Context Window**: 131,072 tokens
- **Pricing**: Variable based on model size

Always verify these specifications in the model's documentation before committing to a specific model for production.

### 2.4 Inference: The Generation Process

#### Definition

**Inference** is the process of an LLM generating output from input. It's the actual "thinking" and "writing" phase.

**Training vs. Inference:**
- **Training**: The process of teaching a model by feeding it massive datasets and adjusting weights (expensive, done once)
- **Inference**: Using the trained model to generate outputs (ongoing, every API call)

When you send a prompt and receive a response, the model is performing **inference**.

#### Inference Speed: A Competitive Metric

Inference speed is measured in **tokens per second** and is a critical performance indicator, especially for user-facing applications where latency matters.

**Groq's Value Proposition:**
Groq specializes in **extremely fast inference**:
- **Speed**: 560 tokens per second
- **Hardware**: Custom LPU (Language Processing Unit) architecture optimized for token generation

Compare this to standard GPU-based inference which might achieve 50-100 tokens/second.

**Why Inference Speed Matters:**

**Use Case 1: Conversational Chatbots**
If a user asks a question, they expect a response to appear quickly—ideally streaming word-by-word. Slow inference feels unresponsive.

**Use Case 2: Code Generation**
An IDE assistant generating multi-file code completions benefits from faster inference—less waiting, smoother UX.

**Trade-offs:**
- **Smaller models**: Faster inference, lower accuracy
- **Larger models**: Slower inference, higher accuracy  
- **Reasoning models (O1, DeepSeek)**: Much slower due to deliberate multi-step reasoning processes

#### Inference Cost Dynamics

**Input Tokens vs. Output Tokens:**
Models often charge differently for input and output:
- **Input tokens**: Cheaper (e.g., $2/million tokens)
- **Output tokens**: More expensive (e.g., $8/million tokens)

Generating long responses costs more than processing long inputs. This influences system design: for summarization, you pay heavily on input but lightly on output (short summary). For content generation, you pay lightly on input (short prompt) but heavily on output (long article).

## 3. Practical Examples

### 3.1 Using Playgrounds for Experimentation

#### Groq Playground

**Access**: [console.groq.com/playground](https://console.groq.com/playground)

**Features:**
- **Model Selection**: Choose from hosted models (LLaMA, Mixtral, Gemma)
- **System Messages**: Set model behavior/persona
- **Temperature Slider**: Control randomness (covered in later chapters)
- **Real-time Testing**: Type prompts, see outputs instantly

**When to Use:**
- Before writing any code
- Testing prompt variations quickly
- Comparing model responses side-by-side
- Validating that a task is even possible

**Example Workflow:**
1. Open Groq Playground
2. Select **Meta LLaMA 3 70B** model
3. Enter prompt: `"Classify the review as positive, neutral, or negative: 'These headphones arrived quickly and look great, but the left ear stopped working after a week.'"`
4. Observe output
5. Refine prompt based on results

#### OpenAI Playground

**Access**: [platform.openai.com/playground](https://platform.openai.com/playground)

**Features:**
- **Chat Interface**: Simulates conversation flow
- **System/User/Assistant Messages**: Explicit role-based prompting
- **Model Selection**: GPT-4.1, GPT-4o, etc.
- **Advanced Parameters**: Top-p, frequency penalty, presence penalty

**Comparison to Groq:**
- **OpenAI**: More expensive, often more accurate for complex tasks
- **Groq**: Faster inference, cheaper, good for straightforward tasks

**Best Practice:**
Test the **same prompt** in both playgrounds to compare:
- Output quality
- Response speed
- Consistency
- Cost implications

### 3.2 Prompt Engineering Techniques

#### Technique 1: Zero-Shot Prompting

**Definition**: Directly ask the model a question without providing any examples.

**Example:**
```
Classify the review as positive, neutral, or negative.

Review: These headphones arrived quickly and look great, but the left ear stopped working after a week.

Sentiment:
```

**Output (OpenAI GPT-4):**
```
Sentiment: negative
```

**Output (Groq LLaMA 3 70B):**
```
The sentiment of this review is neutral.
```

**Problem: Inconsistency**

Different models produce different outputs. Even the same model might vary across requests or versions. The output structure also differs:
- OpenAI: Clean, follows format
- Groq: Added explanation ("The sentiment of this review is...")

**When to Use:**
- Simplest starting point
- Works well for capable models (GPT-4+)
- Acceptable when inconsistency is tolerable

**Limitations:**
- No control over output format
- Model-specific behaviors
- Potential hallucinations without guidance

#### Technique 2: Few-Shot Prompting

**Definition**: Provide examples of input-output pairs before asking your question. The model learns the pattern from examples.

**Example:**
```
You are an assistant that classifies each review as positive, neutral, or negative.

Review: This phone case fits perfectly and feels sturdy.
Sentiment: positive

Review: The product arrived on time but the packaging was damaged.
Sentiment: neutral

Review: The charger stopped working after two days of use.
Sentiment: negative

Review: These headphones arrived quickly and look great, but the left ear stopped working after a week.
Sentiment:
```

**Output:**
```
negative
```

**Advantages:**
- **More consistent** than zero-shot
- Teaches output format implicitly
- Reduces hallucinations
- Works across different models with similar patterns

**Best Practices:**
- Provide **3-5 diverse examples** covering all output categories
- Ensure examples are **representative** of real data
- Use **clear formatting** (e.g., "Review:", "Sentiment:")
- Add instruction: `"Return a single word output"` if needed for strict formatting

**When to Use:**
- When zero-shot fails to produce consistent results
- Output format matters (e.g., parsing responses programmatically)
- Smaller models that need more guidance
- Classification tasks with multiple categories

#### Technique 3: Chain-of-Thought (CoT) Prompting

**Definition**: Provide examples that include the **reasoning process**, not just the final answer. The model learns to "think step-by-step."

**Example (Math Problem):**

**Standard Prompting (Fails):**
```
Q: Roger has 5 tennis balls. He buys 2 cans of 3 tennis balls each. How many tennis balls does he have now?
A: 11
```

**Chain-of-Thought Prompting (Succeeds):**
```
Q: Roger has 5 tennis balls. He buys 2 cans of 3 tennis balls each. How many tennis balls does he have now?
A: Roger started with 5 balls. 2 cans of 3 tennis balls each is 6 tennis balls. 5 + 6 = 11. The answer is 11.

Q: The cafeteria had 23 apples originally. They used 20 to make lunch. They bought 6 more apples. How many apples do they have now?
A:
```

**Output:**
```
The cafeteria had 23 apples originally. They used 20 to make lunch. So they had 23 - 20 = 3 apples left. They bought 6 more apples. So they have 3 + 6 = 9. The answer is 9.
```

**Why It Works:**
By showing the model **how to reason**, you enable it to:
- Break down complex problems
- Show intermediate steps
- Reduce logical errors
- Mimic human problem-solving

**Modern Limitation: Reasoning Models**

Models like **OpenAI O1** and **DeepSeek R1** have **built-in reasoning capabilities**. They internally perform chain-of-thought automatically—you don't need to manually provide reasoning examples.

**When You Still Need CoT:**
- Legacy models without reasoning (e.g., GPT-3.5)
- Open-source models lacking reasoning fine-tuning
- Specific domains where custom reasoning patterns outperform default behavior

**When to Skip CoT:**
- Using O1, DeepSeek R1, or other reasoning-first models
- Simple tasks where zero-shot/few-shot suffice
- Cost-sensitive applications (CoT adds token overhead)

### 3.3 Practical Prompt Design Principles

Based on OpenAI's best practices and the Prompt Engineering Guide, here are **8 essential rules**:

#### 1. Start Simple and Iterate

**Principle**: Prompt engineering is an **iterative process**. Don't try to craft the perfect prompt on the first attempt.

**Workflow:**
```
Initial: "Summarize this text"
↓ (output too long)
Improved: "Summarize this text in three concise bullet points"
↓ (output inconsistent)
Final: "Summarize this text in exactly three bullet points, each under 15 words"
```

Iterate based on actual outputs. Test, refine, repeat.

#### 2. Clearly State Instructions

**Bad Example:**
```
Do something with this text: [TEXT]
```

**Good Example:**
```
Instruction: Summarize the following text in three bullet points.

Text: [TEXT]

Output:
```

**Best Practice:**
- Instructions at the **beginning** of the prompt
- Use separators (`###`, `---`, triple backticks) to distinguish sections
- Explicit output indicators (`Output:`, `Answer:`, `Sentiment:`)

#### 3. Be Specific and Detailed

**Vague Prompt:**
```
Write about OpenAI.
```

**Specific Prompt:**
```
Write a brief, inspiring paragraph about OpenAI's latest innovations. Use a conversational tone and keep it under 100 words.
```

**Elements of Specificity:**
- **Length**: "Three sentences," "Under 200 words"
- **Tone**: "Conversational," "Professional," "Technical"
- **Format**: "Bullet points," "JSON," "Markdown table"
- **Audience**: "Explain to a 10-year-old," "For senior engineers"

The model needs constraints. Without them, it guesses—and guesses inconsistently.

#### 4. Provide Examples for Output Format (Few-Shot)

**Without Examples:**
```
Extract company names and people names from this text.

Text: [TEXT]
```

**With Examples:**
```
Extract company names and people names from this text.

Desired Format:
Company Names: Google, OpenAI
People Names: Sundar Pichai, Sam Altman

Text: [TEXT]

Output:
```

This ensures consistent formatting, making programmatic parsing reliable.

#### 5. Avoid Negative Instructions

**Bad:**
```
Do not ask the user for their personal information.
```

**Good:**
```
Only recommend movies from the top global trending list. If no recommendation is available, say "Sorry, couldn't find a movie to recommend today."
```

**Why?**
Negative instructions create ambiguity. Models perform better when told **what to do**, not **what not to do**.

#### 6. Move from Simple to Complex (Zero-Shot → Few-Shot → CoT)

**Progression:**

**Level 1: Zero-Shot**
```
Extract keywords from the following text: [TEXT]
```

**Level 2: Few-Shot**
```
Extract keywords from the text.

Text 1: [EXAMPLE]
Keywords: AI, machine learning

Text 2: [INPUT]
Keywords:
```

**Level 3: Chain-of-Thought**
```
Extract keywords step-by-step.

Text 1: [EXAMPLE]
Thought: The text discusses neural networks and training processes.
Keywords: neural networks, training, backpropagation

Text 2: [INPUT]
Thought:
```

Start simple. Add complexity only when needed.

#### 7. Reduce Fluff (Avoid Vague Language)

**Vague:**
```
Describe this product briefly and clearly.
```

**Precise:**
```
Describe this product in 2-3 concise sentences.
```

"Briefly" is subjective. "2-3 sentences" is measurable.

#### 8. Leverage Leading Words for Code Generation

**Without Leading Words:**
```
Write a Python function converting miles to kilometers.
```

**With Leading Words:**
```
Write a Python function converting miles to kilometers.

import
```

**Output:**
```python
import math

def miles_to_km(miles):
    return miles * 1.60934
```

By starting with `import`, you signal the model to begin with import statements, ensuring proper code structure.

### 3.4 Setting Up a Node.js Project with Groq API

#### Step 1: Initialize Project

```bash
mkdir llm-invoke
cd llm-invoke
npm init -y
```

#### Step 2: Configure ES Modules

Edit `package.json`:
```json
{
  "type": "module",
  ...
}
```

This enables `import`/`export` syntax in Node.js.

#### Step 3: Create API Key

1. Visit [console.groq.com](https://console.groq.com)
2. Sign up / Log in
3. Navigate to **API Keys**
4. Click **Create API Key**
5. Name it (e.g., `llm-invoke`)
6. Copy the key

#### Step 4: Store API Key Securely

Create `.env`:
```
GROQ_API_KEY=gsk_YOUR_KEY_HERE
```

**Important**: Add `.env` to `.gitignore` to prevent committing secrets.

#### Step 5: Install Groq SDK

```bash
npm install groq-sdk
```

**Why SDK over Raw HTTP?**
- **Abstraction**: No need to manually construct HTTP headers, handle authentication, or parse responses
- **Type Safety**: TypeScript definitions included
- **Error Handling**: Built-in retry logic and error management
- **Convenience**: Methods like `chat.completions.create()` are simpler than crafting `fetch()` calls

#### Step 6: Basic Implementation

Create `app.js`:
```javascript
import Groq from 'groq-sdk';
import dotenv from 'dotenv';

// Load environment variables
dotenv.config();

// Initialize Groq client
const groq = new Groq({
  apiKey: process.env.GROQ_API_KEY
});

async function main() {
  const response = await groq.chat.completions.create({
    model: "llama-3.3-70b-versatile",
    messages: [
      {
        role: "user",
        content: "What is generative AI?"
      }
    ]
  });

  console.log(response.choices[0].message.content);
}

main();
```

#### Step 7: Install dotenv

```bash
npm install dotenv
```

This package loads variables from `.env` into `process.env`.

#### Step 8: Run the Application

```bash
node app.js
```

**Expected Output:**
```
Generative AI refers to artificial intelligence systems that can create new, original content such as text, images, music, or code. These models learn patterns from training data and generate novel outputs based on prompts...
```

#### Step 9: Implementing Few-Shot Prompting

```javascript
async function sentimentAnalysis() {
  const response = await groq.chat.completions.create({
    model: "llama-3.3-70b-versatile",
    messages: [
      {
        role: "system",
        content: "You are an assistant that classifies reviews as positive, neutral, or negative. Return only a single word."
      },
      {
        role: "user",
        content: `Review: This phone case fits perfectly and feels sturdy.
Sentiment: positive

Review: The product arrived on time but the packaging was damaged.
Sentiment: neutral

Review: The charger stopped working after two days of use.
Sentiment: negative

Review: These headphones arrived quickly and look great, but the left ear stopped working after a week.
Sentiment:`
      }
    ]
  });

  console.log(response.choices[0].message.content); // Output: "negative"
}

sentimentAnalysis();
```

**Key Differences from Playground:**
- `role: "system"` sets global instructions (persona, behavior)
- `role: "user"` contains the actual prompt with examples
- Response structure: `response.choices[0].message.content`

## 4. Trade-offs & Pitfalls

### 4.1 Token Count Estimation Pitfalls

**Mistake**: Assuming 1 token = 1 word

**Reality**: Token-to-word ratios vary by language, domain, and content type:
- Simple English: ~0.75 tokens per word
- Technical jargon: ~1.5 tokens per word
- Code: ~2-3 tokens per word (due to syntax)
- Unicode/emojis: Highly variable

**Impact**: Underbilling estimates or unexpected context window limits.

**Solution**: Use tokenizers like TikToken to get exact counts during development.

### 4.2 Context Window Truncation

**Mistake**: Sending prompts near or exceeding context limits without validation

**Reality**: Models silently truncate from the end. Critical information disappears.

**Symptoms:**
- Incomplete answers
- Missing references to end of documents
- Inconsistent behavior as input length varies

**Solution:**
- Check `context_window` specs before model selection
- Implement token counting in application logic
- Warn users when approaching limits
- Chunk large inputs strategically

### 4.3 Prompt Engineering: Over-Optimization

**Mistake**: Spending excessive time crafting the "perfect" prompt before iterating

**Reality**: You cannot predict model behavior perfectly. Over-engineered prompts are brittle.

**Symptoms:**
- Prompts with 10+ instructions
- Excessive negative instructions ("Do not do X, Y, Z...")
- Attempts to handle every edge case upfront

**Solution:**
- Start simple (zero-shot)
- Add complexity only when results fail
- Test prompts against diverse inputs
- Accept that some variance is inherent to LLMs

### 4.4 Cost Mismanagement

**Mistake**: Treating all tokens equally in cost calculations

**Reality**: Input tokens and output tokens have different prices. Long outputs cost significantly more.

**Example:**
- Input: 100 tokens × $2/1M = $0.0002
- Output: 5,000 tokens × $8/1M = $0.04

**Impact**: If your app generates long responses frequently, costs scale faster than expected.

**Solution:**
- Set `max_tokens` limits on output
- Cache responses for repeated queries
- Use smaller models for high-volume, simple tasks

### 4.5 Inference Speed Assumptions

**Mistake**: Choosing models based solely on accuracy without considering inference speed

**Reality**: Slow inference destroys user experience in interactive applications.

**Scenario:**
- You choose GPT-4 for a chatbot
- Response time: 3-5 seconds
- Users perceive the system as unresponsive

**Solution:**
- Benchmark inference speeds in playgrounds
- Consider Groq or specialized inference providers for speed-critical apps
- Use streaming responses (`stream: true`) to display tokens as generated

### 4.6 Statelessness and Memory Management

**Mistake**: Assuming the model "remembers" previous interactions

**Reality**: LLMs are stateless. Every request is independent.

**Consequence**: Follow-up questions fail because context is lost.

**Example:**
```
User: "What's the capital of France?"
AI: "Paris."
User: "What's its population?"
AI: "I need more context. What are you asking about?"
```

**Solution**: Maintain conversation history client-side and send full history with each request:

```javascript
const history = [];

async function chat(userMessage) {
  history.push({ role: "user", content: userMessage });
  
  const response = await groq.chat.completions.create({
    messages: history
  });
  
  const aiMessage = response.choices[0].message.content;
  history.push({ role: "assistant", content: aiMessage });
  
  return aiMessage;
}
```

### 4.7 Hallucinations in Zero-Shot Prompts

**Mistake**: Relying on zero-shot prompts for critical, factual tasks

**Reality**: Without examples or constraints, models hallucinate—inventing plausible-sounding but incorrect information.

**Scenario:**
```
Prompt: "List the winners of the Nobel Prize in Physics in 2025."
Output: "The 2025 Nobel Prize in Physics was awarded to Dr. Jane Smith for her work on quantum entanglement."
```

(This is entirely fabricated.)

**Solution:**
- Use few-shot prompting with verified examples
- Explicitly instruct: "If you don't know, say 'I don't know'"
- Validate outputs against ground truth data
- Use RAG (Retrieval-Augmented Generation) for factual queries


## 5. Mental Models

### 5.1 The Token Budget Analogy

**Mental Model**: Think of tokens like a **limited budget** for a single request.

You have a fixed "wallet" (context window). Every input token, instruction, example, and piece of history costs from that wallet. The model can only "see" what fits in the budget. Once full, information is discarded (truncated).

**Implications:**
- **Prioritize**: Most important information first
- **Summarize**: Condense history in long conversations
- **Prune**: Remove irrelevant context periodically

### 5.2 The Playground as Hypothesis Testing

**Mental Model**: Playgrounds are **rapid prototyping labs** for prompts.

Before writing production code:
1. Formulate a hypothesis ("Few-shot will work better than zero-shot")
2. Test in playground (5 minutes)
3. Observe results
4. Refine prompt
5. Only then integrate into code

**Anti-pattern**: Writing code first, then debugging prompts in production.

### 5.3 The Compression Metaphor

**Mental Model**: Tokenization is **lossy compression** from human language to machine representation.

Words → Tokens → Integers → Embeddings → Neural network

Each step abstracts away nuance. The model doesn't "understand" your words—it processes numerical patterns that statistically correlate with human language.

**Implication**: Expect some semantic drift. Precise, unambiguous language reduces drift.

### 5.4 The Few-Shot Teaching Paradigm

**Mental Model**: Few-shot prompting is **teaching by example**, like training a junior developer.

Instead of verbal instructions ("Be concise"), you show examples:
```
Bad example: "This is a good product."
Good example: "Waterproof, durable, 5-year warranty."
```

The model **learns the pattern** from examples more reliably than from abstract instructions.

### 5.5 Context Windows as Short-Term Memory

**Mental Model**: Context windows are **short-term memory** (RAM), not long-term storage (disk).

Everything the model "remembers" during a request must fit in RAM (context window). Once the request ends, that memory is cleared. For long-term memory, you need external storage (databases, vector stores).

**Architectural Consequence**: Build memory layers outside the LLM (e.g., conversation history in a database, retrieval from knowledge bases).

### 5.6 Inference as Assembly Line Production

**Mental Model**: Inference is an **assembly line** where each token is manufactured sequentially.

Faster machines (Groq's LPU) produce tokens quicker. Larger models have more complex assembly steps (more layers, parameters), slowing production. Reasoning models add quality control steps (deliberation), further slowing output.

**Design Decision**: Choose model based on production needs:
- High volume, simple outputs? Fast, small models.
- Complex reasoning required? Slower, larger reasoning models.


## 6. Key Takeaways

1. **Tokens Are the Currency of LLMs**
   - All costs, limits, and performance metrics are measured in tokens
   - Token-to-word ratio is ~1.3 for English, higher for code
   - You don't manually tokenize, but you must understand tokens for cost estimation and debugging

2. **Context Is Everything the Model Sees**
   - Context = User Input + Instructions + Additional Info + Message History
   - LLMs are stateless—you must send full context with every request
   - Missing context leads to hallucinations and incomplete answers

3. **Context Windows Are Hard Limits**
   - Modern models range from 8K to 2M tokens
   - Exceeding limits causes silent truncation from the end
   - Choose models based on your context requirements (chatbots need less, code analysis needs more)

4. **Inference Speed Matters for UX**
   - Measured in tokens/second
   - Groq specializes in fast inference (560 tokens/second)
   - Smaller models are faster; reasoning models are slower
   - Use streaming responses to improve perceived latency

5. **Playgrounds Are Essential for Iteration**
   - Test prompts before writing code
   - Compare models side-by-side
   - Groq and OpenAI provide free playgrounds
   - Use them to validate feasibility and refine prompts

6. **Prompt Engineering Has Three Levels**
   - **Zero-Shot**: Direct questions, fastest to write, least consistent
   - **Few-Shot**: Provide examples, more consistent, better format control
   - **Chain-of-Thought**: Include reasoning, best for complex tasks, often unnecessary with modern reasoning models

7. **Effective Prompts Follow 8 Principles**
   - Start simple and iterate
   - Clearly state instructions at the beginning
   - Be specific and detailed
   - Provide examples for output format
   - Avoid negative instructions
   - Move from simple to complex techniques as needed
   - Reduce vague language
   - Use leading words for code generation

8. **API Integration Is Straightforward**
   - Use SDKs (Groq SDK, OpenAI SDK) rather than raw HTTP
   - Store API keys in `.env` files
   - Load models and call `chat.completions.create()`
   - Structure prompts as message arrays with `role` and `content`

9. **Cost Scales with Both Input and Output**
   - Input tokens and output tokens are priced differently
   - Long outputs (content generation) cost more than long inputs (summarization)
   - Set `max_tokens` to control costs

10. **Consistency Requires Deliberate Design**
    - LLMs are non-deterministic by default
    - Use few-shot prompting with explicit output formats
    - Test across multiple runs to verify consistency
    - Accept some variance as inherent to the technology

---

**What's Next**: Now that you understand tokens, context, and prompting, you're ready to dive deeper into **agentic workflows**, **Retrieval-Augmented Generation (RAG)**, and **multi-step reasoning systems**. The fundamentals you've learned here form the foundation for every advanced LLM application pattern.
