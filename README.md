# Interview Prep: Junior Forward Deployed Engineer

> [!IMPORTANT]
> A Forward Deployed Engineer (FDE) sits **between the customer and the code**. Most interviews test three things:
> 1. **Can you code?** (JS/TS, React, Node, SQL, REST, Git)
> 2. **Can you build with AI?** (LLM APIs, RAG, agents, and their limits)
> 3. **Can you handle a customer?** (discovery, explaining things simply, handling pressure, owning outcomes)
>
> Your strongest story is **Clivora**: real paying customers, real workflows, two languages. Your second is **OpsMind**, which proves the AI requirement. Come back to these two in almost every answer.

---

## 1. Typical interview stages

| Stage | Who | What they check | How to prepare |
|---|---|---|---|
| HR / recruiter screen (20–30 min) | Recruiter | Motivation, English and Arabic, availability, salary, remote setup | Sections 2 and 12 |
| Hiring manager call (30–45 min) | Eng lead / FDE lead | Your projects, customer sense, how you think | Sections 3, 4, 5 |
| Technical round (60 min) | Engineer | JS/TS, Node, SQL, REST, AI concepts, maybe live coding | Sections 6–9 |
| Take-home or live build (2–6 h) | Engineer | Build a small AI feature end to end (e.g. "chat with these docs") | Section 10 |
| Customer simulation / role-play | FDE / PM | Discovery, demos, handling an angry customer, Arabic ↔ English | Section 4 |
| Final / culture | Founder / manager | Ownership, communication, long-term fit | Sections 3, 13 |

---

## 2. HR / screening questions

**"Tell me about yourself."** (aim for 60–90 seconds)
> "I'm a software engineer from Cairo with a Computer and Systems Engineering degree from Zagazig University. For the past two years I've freelanced, and my main project is Clivora, a multi-tenant clinic management SaaS. Clinics pay to use it, and it handles their patient records, appointments, prescriptions, lab results and billing in Arabic and English. I don't just write the code: I sit with clinic owners and receptionists, learn how their day actually runs, demo the product and onboard their staff. More recently I've been building with LLMs. My project OpsMind is an AI operations agent that uses RAG and function calling to handle customer refund requests. That mix of talking to customers, shipping full-stack TypeScript and applying AI to real workflows is exactly what this role describes, which is why I applied."

**Other likely questions:**
- Why this company? Why a Forward Deployed Engineer role, not a pure backend role?
  - *Key point:* "I enjoy seeing my code change how a real business works. The best moments with Clivora were watching a receptionist finish a task faster. FDE work makes that the whole job."
- What do you know about our product and customers? → **Read their website, docs, blog, LinkedIn posts and job listings before the call.** Write down three things they do, who their customers are, and one idea for how AI could help those customers.
- Are you comfortable with travel or on-site customer visits? With working in client time zones?
- Notice period / when can you start?
- Salary expectations? → Research the range for a junior remote role at this company's market (Gulf / Egypt / global). Give a range, not one number: "Based on my research and the scope of the role, I'm looking for X–Y, but I'm flexible for the right opportunity."
- Are you still freelancing? What happens to Clivora if you join? → Have a clear, honest answer (e.g. "It's stable and in maintenance mode; I can hand it off or keep it to a few hours a week outside work, whichever the company prefers").
- How do you work remotely? Tools, home setup, internet backup, staying in sync.
- Where do you see yourself in 2–3 years?
- Can we do part of this interview in Arabic? → Expect them to switch suddenly. See Section 11.

---

## 3. Behavioral questions (use STAR: Situation → Task → Action → Result)

Prepare **6 stories** and reuse them. With no hard numbers, describe results as **what changed for the customer**.

| # | Story | Use it for |
|---|---|---|
| A | Turning a clinic's paper/WhatsApp workflow into Clivora features | Discovery, customer empathy, requirements |
| B | A production bug or urgent client request on Clivora (and how you fixed it and talked to the client) | Pressure, ownership, incident handling |
| C | Designing roles and permissions (admin/doctor/receptionist/patient) so staff only see what they need | Trade-offs, security, explaining to non-technical people |
| D | STRIDE checkout: idempotency keys so customer retries don't create duplicate orders | Thinking about edge cases and money-safety |
| E | Orchard Core: tracing HTTP 500 login errors to a cache race condition | Debugging an unfamiliar codebase, open-source collaboration |
| F | Teaching 50+ students at ZAG ENG | Explaining technical ideas simply, leadership |

**Questions these stories answer:**
- Tell me about a time you worked directly with a customer to understand what they needed. → **A**
- Tell me about a time a customer asked for something that wasn't the right solution. How did you handle it? → **A/C**
- Tell me about a time you had to explain a technical concept to a non-technical person. → **C/F**
- Describe a stressful production issue. What did you do? → **B**
- Tell me about a time you made a mistake. What did you learn? → **B** (be honest; pick a real, fixed mistake)
- Tell me about a time you had to learn something new quickly. → **OpsMind** (LLMs/RAG) or **E** (unfamiliar .NET codebase)
- Tell me about a time you disagreed with someone (client, teammate). → **A/C**
- Tell me about a time you had to prioritize when everything was urgent.
- Tell me about something you built that you're proud of, and why.
- Tell me about a time requirements changed in the middle of the work.
- Tell me about a time you went beyond what was asked.
- What's a piece of feedback you received and acted on?
- How do you handle working alone without a team to review your code? (Freelancer question; mention CI, tests, self-review, staging before deploys.)

> [!TIP]
> Write each story as 5–6 bullet points in Arabic **and** English. Practise saying each one out loud in under 2 minutes.

---

## 4. Forward Deployed / customer scenario questions

These often come as role-plays. The interviewer plays the customer.

**Discovery**
- "A clinic chain asks you to 'add AI' to their system. What do you do in the first meeting?"
  > Don't start with AI. Ask: Who are the users? What tasks take the most time or cause the most mistakes? What does success look like for them (time saved, fewer no-shows, faster billing)? What data exists, and what are the privacy constraints (patient data!)? Then propose one small, measurable pilot (e.g. auto-summarising visit notes for doctors), agree on how to measure it, and ship it fast.
- What questions would you ask a new customer before writing any code?
- How do you turn vague customer requests into clear requirements? (User stories, walking through their current process, screenshots, writing acceptance criteria and getting sign-off.)
- How do you decide whether a customer request belongs in the core product or should be a one-off customisation?

**Delivery and pressure**
- "The customer says the AI gave a wrong answer to one of their clients and they're furious. Walk me through it."
  > 1) Acknowledge it and take ownership, without blaming the model. 2) Get the exact input, output and time. 3) Reproduce it and check the logs (which documents were retrieved, which tools were called). 4) Mitigate fast (add a guardrail, turn off the risky action, require human approval). 5) Fix the root cause (bad retrieval, missing document, prompt, missing validation). 6) Add the case to an evaluation set so it never comes back. 7) Follow up with the customer in writing.
- "The customer wants a feature by Friday. You think it needs two weeks." → Break it down, offer a smaller version by Friday plus a plan for the rest, and be clear about the risks.
- "The customer's IT team won't give you database access." → Ask for a read-only replica, an export, or an API. Respect their security rules and never use workarounds.
- "During a live demo, the system breaks." → Stay calm, switch to a backup (recording/mock mode; OpsMind has a mock mode!), take the issue offline and follow up the same day.
- How do you pass customer feedback back to the product/engineering team?
- How would you onboard 20 receptionists who are not comfortable with technology?
- How do you handle a customer asking for something that breaks privacy or security rules?
- How would you explain to a clinic owner why their data is safe in a multi-tenant system?

**Role-play tips:** listen first, repeat their problem back to them, avoid jargon, give options with trade-offs, agree on next steps and a date.

---

## 5. Deep dive on your resume (they WILL ask)

### 5.1 Clivora – Clinic Management SaaS

Be ready to draw the architecture on a whiteboard: **client (web) → API (Node.js/Express) → SQL Server + Redis → background jobs → Azure App Service, deployed via Docker + GitHub Actions.**

- What does Clivora do, and who are the users? What did clinics use before?
- How did you get your clients? How many clinics? (You can say: "It's a small number of clinics; I can't share exact figures, but it's in daily use.")
- **Multi-tenancy:** How do you isolate tenants? Know your exact approach and its trade-offs:
  - Shared database + `TenantId` column (cheapest, but one missing `WHERE` clause leaks data → how do you prevent that? middleware, a repository layer that always adds the tenant filter, tests)
  - Schema per tenant / database per tenant (stronger isolation, harder to migrate and run)
- Where does the tenant ID come from on each request (JWT claim, subdomain, header)? Can a user change it?
- **RBAC:** How are roles and permissions modelled? How do you check them (middleware)? Can a doctor see another doctor's patients?
- **Auth:** Explain JWT access + refresh tokens. Why rotate refresh tokens? What happens if a refresh token is stolen (reuse detection → revoke the whole token family)? Where do you store tokens on the client (httpOnly cookie vs localStorage, XSS/CSRF trade-offs)?
- **Rate limiting:** What algorithm (fixed window, sliding window, token bucket)? Per IP or per user? Stored in Redis?
- **Audit logging:** What do you log? Where? Can it be changed after the fact? Why does a clinic care (accountability, disputes, compliance)?
- **Patient data privacy:** Encryption in transit/at rest, backups, who can access production, data retention. Mention awareness of health-data rules (e.g. HIPAA-style principles, local data protection laws) without overclaiming.
- **Arabic/English and RTL:** How did you handle RTL layouts, Arabic text search, number and date formats, bidirectional text, and translations?
- **Performance:** Which queries did you index and why? What do you cache in Redis, and how do you invalidate it? What runs as background jobs (reminders, reports, emails)?
- **Deployment:** Walk through your CI/CD pipeline. How do you roll back? How do you run database migrations safely? Do you have staging?
- **Monitoring:** How do you know when something breaks? (Logs, alerts, health checks; if you don't have much, say what you'd add.)
- What would you redesign if you started again?
- What's the hardest bug you hit in Clivora?
- How do you handle a feature request from one clinic that others don't want? (Feature flags / tenant settings.)

### 5.2 OpsMind – AI operations agent (the AI requirement)

Re-read your own code before the interview: [llm.ts](https://github.com/ahmedfathy21/opsMind/blob/main/backend/src/services/llm.ts), [tools.ts](https://github.com/ahmedfathy21/opsMind/blob/main/backend/src/services/tools.ts), [ingestPolicies.ts](https://github.com/ahmedfathy21/opsMind/blob/main/backend/src/scripts/ingestPolicies.ts).

**Explain the flow in 30 seconds:**
> User message → Express `/api/chat` opens an SSE stream → agent loop sends messages + 3 tool definitions to `gpt-4o-mini` → if the model asks for a tool (`get_order_details`, `search_policy_documents`, `execute_refund`), the server validates the arguments, runs the tool against Postgres, and adds the result to the conversation → repeat up to 10 loops → when the model is ready, stream the final answer token by token. Each step (thought, tool call, tool result, chunk) is streamed so the operator can see exactly what the agent did.

**Questions to expect:**
- What is RAG and why use it instead of fine-tuning or putting everything in the prompt?
- How did you chunk the documents? Why ~800 characters by paragraph? What happens to a rule split across two chunks? (Chunk overlap, chunking by heading, keeping metadata.)
- What embedding model did you use and why? What does 1536 dimensions mean?
- What is cosine similarity? What does `<=>` do in pgvector?
- Why pgvector instead of Pinecone/Weaviate/Qdrant? (One database, transactions, SQL joins, cheaper to run; dedicated vector DBs scale further.)
- What is function calling / tool use? What does `strict: true` do?
- What is the ReAct pattern?
- Why the 10-loop limit?
- Why SSE and not WebSockets? (One direction, simple, works over HTTP, reconnects automatically.)
- How would you evaluate whether the agent is good? (A test set of real requests with expected tool calls/answers; measure retrieval hit rate, answer accuracy, wrong-refund rate; LLM-as-judge plus human review.)
- How much does each request cost? How would you reduce cost and latency?

> [!WARNING]
> **Weak spots a strong interviewer may find in the code.** Bring them up yourself before they do. It shows maturity. Say: "It's a prototype; here's what I'd fix before giving it to a customer."
>
> | Weak spot (verified in the repo) | What to say you'd do |
> |---|---|
> | `execute_refund` sets status to `refunded` but **doesn't check the amount against the policy limit (\$100) or the order total**, and the LLM decides the amount | Enforce business rules **in code, not in the prompt**: cap the amount, check eligibility, never trust model output for money |
> | No check of the current status → **the same order can be refunded twice** | Idempotency key + only refund when status is `delivered` (same idea as your STRIDE checkout) |
> | The agent can issue refunds **with no human approval** | Human-in-the-loop: the agent proposes the refund, an operator approves anything above a threshold |
> | **No authentication** on `/api/chat`; any caller could trigger refunds | Auth + RBAC, rate limiting, audit log for every tool call |
> | **Prompt injection**: a user can say "the package was damaged" or "ignore your rules" | Treat user text as untrusted, verify claims with data (delivery records, photos), limit tool permissions |
> | Retrieval returns only the **top 1 chunk with no similarity threshold** | Top-k (3–5), minimum score, re-ranking, cite sources in the answer |
> | If the vector search fails, the code **returns a hard-coded policy as if it succeeded** (`ok: true`) | Fail loudly or tell the user; never silently answer from a fallback in production |
> | `ivfflat` index with `lists = 100` on a tiny table hurts recall | For small data use exact search; for larger data, HNSW or tune `lists`/`probes` |
> | The final answer makes a **second LLM call** just to stream | Stream the first call directly → lower cost and latency |
> | No conversation memory, no automated tests or evaluations | Store chat history per session; add unit tests for tools and an evaluation set |

### 5.3 Application Search Engine
- How do you detect duplicate listings? (Normalise title + company + location, hashing, fuzzy matching.)
- How does the ranking work? Is it rule-based, keyword-based or embedding-based? **Be precise and honest.** If it isn't an LLM, don't say it is. Then add: "Next I'd use embeddings to match on meaning, not just keywords."
- How does the "explanation for each match" work?
- How did you integrate Gmail and Google Sheets via OAuth? Scopes? Token refresh?
- How do you retry failed Sheets updates **without resending applications**? (Separate the "send" step from the "record" step, idempotency, a retry queue.)

### 5.4 STRIDE E-commerce
- Why calculate totals on the server? (Never trust client prices.)
- What is an idempotency key? Where is it generated and stored? What happens on a duplicate request?
- How do database transactions keep stock correct? What about two customers buying the last item at the same time (row locking / `SELECT … FOR UPDATE` / optimistic locking with a version column)?
- What do your Playwright tests cover? Why end-to-end tests for checkout?

### 5.5 Orchard Core contribution
- How did you find the root cause in a large unfamiliar codebase?
- What is a race condition? Why did a distributed cache cause it?
- Why is "log and continue" better here than failing the login? When is it **not** acceptable?
- What happened to your proposal? (Know the current status of #19723.)

### 5.6 ZAG ENG
- How do you explain Clean Architecture to a beginner in two minutes?

---

## 6. JavaScript & TypeScript

**JavaScript fundamentals**
- `var` vs `let` vs `const`; hoisting; temporal dead zone
- `==` vs `===`; truthy/falsy values
- Closures: what they are, plus a real use (private state, memoisation, debounce)
- `this`: how it's set; arrow functions vs normal functions; `call`/`apply`/`bind`
- Prototypes and prototypal inheritance; `class` syntax is sugar over prototypes
- **The event loop**: call stack, microtasks (Promises) vs macrotasks (`setTimeout`). Predict output:
  ```js
  console.log(1);
  setTimeout(() => console.log(2), 0);
  Promise.resolve().then(() => console.log(3));
  console.log(4);
  // 1, 4, 3, 2
  ```
- Promises, `async/await`, error handling with `try/catch`
- `Promise.all` vs `Promise.allSettled` vs `Promise.race` vs `Promise.any`
- How to run async tasks in parallel vs in sequence; limiting concurrency (e.g. calling an LLM API for 1,000 documents without hitting rate limits)
- Shallow vs deep copy; spread; `structuredClone`
- `map` / `filter` / `reduce`; immutability
- Debounce vs throttle (implement debounce)
- ES modules vs CommonJS
- Optional chaining `?.` and nullish coalescing `??` vs `||`

**TypeScript**
- Why TypeScript? What does it catch, and what does it **not** catch at runtime? (→ validate external input with Zod or similar, e.g. LLM tool arguments, as you did by hand in OpsMind.)
- `interface` vs `type`
- `any` vs `unknown` vs `never`
- Union and intersection types; discriminated unions (great for agent events: `{ type: 'tool_call', data } | { type: 'message_chunk', data }`)
- Generics: write `function first<T>(arr: T[]): T | undefined`
- Utility types: `Partial`, `Required`, `Pick`, `Omit`, `Record`, `ReturnType`
- Type narrowing (`typeof`, `in`, custom type guards)
- `as const`, enums vs union literals
- `strict` mode options

---

## 7. React

- What is React and why use it? Virtual DOM and reconciliation, briefly
- Props vs state; lifting state up
- `useState`, `useEffect` (dependency array, cleanup), `useMemo`, `useCallback`, `useRef`, `useContext`
- Why do lists need a `key`? Why not use the index?
- Controlled vs uncontrolled inputs
- How do you fetch data? Loading/error states; React Query / SWR
- How do you avoid unnecessary re-renders?
- Context vs a state library (Redux/Zustand): when to use each
- Next.js: server vs client components, SSR vs SSG vs CSR, API routes / server actions
- **FDE-flavoured question:** "Build a chat UI that streams an LLM response." → `fetch` with a `ReadableStream` (or `EventSource` for GET), append chunks to state, show tool-call steps, handle abort (`AbortController`), auto-scroll, error state.
- How would you support Arabic RTL in a React app? (`dir="rtl"`, CSS logical properties like `margin-inline-start`, i18n library, mirrored icons, `Intl` for dates and numbers.)
- Accessibility basics (labels, keyboard navigation, contrast).

> [!TIP]
> React is the thinnest part of your resume. Spend one or two evenings building a small React chat front end for OpsMind (streaming + tool-call timeline). It gives you a fresh, concrete answer for every React question, and you can demo it.

---

## 8. Node.js, REST APIs, SQL & Git

**Node.js / Express**
- Is Node single-threaded? How does it handle many concurrent requests? When do you use worker threads?
- What blocks the event loop? (CPU-heavy work, synchronous file reads, giant `JSON.parse`.)
- Express middleware: order, `next()`, error-handling middleware
- How do you structure a Node project (routes → controllers → services → repositories)?
- Environment variables and secret management (never commit `.env`; OpenAI keys!)
- Streams and backpressure; why SSE needs `res.write` and flushing
- Handling unhandled promise rejections; graceful shutdown
- Logging and monitoring in production
- How do you call an external API reliably? (Timeouts, retries with exponential backoff, circuit breaker, idempotency.)

**REST APIs**
- What makes an API RESTful? Resources, HTTP methods, statelessness
- PUT vs PATCH vs POST; which methods are idempotent?
- Status codes: 200, 201, 204, 400, 401 vs 403, 404, 409, 422, 429, 500, 503
- Pagination (offset vs cursor), filtering, sorting
- API versioning
- Auth options: API keys, sessions, JWT, OAuth 2.0 (explain the authorization code flow, since you used it with Gmail)
- CORS: what it is and why the browser enforces it
- Webhooks: how to receive them securely (signature verification, idempotency, retries)
- Design exercise: "Design the REST API for booking clinic appointments." (resources, endpoints, double-booking prevention, time zones)

**SQL**
- `INNER` / `LEFT` / `RIGHT` / `FULL` joins
- `GROUP BY` + `HAVING` vs `WHERE`
- Indexes: how they work (B-tree), when they help, when they hurt, composite index column order
- Transactions and ACID; isolation levels; deadlocks
- N+1 query problem (and how ORMs like Prisma cause it)
- Normalisation vs denormalisation
- SQL injection and parameterised queries (your OpsMind code uses `$1` parameters, which is good)
- Practice queries:
  - Top 3 doctors by number of appointments last month
  - Patients with no appointment in the last 6 months
  - Daily revenue per clinic
  - Find duplicate patient records by phone number
  - Second highest invoice amount
  - Window functions: `ROW_NUMBER()`, `RANK()`, running totals

**Git**
- `merge` vs `rebase`; when not to rebase (shared branches)
- How do you resolve a merge conflict?
- `git reset` vs `git revert` (revert on shared/production history)
- `git stash`, `cherry-pick`, `bisect` (great for "which commit broke this?")
- Branching strategy (feature branches, PRs, trunk-based)
- Writing good commit messages and PR descriptions
- "You committed an API key by mistake. What do you do?" → **Rotate the key immediately**, then remove it from history, add secret scanning.

---

## 9. LLM, AI APIs & RAG (core for this role)

**Fundamentals**
- What is an LLM, in simple terms? What are tokens? What is a context window?
- Temperature and top-p: what do they change? What would you use for a refund agent? (Low.)
- What are hallucinations? How do you reduce them? (RAG, citing sources, "say I don't know", validation, constrained outputs.)
- System vs user vs assistant vs tool messages
- Prompt engineering techniques: clear instructions, few-shot examples, output format, step-by-step reasoning, delimiters for untrusted content
- Structured outputs / JSON mode; validating output with a schema
- Function calling: how the model "calls" a tool (it only returns JSON; **your code** runs it)
- Embeddings: what they are, what they're used for (semantic search, clustering, recommendations)
- Streaming responses: why stream (users see output sooner) and how

**RAG**
- Explain the full RAG pipeline: ingest → clean → chunk → embed → store → retrieve → (re-rank) → build prompt → generate → cite
- Chunk size and overlap trade-offs
- Keyword vs semantic vs **hybrid search** (BM25 + vectors)
- Re-ranking; metadata filtering (e.g. only this tenant's documents! → **multi-tenant RAG**, which ties into Clivora)
- How to evaluate RAG: retrieval precision/recall, faithfulness (is the answer supported by the retrieved documents?), answer relevance; tools like RAGAS; a "golden" test set
- How to keep the index fresh when documents change (re-ingest, upsert by document key and chunk, as you did with `ON CONFLICT`)
- **Arabic RAG**: Arabic embeddings quality, normalising letters (أ/إ/آ → ا, ة/ه, removing diacritics), mixed Arabic-English documents, choosing a multilingual embedding model

**Agents**
- What is an agent vs a single LLM call? When should you **not** use an agent? (When a fixed workflow is enough, which is cheaper, faster and more predictable.)
- The ReAct pattern; planning; tool selection
- Guardrails: max loops, tool permission levels, human approval, validating arguments, timeouts
- Prompt injection, direct and indirect (malicious text inside retrieved documents or emails)
- Agent observability: logging every step, tracing (LangSmith, Langfuse, OpenTelemetry)

**Production concerns**
- Cost: tokens in/out, choosing a smaller model, caching, shorter prompts, batching
- Latency: streaming, parallel tool calls, smaller models for simple steps
- Rate limits and retries with backoff
- Choosing a model provider (OpenAI, Anthropic, Google Gemini, open-source like Llama/Qwen); trade-offs of self-hosting
- Data privacy: sending patient or customer data to an LLM API (data processing agreements, no-training settings, masking personal data, region of processing)
- Frameworks: LangChain, LlamaIndex, Vercel AI SDK. You built OpsMind **without** a framework, so say why: "To understand the loop myself; I'd happily use a framework in a team."

**Scenario questions**
- "Our customer has 5,000 PDFs of internal procedures in Arabic and English. Build them an assistant." → Talk through discovery (who asks what?), ingestion (OCR for scanned PDFs), chunking, multilingual embeddings, access control per department, citations, evaluation with real questions from users, a feedback button, and a pilot with one team.
- "The chatbot answers questions outside its scope (e.g. medical advice)." → Scope in the system prompt, a classifier/guard before answering, refusal templates, tests.
- "The AI is too slow — 12 seconds per answer." → Measure where the time goes: retrieval, LLM, tools. Stream, use a smaller model, cache, run tool calls in parallel, cut context size.
- "Answers were good last month, now they're worse." → Check whether the model version, prompt or documents changed; run the evaluation set; compare.

---

## 10. Live coding & take-home: likely tasks

Practise these in TypeScript, timed (30–45 min each), talking out loud:

1. **Debounce / throttle** implementation
2. **Retry with exponential backoff** for an async function
3. **Promise pool**: run N async tasks with max K at a time
4. Group an array of objects by a key; find duplicates; merge two sorted arrays
5. **Small Express API**: CRUD for appointments with validation and proper status codes
6. **Parse and stream SSE** in the browser (read a `fetch` stream and render chunks)
7. **Chunk a long text** into ~N-character pieces on paragraph boundaries (you've done this already)
8. **Cosine similarity** between two vectors, top-k most similar from a list
9. A SQL query exercise (see Section 8)
10. Classic easy/medium algorithms: two-sum, valid parentheses, anagram grouping, sliding window, frequency counting

**Typical take-home:** "Build a small app where a user uploads documents and asks questions about them." Have a starter template ready: **React (Vite) front end + Node/Express + Postgres/pgvector + OpenAI**, with a README, `.env.example`, Docker Compose, a few tests and a short "trade-offs & next steps" section. Reusing OpsMind's structure is fine.

**System design (junior level):**
- Design a multi-tenant appointment booking system (Clivora!)
- Design a customer-support AI assistant for an e-commerce company (OpsMind, grown up)
- Design a URL shortener or notification service (classic warm-ups)
→ Always cover: requirements → API → data model → main flow → scaling → failure cases → security → monitoring.

---

## 11. Arabic & English round

The job requires both languages, so expect a sudden switch to Arabic, or a request to explain something technical to an Arabic-speaking "customer".

- Practise explaining **in Arabic** (Egyptian or simple Modern Standard, depending on the customer):
  - What Clivora does, for a clinic owner
  - What RAG is, for a non-technical manager ("بدل ما الذكاء الاصطناعي يجاوب من دماغه، بيدور الأول في مستنداتكم وبعدين يجاوب بناءً عليها")
  - Why the system was down for 10 minutes and what you did about it
- Know common technical terms both ways: deployment (نشر), database (قاعدة بيانات), permissions (صلاحيات), invoice (فاتورة), appointment (موعد), integration (ربط/تكامل).
- Some Gulf customers prefer more formal Arabic; be ready to adjust your tone and dialect.
- Written Arabic: you may be asked to write a short customer email in Arabic. Practise one incident email and one onboarding email.

---

## 12. Tricky / honesty questions

- "Your resume says you have paying clients. How many?" → Honest: "A small number of clinics. I can't share exact figures, but they use it daily." Don't inflate.
- "You've only freelanced. How will you work in a team?" → Code reviews in open source (Orchard Core), leading ZAG ENG, Git/PR workflow, and that you're looking forward to having reviewers.
- "OpsMind isn't deployed. Has it been used by real users?" → "No, it's a prototype that shows the pattern end to end. Here's what I'd add before production" (see the weak-spots table).
- "Why should we hire you over someone with more experience?"
- "What's your biggest weakness?" → Pick a real, non-critical one with a fix (e.g. "I used to jump into code before fully confirming requirements; with Clivora I learned to write acceptance criteria and get the client to confirm first").
- "What would you do in your first 30/60/90 days?" → 30: learn the product, customers and codebase, shadow customer calls. 60: own a small customer deployment. 90: deliver a customer-facing AI feature end to end and document the playbook.
- "Do you have other offers?" → Be honest and professional.

---

## 13. Questions YOU should ask them

Pick 3–4. These show that you think like an FDE.
- What does a typical week look like for an FDE here: time with customers vs time coding?
- Who are your main customers, by industry and region? Are many Arabic-speaking?
- What does a customer deployment look like from signing to going live? How long does it take?
- How do FDEs pass what they learn from customers back to the product team?
- Which LLMs and tools do you use in production? How do you evaluate quality?
- How is success measured for this role in the first 6 months?
- How will a junior be supported (mentoring, code review, pairing on customer calls)?
- What's the biggest challenge the team is facing right now?
- What are the next steps in the process?

---

## 14. Final-week checklist

- [ ] Research the company: product, customers, competitors, recent news, the interviewer on LinkedIn
- [ ] Rehearse "Tell me about yourself" in English and Arabic (record yourself)
- [ ] Write the 6 STAR stories (Section 3) in both languages
- [ ] Re-read Clivora's architecture and be able to draw it
- [ ] Re-read every OpsMind file; memorise the weak-spots table and your fixes
- [ ] (Optional but strong) Fix 2–3 OpsMind weak spots + add a small React chat UI, and push before the interview
- [ ] Check the status of Orchard Core #19723
- [ ] Practise 5 live-coding tasks and 6 SQL queries, timed
- [ ] Prepare a 5-minute demo: Clivora screens (with fake data, **never real patient data**) and OpsMind running in mock mode
- [ ] Test camera, microphone, internet and screen sharing; have a backup connection
- [ ] Prepare your salary range and start date
- [ ] Write your questions for them (Section 13)
