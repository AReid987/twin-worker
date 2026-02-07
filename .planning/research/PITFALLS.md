# Domain Pitfalls

**Domain:** Autonomous Agent for Online Surveys
**Researched:** 2024-05-22

## Critical Pitfalls

Mistakes that cause project failure, account termination, and complete loss of investment.

### Pitfall 1: Naive Automation & Predictability

**What goes wrong:** The agent's interactions with the survey site are too fast, too perfect, and too consistent. It clicks buttons instantly, moves the mouse in perfectly straight lines, types at a constant robotic speed, and maintains the same interval between every action.

**Why it happens:** The default behavior of automation libraries (like Playwright/Puppeteer) is to execute commands as fast as possible. Emulating human "messiness" requires deliberate, additional effort that is often underestimated.

**Consequences:**
*   **Immediate Detection:** Behavioral analysis systems flag the agent as a bot within minutes.
*   **Account Banning:** The account associated with the agent is permanently banned, forfeiting any earnings.
*   **Wasted Effort:** All development time spent on the core survey-taking logic is wasted because the agent can't survive the entry-point.

**Prevention:**
*   **Human-like Delays:** Implement variable, randomized delays between all actions (e.g., `await page.waitForTimeout(1000 + Math.random() * 2000)`).
*   **Realistic Mouse Movement:** Use libraries or functions that generate bezier curves or noisy paths for mouse movements instead of direct `page.mouse.move()`. Avoid instant jumps.
*   **Natural Typing:** Simulate human typing by introducing variable delays between keystrokes.
*   **"Thinking Time":** Add longer, variable pauses on pages with lots of text to simulate a human reading and comprehending the content.
*   **Phase Mapping:** This must be addressed in **Phase 1 (Core Agent Framework)**. It is a foundational requirement for survival.

**Detection:**
*   **Warning Signs:** The agent completes surveys significantly faster than the estimated time. In testing, mouse movements on screen recordings are perfectly linear.
*   **Testing:** Run the agent against detection testbeds like `bot.sannysoft.com`. If any automation flags are detected, the prevention strategies are insufficient.

### Pitfall 2: Brittle Environmental Fingerprint

**What goes wrong:** The agent presents the same, easily identifiable browser and system fingerprint for every session and across all its "identities." It leaks automation-related properties (`navigator.webdriver`, headless chrome user-agent) and has an unrealistic or inconsistent set of technical attributes (e.g., a Linux font set on a Windows user-agent).

**Why it happens:** Failing to properly configure the browser automation tool and relying on default settings. Not using stealth plugins or rotating proxies.

**Consequences:**
*   **IP & Fingerprint Banning:** The platform bans not just the account, but the agent's IP address and browser fingerprint, making it impossible to create new accounts without significant changes.
*   **Mass Account Correlation:** If running multiple agents, the platform can link them all together via their shared fingerprint and ban them simultaneously.

**Prevention:**
*   **Use Stealth Plugins:** Integrate `puppeteer-extra-plugin-stealth` or `playwright-extra` from the start.
*   **Proxy Rotation:** Use a pool of high-quality residential proxies to avoid IP-based tracking and rate limiting.
*   **Fingerprint Management:** For each "persona" or agent identity, generate and persist a complete, consistent fingerprint (user agent, screen resolution, WebGL vendor, fonts, etc.).
*   **Disable Automation Flags:** Launch the browser with arguments that disable common automation indicators, like `--disable-blink-features=AutomationControlled`.
*   **Headful Mode:** Run in headful mode, as headless browsers have more easily detectable tells.
*   **Phase Mapping:** This is a **Phase 1 (Core Agent Framework)** requirement. Without it, no agent will survive long enough to complete a survey.

**Detection:**
*   **Warning Signs:** Multiple agent accounts are banned simultaneously.
*   **Testing:** Use fingerprinting checker websites. The agent's reported properties should look like a real user and be consistent with its persona's claimed OS/browser. Any "mismatch" (e.g., Chrome user agent but no `window.chrome` object) is a red flag.

## Moderate Pitfalls

Mistakes that cause significant data quality issues, account suspensions, and require major refactoring.

### Pitfall 1: Persona Drift & Inconsistency

**What goes wrong:** The agent's demographic and psychographic profile is not consistent across surveys or even within the same survey. It might claim to be 25 years old in one survey and 45 in another, or express interest in "hiking" and "video games" one day and "knitting" and "opera" the next.

**Why it happens:** Lack of a robust, persistent memory system for the agent's core identity. The LLM is prompted with the persona "from scratch" on each run, leading to stochastic variations and "drift" over time. The system doesn't store the answers to previously asked demographic questions.

**Consequences:**
*   **Data Invalidation:** The survey provider flags the user's data as low-quality and inconsistent, leading to non-payment.
*   **Account Suspension:** Repeatedly providing inconsistent data is a primary reason for account suspension, as it indicates fraud or a lack of seriousness.
*   **Loss of Trust:** The platform no longer trusts the "user" and may prevent them from accessing higher-paying surveys.

**Prevention:**
*   **Persistent Persona Database:** Create a structured, persistent storage (e.g., a simple database or JSON file) for each agent's core persona (age, gender, location, occupation, core interests).
*   **Answer Caching:** Store every answer the agent provides to a demographic or screening question.
*   **Memory Retrieval:** Before answering a question, query the memory system to see if a similar question has been answered before. If so, use the stored answer.
*   **LLM as a Fallback:** Only engage the LLM for novel or qualitative questions, and always provide the core persona as context.
*   **Phase Mapping:** This should be addressed in **Phase 2 (Memory & Persona System)**, after the core agent can reliably navigate a survey without being detected as a bot.

**Detection:**
*   **Warning Signs:** The agent is frequently screened out of surveys after answering basic demographic questions. Reviewing the agent's answer logs shows conflicting information over time.

### Pitfall 2: Economic Miscalculation

**What goes wrong:** The project focuses solely on the technical challenge of automation, ignoring the operational costs. The cost of solving CAPTCHAs, running proxies, and LLM API calls exceeds the financial reward from completing the surveys.

**Why it happens:** Underestimating the frequency and complexity of CAPTCHAs on survey sites. Choosing expensive LLMs for simple tasks. Not performing a cost-benefit analysis before scaling.

**Consequences:**
*   **Financial Loss:** The project becomes a money pit, costing more to operate than it earns.
*   **Unsustainable Scaling:** The economic model breaks down as more agents are deployed, leading to project cancellation.

**Prevention:**
*   **Cost-Aware Architecture:** Design the system to be economically viable. Use cheaper, faster models (or even non-LLM logic) for simple tasks like identifying a "Next" button.
*   **Budgeting:** Before scaling, calculate the "cost per survey" (avg. CAPTCHA cost + avg. proxy cost + avg. LLM tokens) and compare it to the "reward per survey".
*   **Selective CAPTCHA Solving:** Only solve CAPTCHAs when absolutely necessary. If a survey is low-paying and hits a CAPTCHA, it might be more profitable to abandon it.
*   **Optimize LLM Usage:** Use SLMs where possible. Employ prompt engineering techniques to reduce token count. Cache LLM responses for identical questions.
*   **Phase Mapping:** A preliminary analysis should be done in **Phase 1**, but a deeper economic validation must happen in **Phase 3 (Scaling & Optimization)** before deploying a large number of agents.

**Detection:**
*   **Warning Signs:** The monthly bill for third-party services (CAPTCHA solvers, proxy providers, OpenAI/Anthropic) is approaching or exceeding survey revenue.
*   **Monitoring:** Implement a dashboard that tracks costs and earnings per agent in near real-time.