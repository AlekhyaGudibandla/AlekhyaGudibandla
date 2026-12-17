<div align="center">

<h1>
  <img src="./my_avatar.gif" width="200px" alt="Alekhya Gudibandla"/>
  Hey, I'm Alekhya 👋
</h1>

</div>

### Software Engineer · AI Systems · Backend · Full-Stack · Distributed Systems

**I like building things that are deceptively simple to use and surprisingly interesting to engineer underneath.**

I enjoy taking real-world problems, understanding what makes the underlying workflow messy or repetitive, and turning them into software that is **simpler, faster, more intelligent and easier to use**.

Sometimes that's a few lines of code.

Sometimes it's a distributed system.

Sometimes it's an AI agent.

And sometimes it's realizing that the complicated solution wasn't necessary in the first place.

<br/>

<div align="center">
  <a href="https://linkedin.com/in/alekhya-gudibandla-3571b5256">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/AlekhyaGudibandla">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://leetcode.com/u/alekhyagudibandla2005/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode"/>
  </a>
</div>

---

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=900&center=true&vCenter=true&width=760&lines=Building+systems%2C+not+just+features.;AI+%2B+software+engineering+%2B+systems.;Making+complex+things+feel+simple.;Always+curious+about+what%27s+under+the+abstraction." alt="Typing animation"/>
</div>

---

## 👩‍💻 A little about me

I'm interested in the **full engineering stack** — from algorithms and data structures to backend systems, databases, distributed architectures, cloud infrastructure and modern AI.

I tend to start with the problem rather than the technology.

If a workflow involves people repeatedly copying information, coordinating between systems, waiting for something that doesn't need to be synchronous, or making the same decision over and over, I start wondering whether software can remove some of that work entirely.

That curiosity has taken me across:

**software engineering → backend → distributed systems → AI → multimodal systems → real-time applications**

I enjoy both sides of engineering:

**the "how do we make this work?" side**

and

**the "how do we make this feel effortless?" side.**

---

# ⚙️ Engineering Stack

### Languages

`Java` · `Python` · `TypeScript` · `JavaScript` · `SQL`

### Algorithms & Problem Solving

`Data Structures` · `Algorithms` · `Complexity Analysis` · `Recursion` · `Backtracking` · `Binary Search` · `Sliding Window` · `Two Pointers` · `Trees` · `Graphs` · `Heaps` · `Tries` · `Union-Find` · `Greedy` · `Dynamic Programming`

### Backend Engineering

`Node.js` · `Express` · `FastAPI` · `REST APIs` · `API Design` · `Authentication` · `Authorization` · `JWT` · `WebSockets` · `Async Programming`

### Databases & Data Systems

`PostgreSQL` · `MySQL` · `MongoDB` · `Redis` · `Vector Databases`

`Data Modeling` · `Transactions` · `Indexes` · `Query Optimization` · `Connection Pooling` · `Caching` · `Cache Invalidation`

### Distributed Systems

`Microservices` · `Event-Driven Architecture` · `Message Queues` · `Background Workers` · `Asynchronous Processing` · `Load Balancing` · `Horizontal Scaling` · `Replication` · `Partitioning` · `Sharding` · `Eventual Consistency` · `Idempotency` · `Retries` · `Fault Tolerance` · `Rate Limiting` · `Distributed Locks`

### AI Engineering

`LLMs` · `Agentic AI` · `Multi-Agent Systems` · `RAG` · `Embeddings` · `Vector Search` · `Hybrid Retrieval` · `Reranking` · `Tool Calling` · `Structured Outputs` · `Prompt Engineering` · `AI Evaluation` · `Guardrails` · `LLM Observability`

`LangChain` · `LangGraph` · `PyTorch`

### Multimodal & Voice AI

`Computer Vision` · `Multimodal Models` · `Speech-to-Text` · `Text-to-Speech` · `Voice Agents` · `Streaming Audio` · `Real-Time AI` · `Human Handoff`

### Cloud & Infrastructure

`Linux` · `Docker` · `AWS` · `EC2` · `S3` · `RDS` · `IAM` · `CI/CD` · `GitHub Actions` · `Monitoring` · `Logging`

---

# 🤖 AI Engineering

AI is one of the areas I find most exciting because the interesting engineering increasingly happens **around the model**, not just inside a prompt.

I'm interested in the progression from:

**Models → Applications → Agents → Workflows → AI Systems**

A production AI system can involve:

```text
User
 │
 ▼
Application
 │
 ├──────── Retrieval ────────► Knowledge
 │
 ├──────── State ────────────► Memory
 │
 ▼
Model
 │
 ├──────── Reasoning
 │
 └──────── Tool Calling
             │
          ┌──┼─────┐
          ▼  ▼     ▼
         DB API  Workflow
          │  │     │
          └──┼─────┘
             ▼
          Execution
             │
             ▼
          Evaluation
```

That means going beyond simply calling an LLM API.

I'm interested in:

- transformer and attention fundamentals
- tokens and context windows
- embeddings and semantic representations
- retrieval architecture
- hybrid search
- reranking
- agent state and memory
- tool calling
- multi-agent orchestration
- structured generation
- model routing and fallbacks
- AI evaluation
- hallucination mitigation
- prompt injection and AI security
- latency and inference cost
- tracing and observability
- human-in-the-loop systems

I like experimenting with new models and frameworks.

But the more interesting question is always:

> **What does this capability actually enable, and where does it belong in the system?**

---

# 🏗️ Systems I enjoy thinking about

<img src="https://media.giphy.com/media/WFZvB7VIXBgiz3oDXE/giphy.gif" align="right" hspace="35" vspace="50" width="200" alt="Coding gif">

I like systems where individual components are simple but their interactions matter.

Things like:

**APIs → services → caches → queues → workers → databases → AI workflows**

and the questions underneath them:

- What should happen synchronously?
- What can happen in the background?
- What belongs in a cache?
- What happens when a dependency fails?
- What happens if an event arrives twice?
- Where does consistency matter?
- What can eventually become consistent?
- How should expensive work be retried?
- How does the system behave as traffic grows?
- Where should state live?
- How do we prevent one slow dependency from taking everything down?

A typical architecture might eventually look something like:

```text
                   Client
                     │
                     ▼
                Load Balancer
                     │
                     ▼
                  API Layer
                ┌─────┼─────┐
                │     │     │
                ▼     ▼     ▼
             Redis   DB    Queue
                       │
                       ▼
                    Background
                      Worker
                       │
                  ┌──────┴──────┐
                  ▼             ▼
               Service       AI Job
                  │             │
                  └──────┬──────┘
                         ▼
                      Persistent
                        State
```

The diagram itself isn't the interesting part.

**Understanding why every box exists is.**

<br clear="right"/>

---

# 🚀 What I've been building

I tend to gravitate toward problems where there is a lot of **manual work hiding behind a deceptively simple user experience**.

These projects explore what happens when those workflows are redesigned around automation, AI and strong software engineering.

---

## 🧾 [Tally AI Native](https://github.com/AlekhyaGudibandla/Tally-AI-Native)

### Re-thinking business accounting around automation

Traditional accounting software is very good at **recording and organizing** what a business does.

But a lot of work happens *before* the record exists:

someone reads an invoice, figures out what it means, enters the transaction, categorizes it, updates inventory, checks payments, reconciles accounts and eventually turns everything into reports.

The question behind this project is:

> **What if the accounting system didn't just record the business — what if it actually understood the business activity happening around it?**

Tally AI Native explores that idea through AI-assisted document understanding and controlled business workflows.

AI agents can interpret documents and business events, extract structured information, determine the appropriate workflow and execute deterministic operations through controlled tools.

The engineering challenge is making **probabilistic AI work safely inside a system where financial correctness cannot be probabilistic.**

That means combining AI with deterministic validation, accounting logic, transactions, permissions, auditability and reliable workflows.

**Engineering:**  
`Multi-Agent Systems` · `LLMs` · `Document Intelligence` · `Tool Calling` · `Workflow Orchestration` · `Event-Driven Processing` · `Queues` · `Background Workers` · `PostgreSQL` · `Redis` · `Audit Trails`

---

## ☎️ [VoiceQA](https://github.com/AlekhyaGudibandla/Voice-QA)

### AI observability, simulation and governance for voice agents

Voice agents can sound convincing while still failing at the things that matter: answering accurately, completing a task, following instructions, handling interruptions or respecting safety constraints.

VoiceQA explores how to evaluate those systems beyond a single pass/fail score.

It ingests call recordings, transcribes audio, evaluates conversations across multiple dimensions and turns the results into traceable quality signals. It also supports simulated conversations using configurable personas and test scenarios, making it possible to assess agent behavior before and after changes.

The evaluation workflow is orchestrated as a LangGraph pipeline. Asynchronous workers handle longer-running processing, while Server-Sent Events stream progress to the dashboard instead of requiring clients to repeatedly poll for updates.

The interesting engineering challenge is connecting **audio processing, asynchronous orchestration, LLM-based evaluation and real-time observability** into one coherent system.

**Engineering:**  
`Python` · `FastAPI` · `Next.js` · `TypeScript` · `LangGraph` · `PostgreSQL` · `Redis` · `Celery` · `MinIO / S3` · `Server-Sent Events` · `Speech-to-Text` · `Voice Agent Simulation` · `LLM Evaluation` · `Governance`

---

## 📈 [MarketPulse](https://github.com/AlekhyaGudibandla/Market-Pulse)

### A continuously evolving competitive intelligence engine

Competitive intelligence is not just about collecting articles or summarizing announcements. The useful questions are about change:

What changed in the landscape? Which companies or technologies are connected? Is this development genuinely new? What could it affect, and what evidence supports that conclusion?

MarketPulse models the competitive landscape for AI hardware and developer tools as a temporal knowledge graph. Incoming news, blogs, patents and press releases move through an event-driven ingestion pipeline, where duplicate events are filtered before downstream enrichment.

Kafka decouples ingestion from processing. Entity resolution connects aliases to canonical companies and technologies, while a bi-temporal graph preserves how relationships change over time rather than overwriting historical state.

For investigation, the retrieval engine routes queries across multiple strategies, including hybrid search, GraphRAG, temporal retrieval, multi-hop exploration and contradiction-aware retrieval. Generated intelligence is tied to evidence, with rule-based fallbacks designed to keep core processing reliable when an AI provider is unavailable.

The central engineering challenge is turning **continuously arriving, sometimes duplicated or conflicting information into a traceable and queryable model of how a market is changing.**

**Engineering:**  
`Python` · `FastAPI` · `Apache Kafka` · `Neo4j` · `PostgreSQL` · `pgvector` · `Redis` · `Temporal Knowledge Graphs` · `Entity Resolution` · `Hybrid Retrieval` · `GraphRAG` · `Multi-Agent Workflows` · `LLM Fallbacks` · `Next.js` · `TypeScript`

---

# 🧩 Engineering principles

### Fundamentals over fashion.

Frameworks change.

The fundamentals underneath them don't.

---

### Automate the boring parts.

If software can reliably remove repetitive work, it probably should.

---

### Don't use AI just because you can.

Sometimes an LLM is the right tool.

Sometimes a database constraint is better.

Sometimes a queue is the answer.

Sometimes the best architecture is surprisingly boring.

Knowing the difference matters.

---

### Complexity should earn its place.

Distributed systems are fascinating.

They also shouldn't be introduced because a diagram looks impressive.

Every piece of infrastructure should solve a real problem.

---

### Hide complexity from the user.

I love complicated systems.

I don't want the person using them to know they're complicated.

---

### Measure, then optimize.

Latency.

Throughput.

Reliability.

Cost.

Model quality.

If it matters, measure it.

---

# 🌱 Always exploring


Technology moves too quickly to stop being curious.

I'm constantly keeping up with developments across:

`AI Models` · `Agent Architectures` · `Multimodal AI` · `Inference` · `Retrieval` · `Developer Tools` · `Databases` · `Distributed Systems` · `Cloud Infrastructure` · `Real-Time Applications`

Not every new technology needs to become a project.

Sometimes I just want to know:

**What changed?**

**Why does it matter?**

**What problem does it actually solve?**

**And where would I use it?**

That's part of the job.

And honestly, part of the fun.

<br clear="right"/>

---

# 🎨 Outside the architecture diagrams...


I care about the other side of software too.

Good interfaces.

Tiny UX details.

Information hierarchy.

Products that don't make users think unnecessarily.

And occasionally spending far too long deciding whether a button is *actually* in the right place.

Because the end goal isn't:

> **"Look how much technology we used."**

It's:

> **"Look how little the user had to worry about."**

<br clear="right"/>

---

# 📊 GitHub

<div align="left">

<img src="https://github-readme-stats.vercel.app/api?username=AlekhyaGudibandla&show_icons=true&hide_border=true&rank_icon=github" height="170"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AlekhyaGudibandla&layout=compact&hide_border=true" height="170"/>

</div>

---

<div align="left">

### Build things. Understand them. Break them. Make them better.

**Always curious about what happens underneath the abstraction.**

<br/>

</div>
