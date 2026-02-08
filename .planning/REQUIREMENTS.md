# TwinWorker Requirements

## v1 Requirements

These are the features planned for the initial version, focusing on achieving survival and consistency for a single agent.

### CORE: Foundational Automation

- [ ] **CORE-01**: Agent can interact with web pages (navigation, clicking, typing, form submission).
- [ ] **CORE-02**: Agent can proceed through a multi-page survey, identifying "next" buttons and handling common page structures.
- [ ] **CORE-03**: Agent can be created with a detailed, persistent persona (demographics, opinions, etc.).
- [ ] **CORE-04**: Agent can store and recall basic demographic info and previous answers (basic Persona Management).
- [ ] **CORE-05**: Agent implements basic retry mechanisms and logs errors for robustness.

### BEHAVIOR: Human-like Interaction & Evasion

- [ ] **BEHAV-01**: Agent uses randomized delays and basic user agent spoofing (Basic Bot Evasion).
- [ ] **BEHAV-02**: Agent exhibits non-linear mouse movements, variable typing speeds, natural scrolling, and dynamic "thinking" pauses (Advanced Human Emulation).
- [ ] **BEHAV-03**: Agent can create unique, persistent, and plausible browser fingerprints per persona (Dynamic Fingerprint Management).
- [ ] **BEHAV-04**: Agent can handle and solve CAPTCHAs that appear during a session ("Attention Check" & "Honeypot" Bypass - initial capability).
- [ ] **BEHAV-05**: Agent can interpret and answer various types of survey questions, including trick questions (part of LLM-driven Question Answering).

### INTELLIGENCE: Question Answering & Consistency

- [ ] **INTEL-01**: Agent integrates LLM for understanding questions and generating appropriate, coherent responses (LLM-driven Question Answering).
- [ ] **INTEL-02**: Agent ensures highly consistent and nuanced answers across long-term interactions by leveraging deep memory (Contextual Answer Consistency).
- [ ] **INTEL-03**: The system can track earnings for each agent on each survey site.
- [ ] **INTEL-04**: The system can trigger a withdrawal (e.g., to PayPal) when a configurable earnings threshold is met.

---

## v2 Requirements (Deferred Differentiators)

These features are planned for subsequent versions, once v1 is stable and proven.

- [ ] **DIFF-01**: Intelligent Proxy Rotation: Optimizes proxy usage, minimizes cost, and enhances stealth.
- [ ] **DIFF-02**: LLM Cost Optimization: Maximizes profit margins by reducing expensive LLM calls.
- [ ] **DIFF-03**: Survey Filtering & Prioritization: Focuses agent effort on high-paying, high-success-rate surveys.
- [ ] **DIFF-04**: Scalable Multi-Agent Orchestration: Enables running many agents efficiently.

---

## Out of Scope

These items are explicitly excluded from the project scope for now, with reasoning.

- **Simultaneous multi-site operation (for v1):** Initial focus is on successfully operating on a single site to ensure core viability.
- **Complex withdrawal strategies (for v1):** Initial withdrawal logic will be a simple threshold trigger; advanced timing/optimization is deferred.
- **Persona evolution (for v1):** Personas will be static for the first milestone; dynamic evolution is a future enhancement.
- **Maximum Speed Automation:** Actively avoided; guarantees instant bot detection and account banning.
- **"One-Size-Fits-All" Fingerprint:** Actively avoided; leads to easy correlation and mass banning of all agents.
- **Always Use GPT-4 for Every Decision:** Actively avoided; leads to unnecessarily high operational costs.
- **Ignoring Survey Context/Screens:** Actively avoided; leads to inconsistent answers and rapid account suspension.
- **Directly "Scraping" Survey Content:** Actively avoided; often against ToS, easily detected, and brittle.

---

## Traceability

| Requirement ID | Phase | Status  |
|----------------|-------|---------|
| CORE-01        | 1     | Pending |
| CORE-02        | 1     | Pending |
| CORE-03        | 1     | Pending |
| CORE-04        | 1     | Pending |
| CORE-05        | 1     | Pending |
| BEHAV-01       | 2     | Pending |
| BEHAV-02       | 2     | Pending |
| BEHAV-03       | 2     | Pending |
| INTEL-01       | 3     | Pending |
| INTEL-02       | 3     | Pending |
| BEHAV-05       | 3     | Pending |
| BEHAV-04       | 3     | Pending |
| INTEL-03       | 4     | Pending |
| INTEL-04       | 4     | Pending |