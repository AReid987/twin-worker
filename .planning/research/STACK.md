# Technology Stack

**Project:** TwinWorker
**Researched:** 2024-05-22

## Recommended Stack

### Core Framework
| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Node.js | LTS (20.x) | Runtime Environment | The JavaScript/TypeScript ecosystem is mature for browser automation with extensive community support. |
| Playwright | Latest | Browser Automation | While similar to Puppeteer, Playwright's API is often considered more modern and robust, with better support for features like auto-waits, tracing, and cross-browser testing. Its first-party support from Microsoft ensures continued development. |
| TypeScript | Latest | Language | Provides type safety, which is invaluable for a complex project involving multiple moving parts like agent state, memory, and API integrations. It will reduce runtime errors and improve developer experience. |

### Stealth & Anonymity
| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| `playwright-extra` | Latest | Stealth Framework | An equivalent to the popular `puppeteer-extra`, this library allows for the easy integration of stealth plugins to help evade bot detection. |
| `playwright-extra-plugin-stealth` | Latest | Detection Evasion | The essential plugin for `playwright-extra`. It automatically applies a multitude of patches to the browser environment to hide automation markers, such as `navigator.webdriver`. |
| Residential Proxy Service | N/A | IP Anonymity & Rotation | A pool of rotating residential IPs is non-negotiable for avoiding IP-based banning and appearing as a legitimate home user. The choice of provider (e.g., Bright Data, Oxylabs) will depend on cost and performance requirements. |

### Agent "Mind" & Memory
| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Anthropic/OpenAI API | N/A | Question Comprehension | A powerful LLM is required for the complex task of understanding and answering novel survey questions. The choice between them will depend on cost, speed, and quality trade-offs discovered during development. |
| SQLite | Latest | Persona & Memory DB | For the initial phases, a simple, file-based database like SQLite is sufficient and ideal. It requires zero setup and can be easily bundled with the agent. It will store the agent's core persona and answer history. For multi-agent orchestration, this could be upgraded to a centralized database. |

### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| 2Captcha / Anti-Captcha | API | CAPTCHA Solving | When the agent encounters a CAPTCHA that it cannot bypass. The choice of service depends on a cost/benefit analysis of their success rate for different CAPTCHA types. |
| Zod | Latest | Schema Validation | For validating the structure of persona files, API responses, and memory entries. Ensures data integrity throughout the system. |

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Browser Automation | Playwright | Puppeteer | Playwright generally has a slightly more developer-friendly API and better built-in capabilities. While Puppeteer is also excellent and has a larger community, Playwright's trajectory is very strong. The choice is not critical, but Playwright has a minor edge. |
| Language | TypeScript | JavaScript | The complexity of managing agent state and interacting with multiple external APIs makes JavaScript's lack of type safety a significant liability. The risk of runtime errors is too high. |
| Persona Database | SQLite | PostgreSQL/MongoDB | A full-fledged client-server database is overkill for the initial, single-agent implementation. It adds unnecessary infrastructure overhead. SQLite provides all the necessary functionality in a simple file. |

## Installation

```bash
# Core Dependencies
npm install playwright playwright-extra playwright-extra-plugin-stealth zod

# Dev Dependencies
npm install -D typescript @types/node

# Initialize TypeScript
npx tsc --init
```

## Sources
- Research on `puppeteer-extra` and its Playwright equivalents.
- General best practices for building robust, maintainable Node.js applications.
- Project constraints emphasizing a "hackable" and open-source-first approach.
