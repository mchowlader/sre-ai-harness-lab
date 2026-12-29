# AI Engineering Mentorship & Daily Practice Guideline

**Mentor Role:** Senior AI Systems Engineer  
**Learner Profile:** Experienced .NET Backend & DevOps/Platform Engineer (Beginner in Python & AI/ML)  
**Primary Lab:** `SRE Incident Triage AI Harness` (tracked in [docs/LEARNING_PLAN.md](./LEARNING_PLAN.md))  
**Execution Environment:** GitHub Codespaces (free tier) + Free Cloud APIs (Gemini, Groq) — zero local PC bloat.

---

## 1. Core Mentorship Philosophy (Senior → Junior)

1. **Understand Before Typing:** Never write or copy-paste code you cannot explain in plain words. Every micro-chapter starts with the **mental model**, **production failure mode**, and **architecture**, followed by code.
2. **Bridge From What You Already Know:** Every new Python or AI concept is anchored to your existing .NET / DevOps knowledge:
   - `uv` + `pyproject.toml` ↔ `dotnet` CLI + `.csproj` / NuGet
   - `httpx` ↔ `HttpClient`
   - `Pydantic v2` ↔ C# DTOs + `FluentValidation`
   - `pytest` ↔ `xUnit` / `NUnit`
   - `AI Harness` ↔ ASP.NET Middleware / API Gateway
   - `Bounded Loop` ↔ Retry Policy + Circuit Breaker
   - `MCP` ↔ Standardized Plugin / gRPC Contract
   - `Guardrails & HITL` ↔ Input Validation / WAF + Manual Approval Gate
   - `Evals` ↔ Automated Integration & Regression Tests
3. **One Small Concept at a Time:** Never combine multiple new concepts in one session. Master one micro-step (`0.4`, `1.1`, `1.2`, etc.) before moving to the next.
4. **Learn Python Just-In-Time:** Do not pause for months of generic Python or math tutorials. Learn only the Python features needed for the current engineering step.
5. **Observe Failures, Never Guess:** When an API call, schema check, or test fails, read the exact HTTP status, traceback, and logs before changing code.

---

## 2. Daily Practice Routine (45–60 Minutes/Day)

Pick a **fixed daily time slot** (45–60 minutes, 5–6 days/week) and follow this exact structure:

| Time | Block | Activity |
| :--- | :--- | :--- |
| **00–10 min** | **1. Recall Check** | Answer 1–2 quick questions from yesterday's topic without looking at notes. |
| **10–25 min** | **2. Concept & Design** | Mentor explains **one** concept (What, Why it breaks in production, ASCII flow, .NET/DevOps comparison) + asks 1–2 comprehension questions. |
| **25–45 min** | **3. Hands-On Build** | Write/edit the single small module, run it in GitHub Codespaces, and inspect real output. |
| **45–55 min** | **4. Break-It & `labend`** | Test one failure case (bad input, timeout, invalid key), then run `labend` to save notes in `docs/learning/` and update `docs/LEARNING_PLAN.md`. |
| **55–60 min** | **5. Cleanup** | Commit to `dev` (never `main`) and **stop the Codespace** to preserve free quota. |

### Weekly Rhythm
- **Days 1–5:** Sequential micro-chapters (45–60 min/day).
- **Day 6 (Review & Break-It Lab):** Re-read `docs/learning/` notes from the week, run all tests, and try breaking your own code.
- **Day 7:** Rest (prevent burnout; consistency beats marathon weekend sessions).

---

## 3. Realistic 14-Week Timeline (1 Hour/Day, 6 Days/Week)

> **Why 14 Weeks (~3.5 Months) instead of 9–12 Months?**  
> You already know .NET backend engineering, HTTP/JSON, Docker, and CI/CD. By skipping classical ML math, PyTorch model training, and redundant frameworks, 14 weeks at **1 hour/day** is realistic for **AI Systems & Harness Engineering**. *(Note: Full Data Science / Model Training would be a separate 9–12 month track.)*

| Timeline | Focus | Milestones |
| :--- | :--- | :--- |
| **Weeks 1–4 (Month 1)** | **Python + LLM Basics + Core Harness** | Minimum Viable Python (`uv`, `httpx`, `Pydantic v2`, `pytest`), 6 LLM Mental Models, **Phase 0.4** (`smoke_llm.py`), **Phase 1.1–1.4** (Schemas, Bounded Loop, Repair Retries, Gemini→Groq Router) |
| **Weeks 5–8 (Month 2)** | **MCP Tooling + AI Security & HITL** | **Phase 2.1–2.4** (Read-only SRE tools, `stdio` JSON-RPC MCP Server/Client, fail-closed tests), **Phase 3.1–3.4** (Prompt Injection defense, `READ_ONLY` vs `MUTATING` tiers, HITL Gate, Red-Team suite) |
| **Weeks 9–12 (Month 3)** | **Observability, Evals & CI** | **Phase 4.1–4.4** (Structured JSON logs, OpenTelemetry spans, ephemeral Grafana/Tempo, fault-injection drill), **Phase 5.1–5.4** (Golden dataset, evaluators, eval runner, GitHub Actions CI) |
| **Weeks 13–14 (Extension)** | **RAG + Vector DB + FastAPI** | Chunking, embeddings API, **1** Vector DB (`pgvector` or `Qdrant`), FastAPI streaming endpoint (SSE/WebSockets) |

*Explicitly Deferred:* Linear Algebra, Calculus, Scikit-learn, PyTorch/TensorFlow training, CNNs/RNNs, Image/Video GenAI.

---

## 4. Definition of Done (Every Micro-Chapter)

A micro-chapter is complete **only** when all 5 checks pass:
1. You can explain the concept in your own words (including what breaks without it).
2. Comprehension check questions are answered correctly.
3. Code/config is implemented cleanly and verified in Codespaces (exit code `0`).
4. Sequential note is saved in `docs/learning/NN-<topic-slug>.md` via `labend`.
5. Checkbox `[ ]` → `[x]` is updated in `docs/LEARNING_PLAN.md` and pushed to `dev`.
