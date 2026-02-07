# Feature Landscape

**Domain:** Autonomous Agent for Online Surveys
**Researched:** 2024-05-22

## Table Stakes

Features users expect. Missing = product feels incomplete. These are non-negotiable for any functional autonomous survey agent.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Core Browser Automation** | Agent must interact with web pages. | Low-Med | Basic navigation, clicking, typing, form submission. |
| **Basic Bot Evasion** | Essential for survival on survey platforms. | Med | Initial implementation of randomized delays, basic user agent spoofing. |
| **Survey Navigation** | Agent must proceed through a multi-page survey. | Med | Identifying "next" buttons, handling common page structures. |
| **Question Answering (LLM-driven)** | The core function: providing coherent answers. | High | Integrating LLM for understanding questions and generating appropriate responses. |
| **Persona Management** | To maintain consistency across surveys. | Med | Storing and recalling basic demographic info and previous answers. |
| **Error Handling & Recovery** | Robustness against unexpected pop-ups, network issues, etc. | Med | Basic retry mechanisms, logging of errors. |

## Differentiators

Features that set product apart. Not expected, but valued. These move the agent beyond mere survival to "believable autonomy" and higher earnings.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Advanced Human Emulation** | Significantly reduces bot detection risk; increases account longevity. | High | Non-linear mouse movements, variable typing speeds, natural scrolling, dynamic "thinking" pauses. |
| **Dynamic Fingerprint Management** | Allows for creation of unique, persistent, and plausible browser fingerprints for each agent persona. | High | Spoofing WebGL, Canvas, fonts, timezone, screen resolution, etc. for each persona. |
| **Intelligent Proxy Rotation** | Optimizes proxy usage, minimizes cost, and enhances stealth. | Med-High | Smart selection of proxies based on location, survey platform, and historical performance. |
| **Contextual Answer Consistency (Deep Memory)** | Ensures highly consistent and nuanced answers, even for open-ended questions, across long-term interactions. | High | Advanced memory system beyond simple key-value stores, potentially using vector databases or sophisticated summarization. |
| **LLM Cost Optimization** | Maximizes profit margins by reducing expensive LLM calls. | High | Caching, using smaller SLMs for simpler tasks, intelligent prompt engineering, selective LLM use. |
| **Survey Filtering & Prioritization** | Focuses agent effort on high-paying, high-success-rate surveys. | High | Analyzing survey characteristics, estimated time vs. reward, historical success. |
| **"Attention Check" & "Honeypot" Bypass** | Allows the agent to pass common human-verification steps. | High | LLM-based comprehension of attention checks, pattern recognition for hidden elements. |
| **Scalable Multi-Agent Orchestration** | Enables running many agents efficiently. | High | Centralized control, monitoring, and resource management for multiple distributed agents. |

## Anti-Features

Features to explicitly NOT build. Common mistakes in this domain. These are features that seem appealing but actively undermine the project's goals.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Maximum Speed Automation** | Guarantees instant bot detection and account banning. | Implement human-like, randomized delays and realistic interaction patterns. |
| **"One-Size-Fits-All" Fingerprint** | Leads to easy correlation and mass banning of all agents if one is detected. | Develop a unique and persistent environmental fingerprint for each agent persona. |
| **Always Use GPT-4 for Every Decision** | Unnecessarily high operational costs, making the project economically unviable. | Use cost-aware LLM selection: smaller, cheaper SLMs for simple tasks; larger LLMs for complex comprehension. |
| **Ignoring Survey Context/Screens** | Leads to inconsistent answers and rapid account suspension. | Implement robust persona management and contextual memory to ensure consistent responses. |
| **Directly "Scraping" Survey Content** | Often against ToS, easily detected by behavioral analysis, and brittle due to UI changes. | Rely on robust browser automation (Playwright/Puppeteer) to interact with the page as a human would. |

## Feature Dependencies

```mermaid
graph TD
    A[Core Browser Automation] --> B(Basic Bot Evasion);
    A --> C(Survey Navigation);
    B --> D(Advanced Human Emulation);
    B --> E(Dynamic Fingerprint Management);
    C --> F(Question Answering LLM-driven);
    C --> G(Error Handling & Recovery);
    F --> H(Persona Management);
    F --> I(Contextual Answer Consistency);
    F --> J(LLM Cost Optimization);
    H --> I;
    E --> K(Intelligent Proxy Rotation);
    F & I & J & K --> L(Survey Filtering & Prioritization);
    F & I --> M("Attention Check" & "Honeypot" Bypass);
    L & M --> N(Scalable Multi-Agent Orchestration);
```

## MVP Recommendation

For MVP, prioritize:
1.  **Core Browser Automation:** Get the fundamental interactions working.
2.  **Basic Bot Evasion:** Implement the absolute minimum necessary to not be immediately flagged. This is Phase 1 (Survivalist Agent).
3.  **Persona Management:** A simple version to start building consistency.
4.  **Question Answering (LLM-driven):** The core intelligence.

Defer to post-MVP:
-   **Advanced Human Emulation, Dynamic Fingerprint Management, Intelligent Proxy Rotation:** These are crucial for long-term survival and scalability but can be refined after basic survival is achieved.
-   **Contextual Answer Consistency, LLM Cost Optimization, Survey Filtering & Prioritization, "Attention Check" & "Honeypot" Bypass, Scalable Multi-Agent Orchestration:** These are all significant differentiators that build on the core capabilities and optimize for profitability/scale.

## Sources
- Competitive analysis of existing browser automation projects and anti-detection techniques.
- Understanding of survey platform terms of service and common bot detection methods.
- General best practices for AI agent development.
