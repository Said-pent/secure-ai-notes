# Securing AI Systems — TryAssist Architecture

Status: in progress (started 2026-12-16)
Source: TryHackMe, AI Security path

## Key idea

TryAssist is a fictional AI code-review assistant used as a case study.
The pattern generalises to any LLM system: chatbot, RAG assistant, agent with tools.
Learn the pattern, not the name.

## The 9 components

| Component | Job | Main risk |
|---|---|---|
| User Interface | Chat widget | Malicious prompt enters here |
| API Gateway | Auth, rate limiting, routing | Flooding / cost abuse |
| Orchestration Layer | Conversation state, coordination | History/session leak |
| Prompt Construction | System prompt + user query + retrieved docs | Trusted instructions mixed with untrusted text |
| LLM | Generates responses | Follows malicious instructions, hallucinates |
| Tool Layer | DB queries, doc search, CI/CD checks | Excessive agency (too much power) |
| Output Processing | Formatting, content filtering | Unfiltered output attacks downstream systems |
| Logging & Monitoring | Conversation storage, audit trail | Secrets pasted in chat stay in logs |
| Vector Store | Embedded docs for RAG retrieval | Poisoned / unauthorised documents retrieved |

## The 5 trust boundaries

A trust boundary is where data moves from one security context to another.
Every crossing is a possible attack surface.

| Boundary | What crosses |
|---|---|
| User-to-system | Untrusted natural language enters |
| System-to-LLM | Full prompt: system instructions + user input + context |
| LLM-to-tools | Model output triggers DB/API/file actions |
| System-to-external-data | Retrieved documents enter the prompt |
| System-to-user | Generated response returns to the user |

## Data flow (one request)

Developer → UI → API Gateway → Orchestration → Prompt Construction
(+ Vector Store) → LLM → Tool Layer → LLM → Output Processing → Developer
Logging records the whole exchange.

## Scope of this room

Architecture level only: how the system is built and connected.
Prompt injection, supply chain, and data poisoning are covered in later modules.

## My questions / to verify

- [ ] Finish the room's practical audit of TryAssist (tools, permissions, autonomy)
