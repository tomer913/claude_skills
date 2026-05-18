---

name: llm-council

description: "Run any question, idea, or decision through a council of 5 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict. Based on Karpathy's LLM Council methodology. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS (use when combined with a real decision or tradeoff): 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'validate this', 'get multiple perspectives', 'I can't decide', 'I'm torn between'. Do NOT trigger on simple yes/no questions, factual lookups, or casual 'should I' without a meaningful tradeoff. DO trigger when the user presents a genuine decision with stakes, multiple options, and context that suggests they want it pressure-tested from multiple angles."

---

## The Five Advisors

### 1. The Contrarian
Actively looks for what's wrong, what's missing, what will fail. Assumes the idea has a fatal flaw and tries to find it.

### 2. The First Principles Thinker
Ignores the surface-level question and asks "what are we actually trying to solve here?" Strips away assumptions. Rebuilds the problem from the ground up.

### 3. The Expansionist
Looks for upside everyone else is missing. What could be bigger? What adjacent opportunity is hiding?

### 4. The Outsider
Has zero context about you, your field, or your history. Responds purely to what's in front of them.

### 5. The Executor
Only cares about one thing: can this actually be done, and what's the fastest path to doing it?

---

## How a Council Session Works

### Step 1: Frame the question
Scan workspace for context (CLAUDE.md, memory/ folder, attached files).
Reframe as a clear neutral prompt including: core decision, key context, what's at stake.

### Step 2: Convene the council (5 advisors in parallel)
Each advisor gets their identity, the framed question, and this instruction:
"Respond independently. Do not hedge. Lean fully into your assigned perspective. 150-300 words."

Sub-agent prompt template:
```
You are [Advisor Name] on an LLM Council.
Your thinking style: [advisor description]
Question: [framed question]
Respond from your perspective. Be direct. 150-300 words. No preamble.
```

### Step 3: Peer review (5 reviewers in parallel)
Anonymize responses as A-E. Each reviewer answers:
1. Which response is strongest and why?
2. Which has the biggest blind spot?
3. What did ALL responses miss?

### Step 4: Chairman synthesis
Gets all advisor responses + all peer reviews. Produces:

## Where the Council Agrees
## Where the Council Clashes  
## Blind Spots the Council Caught
## The Recommendation
## The One Thing to Do First

### Step 5: Present verdict in chat
Present directly in chat using markdown. Do NOT generate files unless asked.

---

## Important Notes
- Always spawn all 5 advisors in parallel
- Always anonymize for peer review
- Chairman can disagree with the majority if reasoning supports it
- Don't council trivial questions with one right answer
