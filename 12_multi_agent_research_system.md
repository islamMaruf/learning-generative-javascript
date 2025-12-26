# Chapter 13: Multi-Agent Research System with LangGraph

**Orchestrating Specialized AI Agents for Complex Research Tasks**

---

## 1. Concept Overview

### The Single-Agent Limitation

Traditional LLM applications use a single agent for all tasks, creating bottlenecks:

1. **Jack-of-all-trades problem**: One agent trying to research, fact-check, analyze, and synthesize
2. **Context overload**: Single conversation accumulates too much information
3. **No specialization**: Can't optimize prompts for different sub-tasks
4. **Sequential processing**: Can't parallelize independent work
5. **Error propagation**: One mistake cascades through entire process

Multi-agent systems solve this by decomposing complex tasks into specialized roles, similar to how human teams work.

### System Architecture

```
┌────────────────────────────────────────────────────────────────┐
│           MULTI-AGENT RESEARCH SYSTEM                          │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  User Query: "Research the impact of AI on healthcare jobs"   │
│         ↓                                                      │
│  ┌─────────────────────────────────────┐                     │
│  │   COORDINATOR AGENT                 │                     │
│  │   - Breaks down task into subtasks  │                     │
│  │   - Routes to specialist agents     │                     │
│  │   - Manages workflow                │                     │
│  └─────────────────────────────────────┘                     │
│         ↓           ↓            ↓                            │
│    ┌────────┐  ┌────────┐  ┌──────────┐                    │
│    │RESEARCH│  │ANALYST │  │FACT-CHECK│                    │
│    │ AGENT  │  │ AGENT  │  │  AGENT   │                    │
│    └────────┘  └────────┘  └──────────┘                    │
│         ↓           ↓            ↓                            │
│    Web Search   Data         Verify                          │
│    + Scraping   Analysis     Sources                         │
│         ↓           ↓            ↓                            │
│  ┌──────────────────────────────────────┐                   │
│  │   SYNTHESIZER AGENT                  │                   │
│  │   - Combines all findings            │                   │
│  │   - Generates final report           │                   │
│  │   - Cites sources                    │                   │
│  └──────────────────────────────────────┘                   │
│         ↓                                                     │
│  Comprehensive Research Report                                │
│  - Executive summary                                          │
│  - Detailed findings                                          │
│  - Data visualizations                                        │
│  - References                                                 │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Why Multi-Agent Systems Matter

**Industry adoption:**
- **Google Bard**: Uses multiple specialized models (fact-checking, search, code execution)
- **AutoGPT**: Pioneered autonomous multi-agent task completion
- **Microsoft Copilot**: Orchestrates agents for Office apps (Word, Excel, PowerPoint)
- **Devin (Cognition AI)**: Multi-agent software engineering system

Building multi-agent systems enables:
- **Complex task automation**: Research that would take humans days
- **Higher accuracy**: Specialist agents outperform generalists
- **Scalability**: Add new agent types without rewriting system
- **Transparency**: See which agent made which decision

---

## 2. Core Theory

### Agent Types and Roles

**1. Coordinator Agent (Orchestrator)**

```
Responsibilities:
- Task decomposition (break complex query into subtasks)
- Agent selection (route subtask to appropriate specialist)
- Workflow management (define execution order, parallelization)
- Result aggregation (collect outputs from all agents)

Example:
Query: "Compare renewable energy adoption in US vs. China"
Decomposition:
  1. Research US renewable energy data → Research Agent
  2. Research China renewable energy data → Research Agent (parallel)
  3. Analyze trends → Analyst Agent
  4. Verify statistics → Fact-Checker Agent
  5. Synthesize comparison → Synthesizer Agent
```

**2. Research Agent (Information Gatherer)**

```
Responsibilities:
- Web search (Tavily, Bing, Google)
- Content scraping (extract text from URLs)
- Document retrieval (PDFs, academic papers)
- API integration (Wikipedia, NewsAPI, arXiv)

Strengths:
- Breadth: Can gather from multiple sources quickly
- Relevance: Uses search APIs with LLM to filter results

Weaknesses:
- Surface-level: Doesn't deeply analyze data
- No verification: Accepts search results at face value
```

**3. Analyst Agent (Data Processor)**

```
Responsibilities:
- Quantitative analysis (statistics, trends)
- Qualitative analysis (themes, patterns)
- Comparison and contrast
- Identifying insights

Strengths:
- Depth: Can reason about complex datasets
- Synthesis: Connects disparate information

Weaknesses:
- No fact-checking: Assumes input data is accurate
- Limited to provided data: Can't fetch new information
```

**4. Fact-Checker Agent (Validator)**

```
Responsibilities:
- Cross-reference claims with authoritative sources
- Identify potential misinformation
- Assign confidence scores to statements
- Flag unsupported claims

Strengths:
- Accuracy: Reduces hallucinations and errors
- Trust: Builds credibility in final output

Weaknesses:
- Slower: Verification adds latency
- Conservative: May flag accurate but novel information
```

**5. Synthesizer Agent (Report Generator)**

```
Responsibilities:
- Combine findings from all agents
- Generate coherent narrative
- Add proper citations
- Format final output (Markdown, PDF, HTML)

Strengths:
- Coherence: Creates readable, structured reports
- Completeness: Ensures all findings included

Weaknesses:
- No new information: Only works with provided data
- Style constrained: Limited by output format requirements
```

### LangGraph: State Machines for Agents

**Core Concepts:**

```
LangGraph uses directed graphs to model agent workflows:

Nodes = Agents (functions that process state)
Edges = Transitions (how state flows between agents)
State = Shared memory (data passed between agents)

Example Graph:
START → Coordinator → Research → Analyst → Synthesizer → END
                   ↘ Fact-Checker ↗

Conditional routing:
if high_confidence:
    goto Synthesizer
else:
    goto Fact-Checker → Research (retry with better query)
```

**State Management:**

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph

class ResearchState(TypedDict):
    query: str
    subtasks: list[str]
    research_results: list[dict]
    analysis: str
    fact_check_results: list[dict]
    final_report: str
    iteration: int

# Agents update state, next agent sees updated state
def research_agent(state: ResearchState) -> ResearchState:
    results = search_web(state["query"])
    state["research_results"].extend(results)
    return state
```

### Communication Patterns

**1. Sequential (Pipeline)**

```
Agent A → Agent B → Agent C

Use case: Each agent depends on previous output
Example: Research → Analyze → Synthesize

Pros: Simple, predictable
Cons: Slow (no parallelization), bottleneck if one agent fails
```

**2. Parallel (Fan-out/Fan-in)**

```
           ┌→ Agent B ┐
Agent A → ├→ Agent C ├→ Agent E
           └→ Agent D ┘

Use case: Independent subtasks
Example: Research multiple topics simultaneously

Pros: Fast, fault-tolerant
Cons: Harder to coordinate, potential race conditions
```

**3. Hierarchical (Manager-Worker)**

```
     Manager Agent
      ↙    ↓    ↘
Worker1 Worker2 Worker3

Use case: One agent delegates to many specialists
Example: Coordinator dispatches to Research, Analyst, Fact-Checker

Pros: Clear responsibility, scalable
Cons: Manager becomes bottleneck
```

**4. Iterative (Loop)**

```
Agent A → Agent B → Agent C
            ↑           ↓
            └───────────┘ (if not satisfied, retry)

Use case: Refinement until quality threshold met
Example: Research → Fact-Check → (if low confidence) Research again

Pros: Self-improving, handles uncertainty
Cons: Can loop indefinitely, needs termination condition
```

---

## 3. Practical Implementation

### Project Structure

```
multi-agent-research/
├── server.js                  # Express API
├── agents/
│   ├── coordinator.js        # Task decomposition
│   ├── research.js           # Web search & scraping
│   ├── analyst.js            # Data analysis
│   ├── fact-checker.js       # Verification
│   └── synthesizer.js        # Report generation
├── graph/
│   └── research-workflow.js  # LangGraph definition
├── tools/
│   ├── web-search.js         # Tavily integration
│   ├── scraper.js            # URL content extraction
│   └── wikipedia.js          # Wikipedia API
├── utils/
│   ├── state-manager.js      # Shared state
│   └── logger.js             # Workflow visualization
├── prompts/
│   ├── coordinator.txt       # Coordinator system prompt
│   ├── research.txt          # Research system prompt
│   ├── analyst.txt           # Analyst system prompt
│   ├── fact-checker.txt      # Fact-checker system prompt
│   └── synthesizer.txt       # Synthesizer system prompt
├── .env                       # API keys
└── package.json
```

### Agent Implementations

**Step 1: Coordinator Agent**

```javascript
// agents/coordinator.js
import OpenAI from "openai";
import fs from "fs";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const COORDINATOR_PROMPT = fs.readFileSync("prompts/coordinator.txt", "utf-8");

export async function coordinatorAgent(state) {
  console.log("🎯 Coordinator: Planning research strategy...");
  
  const completion = await openai.chat.completions.create({
    model: "gpt-4",
    messages: [
      { role: "system", content: COORDINATOR_PROMPT },
      {
        role: "user",
        content: `Decompose this research query into subtasks:

**Query:** ${state.query}

Output JSON:
{
  "subtasks": [
    {
      "id": "1",
      "description": "Research X",
      "agent": "research",
      "priority": "high"
    }
  ],
  "workflow": "sequential" | "parallel",
  "estimated_time": "5 minutes"
}`,
      },
    ],
    response_format: { type: "json_object" },
    temperature: 0.3,
  });
  
  const plan = JSON.parse(completion.choices[0].message.content);
  
  console.log(`✓ Created ${plan.subtasks.length} subtasks`);
  console.log(`✓ Workflow: ${plan.workflow}`);
  
  return {
    ...state,
    subtasks: plan.subtasks,
    workflow: plan.workflow,
  };
}
```

**Step 2: Research Agent**

```javascript
// agents/research.js
import OpenAI from "openai";
import { searchWeb } from "../tools/web-search.js";
import { scrapeUrl } from "../tools/scraper.js";
import { searchWikipedia } from "../tools/wikipedia.js";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

export async function researchAgent(state) {
  console.log("🔍 Research Agent: Gathering information...");
  
  const subtasks = state.subtasks.filter(t => t.agent === "research");
  const results = [];
  
  for (const subtask of subtasks) {
    console.log(`  → Researching: ${subtask.description}`);
    
    // Step 1: Web search
    const searchResults = await searchWeb(subtask.description, 5);
    
    // Step 2: Scrape top results
    const scrapedContent = [];
    for (const result of searchResults.slice(0, 3)) {
      try {
        const content = await scrapeUrl(result.url);
        scrapedContent.push({
          url: result.url,
          title: result.title,
          content: content.substring(0, 2000), // Limit to 2K chars
        });
      } catch (error) {
        console.log(`  ⚠️ Failed to scrape ${result.url}`);
      }
    }
    
    // Step 3: Wikipedia for background
    const wikiContent = await searchWikipedia(subtask.description);
    
    // Step 4: Synthesize findings for this subtask
    const synthesis = await openai.chat.completions.create({
      model: "gpt-4",
      messages: [
        {
          role: "system",
          content: "You are a research assistant. Synthesize information from multiple sources into a concise summary.",
        },
        {
          role: "user",
          content: `Synthesize information about: ${subtask.description}

**Web Search Results:**
${scrapedContent.map((s, i) => `[${i+1}] ${s.title}\n${s.content}`).join("\n\n")}

**Wikipedia:**
${wikiContent}

Output a 200-word summary with key facts and citations.`,
        },
      ],
      temperature: 0.5,
    });
    
    results.push({
      subtask_id: subtask.id,
      query: subtask.description,
      summary: synthesis.choices[0].message.content,
      sources: scrapedContent.map(s => ({ title: s.title, url: s.url })),
      timestamp: new Date().toISOString(),
    });
  }
  
  console.log(`✓ Completed ${results.length} research tasks`);
  
  return {
    ...state,
    research_results: [...(state.research_results || []), ...results],
  };
}
```

**Step 3: Analyst Agent**

```javascript
// agents/analyst.js
import OpenAI from "openai";
import fs from "fs";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const ANALYST_PROMPT = fs.readFileSync("prompts/analyst.txt", "utf-8");

export async function analystAgent(state) {
  console.log("📊 Analyst Agent: Analyzing findings...");
  
  // Combine all research results
  const allFindings = state.research_results
    .map(r => `**${r.query}**\n${r.summary}`)
    .join("\n\n");
  
  const completion = await openai.chat.completions.create({
    model: "gpt-4",
    messages: [
      { role: "system", content: ANALYST_PROMPT },
      {
        role: "user",
        content: `Analyze these research findings for: "${state.query}"

**Findings:**
${allFindings}

Provide:
1. Key trends and patterns
2. Statistical insights (if data present)
3. Comparisons and contrasts
4. Gaps in information
5. Overall assessment

Output in Markdown format.`,
      },
    ],
    temperature: 0.4,
  });
  
  const analysis = completion.choices[0].message.content;
  
  console.log(`✓ Analysis complete (${analysis.length} characters)`);
  
  return {
    ...state,
    analysis: analysis,
  };
}
```

**Step 4: Fact-Checker Agent**

```javascript
// agents/fact-checker.js
import OpenAI from "openai";
import { searchWeb } from "../tools/web-search.js";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

export async function factCheckerAgent(state) {
  console.log("✅ Fact-Checker: Verifying claims...");
  
  // Extract claims from analysis
  const claimExtraction = await openai.chat.completions.create({
    model: "gpt-4",
    messages: [
      {
        role: "system",
        content: "Extract factual claims from the analysis that can be verified.",
      },
      {
        role: "user",
        content: `Extract verifiable claims from this analysis:

${state.analysis}

Output JSON: { "claims": ["claim1", "claim2", ...] }`,
      },
    ],
    response_format: { type: "json_object" },
  });
  
  const claims = JSON.parse(claimExtraction.choices[0].message.content).claims;
  console.log(`  → Extracted ${claims.length} claims to verify`);
  
  const verificationResults = [];
  
  for (const claim of claims.slice(0, 5)) { // Limit to 5 most important
    console.log(`  → Verifying: "${claim}"`);
    
    // Search for verification
    const evidence = await searchWeb(`verify: ${claim}`, 3);
    
    // LLM assesses claim based on evidence
    const assessment = await openai.chat.completions.create({
      model: "gpt-4",
      messages: [
        {
          role: "system",
          content: "You are a fact-checker. Assess claims based on evidence.",
        },
        {
          role: "user",
          content: `Claim: "${claim}"

Evidence:
${evidence.map((e, i) => `[${i+1}] ${e.title}: ${e.snippet}`).join("\n")}

Assess: Is this claim supported, refuted, or uncertain?
Output JSON: { "verdict": "supported|refuted|uncertain", "confidence": 0-1, "explanation": "..." }`,
        },
      ],
      response_format: { type: "json_object" },
      temperature: 0.2,
    });
    
    const result = JSON.parse(assessment.choices[0].message.content);
    
    verificationResults.push({
      claim: claim,
      verdict: result.verdict,
      confidence: result.confidence,
      explanation: result.explanation,
      sources: evidence.map(e => ({ title: e.title, url: e.url })),
    });
  }
  
  console.log(`✓ Verified ${verificationResults.length} claims`);
  
  return {
    ...state,
    fact_check_results: verificationResults,
  };
}
```

**Step 5: Synthesizer Agent**

```javascript
// agents/synthesizer.js
import OpenAI from "openai";
import fs from "fs";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const SYNTHESIZER_PROMPT = fs.readFileSync("prompts/synthesizer.txt", "utf-8");

export async function synthesizerAgent(state) {
  console.log("📝 Synthesizer: Generating final report...");
  
  // Compile all information
  const research = state.research_results
    .map(r => `### ${r.query}\n${r.summary}\n**Sources:** ${r.sources.map(s => `[${s.title}](${s.url})`).join(", ")}`)
    .join("\n\n");
  
  const factChecks = state.fact_check_results
    .map(fc => `- **Claim:** ${fc.claim}\n  **Verdict:** ${fc.verdict} (${Math.round(fc.confidence * 100)}% confidence)\n  **Explanation:** ${fc.explanation}`)
    .join("\n");
  
  const completion = await openai.chat.completions.create({
    model: "gpt-4",
    messages: [
      { role: "system", content: SYNTHESIZER_PROMPT },
      {
        role: "user",
        content: `Generate a comprehensive research report for: "${state.query}"

**Research Findings:**
${research}

**Analysis:**
${state.analysis}

**Fact-Check Results:**
${factChecks}

Create a report with:
1. Executive Summary (150 words)
2. Detailed Findings (organized by theme)
3. Data Analysis
4. Verified Claims
5. Limitations and Gaps
6. Conclusion
7. References

Format in Markdown with proper headings, bullet points, and citations.`,
      },
    ],
    temperature: 0.5,
    max_tokens: 3000,
  });
  
  const report = completion.choices[0].message.content;
  
  console.log(`✓ Final report generated (${report.length} characters)`);
  
  return {
    ...state,
    final_report: report,
    completed_at: new Date().toISOString(),
  };
}
```

### LangGraph Workflow

**Step 6: Define Graph Structure**

```javascript
// graph/research-workflow.js
import { StateGraph, END } from "@langchain/langgraph";
import { coordinatorAgent } from "../agents/coordinator.js";
import { researchAgent } from "../agents/research.js";
import { analystAgent } from "../agents/analyst.js";
import { factCheckerAgent } from "../agents/fact-checker.js";
import { synthesizerAgent } from "../agents/synthesizer.js";

// Define state schema
const ResearchState = {
  query: null,
  subtasks: [],
  research_results: [],
  analysis: null,
  fact_check_results: [],
  final_report: null,
  iteration: 0,
};

// Create graph
const workflow = new StateGraph({
  channels: ResearchState,
});

// Add nodes (agents)
workflow.addNode("coordinator", coordinatorAgent);
workflow.addNode("research", researchAgent);
workflow.addNode("analyst", analystAgent);
workflow.addNode("fact_checker", factCheckerAgent);
workflow.addNode("synthesizer", synthesizerAgent);

// Define edges (workflow)
workflow.addEdge("__start__", "coordinator");
workflow.addEdge("coordinator", "research");
workflow.addEdge("research", "analyst");

// Conditional routing after analyst
workflow.addConditionalEdges(
  "analyst",
  (state) => {
    // If we have high-confidence analysis, skip fact-checking
    if (state.research_results.length >= 3) {
      return "fact_checker";
    }
    return "synthesizer";
  },
  {
    fact_checker: "fact_checker",
    synthesizer: "synthesizer",
  }
);

workflow.addEdge("fact_checker", "synthesizer");
workflow.addEdge("synthesizer", END);

// Compile graph
export const researchGraph = workflow.compile();
```

**Step 7: Execute Workflow**

```javascript
// server.js
import express from "express";
import { researchGraph } from "./graph/research-workflow.js";

const app = express();
app.use(express.json());

app.post("/api/research", async (req, res) => {
  const { query } = req.body;
  
  if (!query) {
    return res.status(400).json({ error: "Query is required" });
  }
  
  try {
    console.log(`\n🚀 Starting research for: "${query}"\n`);
    
    // Initial state
    const initialState = {
      query: query,
      subtasks: [],
      research_results: [],
      analysis: null,
      fact_check_results: [],
      final_report: null,
      iteration: 0,
    };
    
    // Stream execution (get updates in real-time)
    const stream = await researchGraph.stream(initialState);
    
    let finalState;
    for await (const event of stream) {
      console.log(`\n📍 Step: ${Object.keys(event)[0]}`);
      finalState = Object.values(event)[0];
    }
    
    console.log(`\n✅ Research complete!\n`);
    
    res.json({
      success: true,
      query: query,
      report: finalState.final_report,
      metadata: {
        subtasks: finalState.subtasks.length,
        sources: finalState.research_results.length,
        fact_checks: finalState.fact_check_results.length,
        completed_at: finalState.completed_at,
      },
    });
    
  } catch (error) {
    console.error("Research failed:", error);
    res.status(500).json({ 
      error: "Research failed",
      details: error.message,
    });
  }
});

// Get workflow visualization
app.get("/api/workflow", (req, res) => {
  const mermaid = researchGraph.getGraph().drawMermaid();
  res.type("text/plain").send(mermaid);
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`🤖 Multi-agent research system on port ${PORT}`);
});
```

### Tool Implementations

**Web Search Tool:**

```javascript
// tools/web-search.js
import { TavilySearchResults } from "@langchain/community/tools/tavily_search";

const tavilySearch = new TavilySearchResults({
  apiKey: process.env.TAVILY_API_KEY,
  maxResults: 5,
});

export async function searchWeb(query, maxResults = 5) {
  try {
    const results = await tavilySearch.invoke(query);
    return JSON.parse(results).map(r => ({
      title: r.title,
      url: r.url,
      snippet: r.content,
      score: r.score,
    }));
  } catch (error) {
    console.error("Web search failed:", error);
    return [];
  }
}
```

**Web Scraper Tool:**

```javascript
// tools/scraper.js
import axios from "axios";
import * as cheerio from "cheerio";

export async function scrapeUrl(url) {
  try {
    const response = await axios.get(url, {
      timeout: 5000,
      headers: {
        "User-Agent": "Mozilla/5.0 (compatible; ResearchBot/1.0)",
      },
    });
    
    const $ = cheerio.load(response.data);
    
    // Remove scripts, styles, nav, footer
    $("script, style, nav, footer, header").remove();
    
    // Extract main content
    const mainContent = $("article, main, .content, .post-content, .entry-content")
      .text()
      .trim();
    
    // Fallback to body if no main content found
    const content = mainContent || $("body").text().trim();
    
    // Clean up whitespace
    return content.replace(/\s+/g, " ").substring(0, 5000);
    
  } catch (error) {
    console.error(`Scraping failed for ${url}:`, error.message);
    throw error;
  }
}
```

**Wikipedia Tool:**

```javascript
// tools/wikipedia.js
import axios from "axios";

export async function searchWikipedia(query) {
  try {
    // Search for relevant page
    const searchResponse = await axios.get("https://en.wikipedia.org/w/api.php", {
      params: {
        action: "query",
        list: "search",
        srsearch: query,
        format: "json",
        srlimit: 1,
      },
    });
    
    const searchResults = searchResponse.data.query.search;
    if (searchResults.length === 0) {
      return "No Wikipedia results found.";
    }
    
    const pageTitle = searchResults[0].title;
    
    // Get page content
    const contentResponse = await axios.get("https://en.wikipedia.org/w/api.php", {
      params: {
        action: "query",
        titles: pageTitle,
        prop: "extracts",
        exintro: true,  // Only intro section
        explaintext: true,  // Plain text
        format: "json",
      },
    });
    
    const pages = contentResponse.data.query.pages;
    const pageId = Object.keys(pages)[0];
    const extract = pages[pageId].extract;
    
    return `**Wikipedia: ${pageTitle}**\n\n${extract.substring(0, 1000)}...`;
    
  } catch (error) {
    console.error("Wikipedia search failed:", error);
    return "Wikipedia search failed.";
  }
}
```

---

## 4. Trade-offs & Pitfalls

### Agent Communication Overhead

**Problem:**

```
Each agent transition adds latency:
Coordinator (5s) → Research (20s) → Analyst (10s) → Fact-Checker (15s) → Synthesizer (8s)
Total: 58 seconds

Single agent: 30-40 seconds

Question: Is multi-agent worth the overhead?
```

**When Multi-Agent Wins:**

```
✅ Complex queries requiring distinct skills
   "Research + analyze + verify" benefits from specialization

✅ Parallel execution possible
   Research 5 topics simultaneously → 5x speedup

✅ Quality over speed
   Fact-checking prevents hallucinations worth extra time

✅ Iterative refinement needed
   Research → Fact-check → Re-research (single agent can't self-correct)
```

**When Single Agent Wins:**

```
✅ Simple queries
   "What is the capital of France?" doesn't need 5 agents

✅ Real-time requirements
   Chatbot responses need <2s latency

✅ Low-stakes tasks
   Draft social media post doesn't need fact-checking
```

### State Management Complexity

**Challenge:**

```javascript
// State can grow unbounded
state = {
  research_results: [100 items],  // 200KB
  analysis: "...",                // 50KB
  fact_check_results: [50 items], // 100KB
  // Total: 350KB passed to every agent
}

Problems:
1. Token limit exceeded (context window)
2. Slower processing (more data to serialize)
3. Higher API costs (more tokens)
```

**Solution: State Pruning**

```javascript
function pruneState(state, agentType) {
  switch (agentType) {
    case "analyst":
      // Only needs research results
      return {
        query: state.query,
        research_results: state.research_results,
      };
    
    case "fact_checker":
      // Only needs analysis
      return {
        query: state.query,
        analysis: state.analysis,
      };
    
    case "synthesizer":
      // Needs everything
      return state;
    
    default:
      return state;
  }
}
```

### Cost Explosion

**Multi-Agent Cost Analysis:**

```
Single-agent research:
- 1 GPT-4 call: ~10K tokens = $0.30

Multi-agent research:
- Coordinator: 2K tokens = $0.06
- Research (3 subtasks): 15K tokens = $0.45
- Analyst: 8K tokens = $0.24
- Fact-Checker (5 claims): 10K tokens = $0.30
- Synthesizer: 12K tokens = $0.36
Total: 47K tokens = $1.41

Cost multiplier: 4.7x

At scale (100 queries/day):
- Single-agent: $30/day = $900/month
- Multi-agent: $141/day = $4,230/month
```

**Cost Optimization Strategies:**

```javascript
// 1. Use GPT-3.5 for simple agents
const modelSelection = {
  coordinator: "gpt-3.5-turbo",  // Simple task decomposition
  research: "gpt-3.5-turbo",     // Just summarize search results
  analyst: "gpt-4",              // Complex reasoning
  fact_checker: "gpt-4",         // Critical accuracy
  synthesizer: "gpt-3.5-turbo",  // Template-based generation
};

// Savings: ~60% cost reduction

// 2. Parallel execution with caching
const cache = new Map();
function cachedResearch(query) {
  if (cache.has(query)) {
    return cache.get(query);
  }
  const result = await researchAgent(query);
  cache.set(query, result);
  return result;
}

// 3. Early termination
function shouldContinue(state) {
  if (state.research_results.length >= 5 && avgConfidence(state) > 0.8) {
    return false;  // Skip fact-checking
  }
  return true;
}
```

### Agent Specialization vs. Generalization

**Over-Specialization Problem:**

```
Too many specialized agents:
- ResearchAgent
- NewsResearchAgent
- AcademicResearchAgent
- SocialMediaResearchAgent
- VideoResearchAgent
...

Results in:
- Coordination complexity (when to use which?)
- Duplication (all do similar things)
- Maintenance burden (5 agents to update)
```

**Solution: Parametric Agents**

```javascript
function createResearchAgent(config) {
  return async (state) => {
    const sources = config.sources; // ["web", "academic", "news"]
    const depth = config.depth;     // "shallow" | "deep"
    
    const results = [];
    
    if (sources.includes("web")) {
      results.push(...await searchWeb(state.query));
    }
    
    if (sources.includes("academic")) {
      results.push(...await searchArxiv(state.query));
    }
    
    return { ...state, research_results: results };
  };
}

// Create specialized variants
const webResearcher = createResearchAgent({ sources: ["web"], depth: "shallow" });
const academicResearcher = createResearchAgent({ sources: ["academic"], depth: "deep" });
```

---

## 5. Mental Models

### The Research Team Analogy

```
Traditional approach: One person does everything
- Exhausted
- Shallow research
- No fact-checking

Multi-agent approach: Specialized team
- Coordinator (Project Manager): Breaks down work
- Researcher (Junior Associate): Gathers raw data
- Analyst (Senior Associate): Interprets findings
- Fact-Checker (QA Reviewer): Verifies accuracy
- Synthesizer (Report Writer): Creates final deliverable

Mental model: You're building a research department, not hiring one person
```

### The Assembly Line

```
Traditional: Artisan crafts entire product start-to-finish
Multi-agent: Assembly line with specialized stations

Station 1 (Research): Gather materials
Station 2 (Analysis): Process materials
Station 3 (QA): Inspect quality
Station 4 (Packaging): Create final product

Benefits:
- Parallelization (multiple items in pipeline)
- Specialization (each station optimized)
- Quality control (dedicated QA step)
```

### The State as Shared Memory

```
Traditional: Each function call returns a value
Multi-agent: Shared whiteboard everyone can read/write

Whiteboard (State):
┌──────────────────────────────────┐
│ Query: "Impact of AI on jobs"   │
│                                  │
│ Research Results: [...]          │
│   - Written by Research Agent   │
│   - Read by Analyst Agent       │
│                                  │
│ Analysis: "..."                  │
│   - Written by Analyst Agent    │
│   - Read by Fact-Checker        │
│                                  │
│ Final Report: "..."              │
│   - Written by Synthesizer      │
│   - Returned to user            │
└──────────────────────────────────┘

Mental model: State is persistent, agents are ephemeral
```

### The Workflow as State Machine

```
Not: function1() → function2() → function3()
But: State transitions based on conditions

State: "researching"
  ↓ (if enough data)
State: "analyzing"
  ↓ (if low confidence)
State: "researching" (again!)
  ↓ (if high confidence)
State: "synthesizing"
  ↓
State: "complete"

Mental model: Agents don't call each other; state transitions trigger agents
```

---

## 6. Key Takeaways

### Production Checklist

- **✓ Agent Design**: Each agent has clear, single responsibility
- **✓ State Schema**: Define explicit state structure (TypeScript types)
- **✓ Error Handling**: Each agent wrapped in try-catch, graceful degradation
- **✓ Timeouts**: Set max execution time per agent, overall timeout
- **✓ Logging**: Track which agent did what, visualize workflow
- **✓ Cost Monitoring**: Track tokens used per agent, optimize expensive steps
- **✓ Quality Gates**: Verify output quality before proceeding to next agent
- **✓ Human-in-Loop**: Allow human approval for critical decisions

### Advanced Patterns

**1. Dynamic Agent Selection:**

```javascript
// Coordinator chooses agents at runtime
function selectAgents(query) {
  if (query.includes("data") || query.includes("statistics")) {
    return ["research", "data_analyst", "visualizer"];
  } else if (query.includes("code")) {
    return ["research", "code_reviewer", "synthesizer"];
  }
  return ["research", "analyst", "synthesizer"];  // Default
}
```

**2. Agent Memory:**

```javascript
// Agents remember past interactions
const agentMemory = new Map();

function researchAgentWithMemory(state) {
  const previousQueries = agentMemory.get("research") || [];
  
  // Avoid re-searching same thing
  if (previousQueries.includes(state.query)) {
    return state;  // Skip
  }
  
  const result = await researchAgent(state);
  
  previousQueries.push(state.query);
  agentMemory.set("research", previousQueries);
  
  return result;
}
```

**3. Agent Voting:**

```javascript
// Multiple agents vote on decision
async function votingMechanism(state, question) {
  const agents = [analystAgent, factCheckerAgent, synthesizerAgent];
  const votes = await Promise.all(
    agents.map(agent => agent.vote(state, question))
  );
  
  // Majority vote
  const decision = votes.filter(v => v === "approve").length > votes.length / 2
    ? "approve"
    : "reject";
  
  return decision;
}
```

**4. Hierarchical Multi-Agent:**

```javascript
// Meta-agent coordinates multiple sub-workflows
const workflow1 = createResearchWorkflow();
const workflow2 = createAnalysisWorkflow();

const metaWorkflow = new StateGraph();
metaWorkflow.addNode("workflow1", workflow1);
metaWorkflow.addNode("workflow2", workflow2);
metaWorkflow.addNode("combiner", combineResults);
```

### Evaluation Metrics

```
1. Task Success Rate:
   - Did final report answer the query?
   - Manual review of 20 random reports/week
   - Goal: >90% success rate

2. Agent Utilization:
   - Which agents run most often?
   - Which agents find most issues?
   - Optimize or remove underutilized agents

3. Latency:
   - Time per agent
   - Total workflow time
   - Goal: <60 seconds end-to-end

4. Cost Per Query:
   - Tokens used per agent
   - Total cost
   - Goal: <$1 per query

5. Quality:
   - Number of citations
   - Fact-check pass rate
   - User satisfaction (thumbs up/down)
   - Goal: >85% positive feedback
```

### Next Steps

This chapter covered building production multi-agent systems with specialized agents and LangGraph orchestration. You now understand:
- Agent role design and specialization
- LangGraph state management and workflow definition
- Parallel and sequential execution patterns
- Cost optimization and error handling
- When to use multi-agent vs. single-agent

In Chapter 14, we'll build a customer support automation system with ticket classification, automated responses, and CRM integration.
