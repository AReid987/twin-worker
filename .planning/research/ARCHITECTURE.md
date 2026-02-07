# Architecture Patterns

**Domain:** Autonomous Agent for Online Surveys
**Researched:** 2024-05-22

## Recommended Architecture

The recommended architecture for the TwinWorker project follows a layered, modular design, clearly separating concerns between the "Agent Body" (browser interaction and stealth) and the "Agent Mind" (decision-making, persona management, and memory). This separation is crucial for robustness, testability, and future scalability.

```mermaid
graph TD
    User --> Orchestrator(Orchestrator/Scheduler);
    Orchestrator -- Task Queue --> AgentInstance(Agent Instance N);

    subgraph Agent Instance N
        BrowserAutomation(Browser Automation Layer);
        StealthModule(Stealth & Fingerprint Module);
        InteractionEngine(Human-like Interaction Engine);
        BrowserAutomation -- Controls --> TargetWebPage(Target Survey Web Page);
        StealthModule -- Modifies --> BrowserAutomation;
        InteractionEngine -- Generates Events --> BrowserAutomation;

        AgentMind(Agent Mind Layer);
        PersonaManager(Persona Manager);
        MemorySystem(Memory System);
        LLMAdapter(LLM Adapter);
        DecisionEngine(Decision Engine);
        
        BrowserAutomation -- Page State --> DecisionEngine;
        DecisionEngine -- Actions --> InteractionEngine;
        DecisionEngine -- Queries/Updates --> PersonaManager;
        PersonaManager -- Stores/Retrieves --> MemorySystem;
        DecisionEngine -- Queries --> LLMAdapter;
        LLMAdapter -- API Call --> ExternalLLM(External LLM Service);
        
        MemorySystem -- Stores/Retrieves --> LocalDB(Local Persona/Answer DB);
        StealthModule -- API Call --> ProxyService(External Proxy Service);
        StealthModule -- API Call --> CaptchaService(External CAPTCHA Service);
    end
```

### Component Boundaries

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| **Orchestrator/Scheduler** | Manages a pool of agent instances; assigns tasks (e.g., "start a survey"); monitors agent health. | Agent Instances |
| **Agent Instance** | An isolated environment running a single agent persona. Contains the Browser Automation Layer and Agent Mind Layer. | Orchestrator |
| **Browser Automation Layer** | Directly interacts with the browser (Playwright); navigates pages, extracts content, handles events. | Stealth Module, Interaction Engine, Decision Engine, Target Survey Web Page |
| **Stealth & Fingerprint Module** | Modifies browser properties and network requests to evade bot detection; manages proxy usage. | Browser Automation Layer, Proxy Service, CAPTCHA Service |
| **Human-like Interaction Engine** | Translates high-level actions (e.g., "click button") into human-like browser events (e.g., curved mouse path, variable typing speed). | Browser Automation Layer, Decision Engine |
| **Agent Mind Layer** | The intelligent core of the agent; decides actions, manages persona, and processes information. | Browser Automation Layer (via Decision Engine), Persona Manager, Memory System, LLM Adapter |
| **Persona Manager** | Maintains the agent's identity (demographics, interests); ensures consistent answers. | Memory System, Decision Engine |
| **Memory System** | Persistent storage for persona data, survey answers, interaction history, and potentially LLM caches. | Persona Manager, Decision Engine, Local Persona/Answer DB |
| **LLM Adapter** | Handles communication with external Large Language Models (e.g., Anthropic, OpenAI); formats prompts, parses responses. | Decision Engine, External LLM Service |
| **Decision Engine** | The central brain; receives page state, queries memory/LLM, determines the next action. | Browser Automation Layer, Persona Manager, Memory System, LLM Adapter |
| **Local Persona/Answer DB (SQLite)** | Stores persistent data for a single agent instance. | Memory System |
| **External Proxy Service** | Provides rotating residential IP addresses. | Stealth Module |
| **External CAPTCHA Service** | Solves CAPTCHAs when necessary. | Stealth Module |
| **External LLM Service** | Provides general intelligence and language understanding. | LLM Adapter |

### Data Flow

1.  **Orchestrator** sends a task to an **Agent Instance** (e.g., "start survey on X platform").
2.  **Agent Instance** initializes its **Browser Automation Layer**, configured by the **Stealth & Fingerprint Module** (using **Proxy Service**).
3.  **Browser Automation Layer** loads the **Target Survey Web Page**.
4.  The current **Page State** (DOM, visible elements) is passed to the **Decision Engine** in the **Agent Mind Layer**.
5.  **Decision Engine** queries the **Persona Manager** and **Memory System** for relevant context and previous answers.
6.  For complex comprehension, **Decision Engine** uses the **LLM Adapter** to query an **External LLM Service**.
7.  Based on all information, **Decision Engine** determines the next action (e.g., "click X", "type Y").
8.  This action is passed to the **Human-like Interaction Engine**, which generates realistic browser events.
9.  **Browser Automation Layer** executes these events on the **Target Survey Web Page**.
10. If a CAPTCHA is encountered, the **Stealth Module** uses the **CAPTCHA Service** to solve it.
11. The loop continues until the survey is completed or an error occurs. **Memory System** is updated with new answers and interactions.

## Patterns to Follow

### Pattern 1: Hexagonal Architecture (Ports and Adapters)
**What:** Decouples the core application logic (Agent Mind) from external concerns (browser, LLM APIs, databases). The core defines "ports" (interfaces) and "adapters" implement these ports for specific technologies.
**When:** Throughout the entire system. Particularly useful for swapping out browser automation libraries, LLM providers, or memory storage solutions without affecting the core decision-making logic.
**Example:**
```typescript
// Core Agent Mind (Port)
interface IBrowserPort {
  navigateTo(url: string): Promise<void>;
  click(selector: string): Promise<void>;
  type(selector: string, text: string): Promise<void>;
  getPageContent(): Promise<string>;
}

// Playwright Adapter (implements Port)
class PlaywrightBrowserAdapter implements IBrowserPort {
  constructor(private page: Page) {}
  async navigateTo(url: string) { await this.page.goto(url); }
  async click(selector: string) { await this.page.click(selector); }
  // ... other implementations
}
```

### Pattern 2: State Machine for Survey Flow
**What:** Models the survey completion process as a series of well-defined states (e.g., `SCREENING_QUESTIONS`, `CORE_SURVEY`, `DEMOGRAPHIC_QUESTIONS`, `COMPLETE`, `ERROR`). Transitions between states are triggered by specific events or conditions.
**When:** Within the `DecisionEngine` to manage the overall flow of a single survey.
**Example:**
```typescript
enum SurveyState {
  START,
  SCREENING,
  IN_PROGRESS,
  DEMOGRAPHICS,
  COMPLETE,
  ABANDONED,
  ERROR
}

// State transition logic within DecisionEngine
// if (currentState === SurveyState.SCREENING && page.isScreenedOut()) {
//   transitionTo(SurveyState.ABANDONED);
// } else if (currentState === SurveyState.SCREENING && page.allScreeningAnswered()) {
//   transitionTo(SurveyState.IN_PROGRESS);
// }
```

## Anti-Patterns to Avoid

### Anti-Pattern 1: Monolithic Browser Automation Script
**What:** A single, long script that hardcodes all browser interactions, LLM calls, and decision logic in a linear fashion.
**Why bad:** Extremely brittle to UI changes. Difficult to test, debug, and impossible to reuse components. Leads to rapid technical debt. Violates separation of concerns.
**Instead:** Implement Hexagonal Architecture. Separate browser interactions, stealth, LLM interaction, and decision logic into distinct, modular components. Use a state machine to orchestrate the flow.

### Anti-Pattern 2: Global State Management (without clear boundaries)
**What:** Using global variables or deeply nested, untyped objects to manage the agent's current state, persona, and memory.
**Why bad:** Leads to "spaghetti code," difficult-to-trace bugs, and makes it hard to scale to multiple agent instances. Promotes "Persona Drift."
**Instead:** Use a well-defined `MemorySystem` component with clear interfaces for reading and writing data. Encapsulate `PersonaManager` logic. Utilize TypeScript interfaces and classes to define state structures.

## Scalability Considerations

| Concern | At 100 users (agents) | At 10K users (agents) | At 1M users (agents) |
|---------|-----------------------|-----------------------|----------------------|
| **Browser Instances** | Each agent instance runs its own Playwright browser. Requires robust orchestration. | Significant compute resource needs. Distributed cloud infrastructure (e.g., Kubernetes) for managing containers. | Highly distributed, potentially using serverless functions or specialized browser-as-a-service solutions. |
| **Memory System** | Local SQLite for each agent. Simple JSON files for persona. | Centralized database (PostgreSQL, MongoDB) for all personas and answers. Vector DB for LLM memory/context. | Highly optimized distributed database solutions, potentially sharded across regions. |
| **LLM API Calls** | Direct calls from each agent instance. | Centralized LLM proxy for rate limiting, caching, and cost management. | Dedicated LLM inference infrastructure or highly negotiated enterprise-level API contracts. |
| **Proxy Management** | Simple proxy rotation per agent. | Advanced proxy management solution (e.g., Proxy Manager API) for dynamic allocation, health checks, and fraud detection. | Highly sophisticated, self-healing, global proxy network. |
| **Orchestration** | Simple local scheduler (e.g., BullMQ). | Cloud-native scheduler (e.g., AWS Step Functions, Argo Workflows). | Highly resilient and fault-tolerant global orchestration system. |

## Sources
- Principles of software architecture (e.g., Clean Architecture, Domain-Driven Design).
- Best practices for building distributed systems and microservices.
- Experience with browser automation projects and their scaling challenges.