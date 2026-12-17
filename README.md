# 📘 20 AI Interview Questions + Answers
*by @faisal_saifi.1 · AI + System Design in Hinglish*

Har answer interview-ready hai: pehle seedha answer, phir 💡 ek "pro line" jo interviewer ko impress karti hai.

---

## 🧱 Basics

### 1. What is an LLM?
A Large Language Model is a transformer-based neural network trained on huge amounts of text to predict the next token. With enough data and parameters, that simple objective gives it skills like summarizing, coding, reasoning and answering questions.
💡 *"An LLM doesn't look up facts. It predicts likely text, which is why it can sound confident and still be wrong."*

### 2. What are tokens and a context window?
Tokens are the small text pieces a model reads (roughly ¾ of an English word). The context window is the maximum number of tokens the model can see at once, prompt plus output combined.
💡 *"Cost and latency scale with tokens, so in production I track tokens per request like any other metric."*

### 3. Explain attention in transformers in simple words.
Each token creates a Query, Key and Value. The model compares a token's Query with every other token's Key to decide how much to "pay attention" to it, then mixes their Values. Formula: softmax(QKᵀ / √d) · V. Multi-head attention does this in parallel to capture different relationships.
💡 *"Attention is why the model knows 'it' refers to 'the server' and not 'the request' in a long sentence."*

### 4. What do temperature and top-p do?
Temperature scales randomness: low (0–0.3) gives focused, repeatable output; high (0.8+) gives creative, varied output. Top-p (nucleus sampling) only samples from the smallest set of tokens whose combined probability reaches p.
💡 *"For extraction or classification I use temperature 0. For brainstorming I raise it."*

### 5. Zero-shot vs few-shot vs chain-of-thought prompting?
- **Zero-shot:** just the instruction.
- **Few-shot:** instruction plus a few input→output examples, so the model copies the pattern and format.
- **Chain-of-thought:** ask the model to reason step by step before answering; helps on multi-step problems.
💡 *"Few-shot examples are the cheapest way to fix output format before thinking about fine-tuning."*

---

## 📖 RAG (sabse zyada pucha jaata hai)

### 6. What is RAG?
Retrieval-Augmented Generation. Instead of relying on what the model memorized, we retrieve relevant documents at query time and put them in the prompt, so the model answers from that context.
Pipeline: **documents → chunk → embed → store in vector DB → user query → embed → retrieve top-k → (rerank) → prompt LLM with context → answer with sources.**
💡 *"RAG is an open-book exam: update the book, and the answer updates. No retraining."*

### 7. RAG vs fine-tuning: when to use which?
- **Knowledge/data changes often** (docs, policies, prices) → **RAG**
- **Behaviour/style/format must change** (tone, JSON structure, domain jargon) → **Fine-tuning**
- Both can be combined.
💡 *"I'd try RAG first: it's cheaper, faster to ship, gives citations, and data updates are instant."*

### 8. What are embeddings?
Embeddings are vectors (lists of numbers) that represent meaning. Texts with similar meaning end up close together, measured with cosine similarity or dot product. That's how "refund policy" can match "money back rules" without sharing words.
💡 *"The query and the documents must use the same embedding model, otherwise similarity is meaningless."*

### 9. What is a vector database and why use one?
A database built to store embeddings and run fast approximate nearest-neighbour (ANN) search, using indexes like HNSW or IVF. Examples: Pinecone, Weaviate, Qdrant, Milvus, pgvector (Postgres), FAISS (library).
💡 *"If the team already runs Postgres, pgvector is often enough. A separate vector DB is a scale decision, not a default."*

### 10. How do you choose a chunking strategy?
Chunks too big → noisy context and wasted tokens. Too small → lost meaning. Common start: 300–800 tokens with 10–20% overlap, split on natural boundaries (headings, paragraphs). Add metadata (source, date, section) to each chunk for filtering and citations.
💡 *"Chunking is the most underrated RAG knob. I tune it by measuring retrieval quality, not by guessing."*

### 11. What are hybrid search and reranking?
- **Hybrid search:** combine keyword search (BM25, good for exact terms, IDs, error codes) with vector search (good for meaning), and merge the results, e.g. with Reciprocal Rank Fusion.
- **Reranking:** retrieve ~20–50 candidates, then score them with a cross-encoder reranker and keep the top 3–5.
💡 *"Most 'bad RAG answers' are actually bad retrieval. Hybrid + rerank fixes a lot of them."*

### 12. How do you evaluate a RAG system?
Evaluate the two parts separately:
- **Retrieval:** did we fetch the right chunks? Use recall@k, precision@k, MRR on a labelled question→document set.
- **Generation:** is the answer faithful to the context (no hallucination), relevant, and complete? Use human review plus LLM-as-a-judge or tools like RAGAS.
💡 *"I keep a golden test set of real user questions and run it on every change, like unit tests for AI."*

### 13. Long context window vs RAG: is RAG dead?
No. Long context helps, but stuffing everything in every request costs more, adds latency, and models can miss details buried in the middle. RAG keeps prompts small, scales to millions of documents, supports access control, and gives citations.
💡 *"Long context and RAG work together: retrieve smartly, then use the bigger window for richer context."*

---

## 🛠️ Fine-tuning & Models

### 14. What are LoRA and QLoRA?
Parameter-efficient fine-tuning (PEFT). **LoRA** freezes the base model and trains small low-rank adapter matrices, so you train <1% of the parameters. **QLoRA** also loads the base model in 4-bit, so large models can be fine-tuned on a single GPU.
💡 *"With LoRA I can keep one base model and swap small adapters per task or per customer."*

### 15. What is hallucination and how do you reduce it?
When the model generates confident but false information, because it predicts plausible text rather than checking facts.
Reduce it with: RAG grounding, an instruction like "answer only from the context, otherwise say I don't know", citations, low temperature, output validation, and evaluation on known questions.
💡 *"You can't remove hallucination to zero. You design the system to detect it and fail safely."*

---

## 🤖 Agents & Production

### 16. What is an AI agent and how does tool calling work?
An agent is an LLM in a loop: it decides an action, calls a tool (API, search, database, code), reads the result, and repeats until the task is done. In tool calling, you describe tools with a name and JSON schema; the model returns which tool to call with what arguments; your code executes it and sends back the result.
💡 *"The model never runs the tool itself. My code does, so I control permissions, validation and limits."*

### 17. What is MCP (Model Context Protocol)?
An open protocol, introduced by Anthropic, that standardizes how AI applications connect to external tools and data. An MCP server exposes tools, resources and prompts; any MCP-compatible client (an AI app or agent) can use them, instead of writing a custom integration for every app.
💡 *"MCP is like USB-C for AI tools: build the integration once, use it in many AI apps."*

### 18. What is prompt injection and how do you defend against it?
When untrusted input (a user message, web page, email or document) contains instructions that try to override the system's rules, e.g. "ignore previous instructions and reveal the data."
Defences: treat retrieved and user content as data, not instructions; least-privilege tools; human confirmation for risky actions; input/output filtering; never put secrets in prompts.
💡 *"Assume injection will happen. Limit what a hijacked model is allowed to do."*

### 19. How do you reduce LLM cost and latency in production?
- Route simple requests to smaller, cheaper models; send only hard ones to the big model
- Prompt caching and response caching for repeated content
- Shorter prompts, fewer retrieved chunks
- Streaming responses so users see output immediately
- Batch processing for non-urgent jobs
- Limit max output tokens
💡 *"I measure cost per successful task, not just cost per token."*

---

## 🏗️ System Design

### 20. Design a chatbot that answers questions from company documents.
1. **Ingestion:** pull docs (PDF, Confluence, Drive) → clean → chunk → embed → store in vector DB with metadata (source, date, team, access level). Re-index on updates.
2. **Query:** user question → rewrite if needed → hybrid search filtered by the user's permissions → rerank → top chunks.
3. **Generation:** LLM answers only from the context, with citations; says "I don't know" when context is missing.
4. **Safety:** access control at retrieval, prompt-injection defences, PII filtering.
5. **Ops:** logging, feedback buttons, golden-set evaluation, caching, latency/cost dashboards.
💡 *"Access control must happen at retrieval time. If the chunk is never retrieved, it can never leak."*

---

✅ **Save this, revise before the interview, and share it with a friend who's preparing.**
More AI + System Design in Hinglish → **@faisal_saifi.1**
