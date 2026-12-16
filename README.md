# Secure AI — Learning Notes

My journey learning how to **secure AI systems**: AI as the target to protect,
not AI as a tool for security work.

Focus: LLM application security — prompt injection, jailbreaking, RAG security,
AI supply chain, data poisoning, and agentic AI security.
Frameworks: OWASP LLM Top 10 (2025), MITRE ATLAS, NIST AI RMF.

> Rules for this repo: original notes in my own words only. No flags, no exact
> lab payloads, no copied course content, no credentials or secrets.

## Roadmap (TryHackMe — AI Security path, filtered)

### Secure AI Systems
- [ ] Securing AI Systems *(in progress)*
- [ ] Prompt Engineering
- [ ] LLM Security
- [ ] AI Threat Modelling
- [ ] AI System Reconnaissance
- [ ] Lab: AI Threat Modelling Assessment

### Prompt Security
- [ ] Prompt Injection
- [ ] Jailbreaking
- [ ] Prompt Defence
- [ ] Lab: LLMborghini
- [ ] Lab: White Rabbit

### AI Supply Chain Security
- [ ] Understanding AI Supply Chains
- [ ] Supply Chain Attack Vectors
- [ ] Securing the AI Supply Chain
- [ ] Lab: Payload
- [ ] Lab: Checkpoint

### Data Poisoning / RAG Security
- [ ] RAG Security Fundamentals
- [ ] Data Poisoning in RAG Systems
- [ ] Sensitive Information Disclosure
- [ ] Lab: UnIndexed
- [ ] Lab: Lockdown

### Next level
- [ ] Agentic AI Security Path (OWASP Agentic Top 10)

## Structure

| Folder | Content |
|---|---|
| `notes/` | One note per room: mechanism, attack, defence |
| `labs/` | Lab writeups — approach and lessons, flags/payloads redacted |
| `cheat-sheets/` | OWASP LLM Top 10, MITRE ATLAS, secure design checklist |
| `glossary/` | Terms explained simply |
| `templates/` | Note and lab templates |

## Note format

Every note answers four questions:
1. What is the mechanism? (how it works)
2. How is it attacked?
3. How is it defended?
4. What did I test myself?
