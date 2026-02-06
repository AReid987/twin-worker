# Project: TwinWorker

## 1. What This Is

TwinWorker is a system of autonomous agents designed to complete online market research surveys for financial compensation. These agents will operate with a high degree of human-like behavior to ensure reliability and avoid bot detection mechanisms.

## 2. Why We're Building It

The goal is to create a scalable system that can autonomously generate a small, consistent stream of income by completing paid online surveys. This involves solving complex challenges in human-like automation, natural language understanding, and maintaining long-term, consistent agent personas.

## 3. Core Value

The core value of TwinWorker is **believable autonomy**. The system's success hinges on its ability for agents to pass as human users, consistently and reliably, while navigating the complexities of online surveys and websites.

## 4. Constraints

- **Economic Viability:** The cost of running the agents (especially LLM inference) must be significantly lower than the revenue generated from the surveys. This necessitates the use of small, efficient models (SLMs).
- **Technology:** The system should be built on performant, hackable, and open-source technologies where possible.
- **Portability:** The memory and persona systems should be designed for portability.

## Requirements

### Validated

(None yet — this is a new project)

### Active (Hypotheses)

- [ ] An agent can be created with a detailed, persistent persona (demographics, opinions, etc.).
- [ ] An agent can control a web browser with human-like, non-deterministic actions (mouse, keyboard, scrolling).
- [ ] An agent can navigate a survey website, including logging in with an account tied to its persona.
- [ ] An agent can interpret and answer various types of survey questions, including trick questions.
- [ ] The system can handle and solve CAPTCHAs that appear during a session.
- [ ] The system can track earnings for each agent on each survey site.
- [ ] The system can trigger a withdrawal (e.g., to PayPal) when a configurable earnings threshold is met.

### Out of Scope (for Milestone 1)

- **Simultaneous multi-site operation:** The initial focus is on successfully operating on a single site.
- **Complex withdrawal strategies:** The initial withdrawal logic will be a simple threshold trigger.
- **Persona evolution:** Personas will be static for the first milestone.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Prioritize Small Language Models (SLMs) | To ensure the cost of operation is lower than the potential revenue from surveys. | — Pending |
| Focus on open-source browser automation | To allow for deep customization ("hackability") needed to achieve human-like behavior. | — Pending |
| Adopt a portable, efficient memory system | To manage agent state effectively and potentially run agents in different environments. | — Pending |

---
*Last updated: Thu Feb 5 14:31:01 2026 after initialization*
