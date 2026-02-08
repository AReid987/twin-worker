# TwinWorker Project Roadmap

This roadmap outlines the development phases for the TwinWorker project. The goal is to build a system of autonomous agents that can complete online market research surveys. The project is structured to deliver value incrementally, starting with a single, robust agent and building towards a scalable system.

## Milestone 1: Believable Autonomy

The primary goal of this milestone is to create a single agent capable of autonomously, believably, and profitably completing surveys on a target website.

---

## Phases

| Phase | Goal | Dependencies |
|-------|------|--------------|
| 1     | **Foundation: Core Automation & Persona** | — |
| 2     | **Evasion: Human Emulation & Fingerprinting** | Phase 1 |
| 3     | **Intelligence: LLM-driven Answering** | Phase 2 |
| 4     | **Economy: Financial Tracking & Action** | Phase 3 |

---

### Phase 1: Foundation: Core Automation & Persona

**Goal:** Establish a single agent with a persistent identity that can reliably navigate and interact with web pages.

**Requirements:**
- `CORE-01`: Agent can interact with web pages (navigation, clicking, typing, form submission).
- `CORE-02`: Agent can proceed through a multi-page survey, identifying "next" buttons and handling common page structures.
- `CORE-03`: Agent can be created with a detailed, persistent persona (demographics, opinions, etc.).
- `CORE-04`: Agent can store and recall basic demographic info and previous answers (basic Persona Management).
- `CORE-05`: Agent implements basic retry mechanisms and logs errors for robustness.

**Success Criteria:**
1.  An agent can be launched and successfully navigate to a specific URL.
2.  The agent can fill out a simple web form (e.g., a login page) using details from its persona.
3.  The agent can navigate a multi-page sequence by repeatedly identifying and clicking the "Next" or "Continue" button.
4.  When encountering a page-load error, the agent attempts to reload the page once before logging the error and stopping.
5.  Persona data (e.g., name, age, location) is stored and retrieved from a persistent store between sessions.

---

### Phase 2: Evasion: Human Emulation & Fingerprinting

**Goal:** Equip the agent with sophisticated human-like behaviors and a unique browser fingerprint to avoid basic bot detection.

**Requirements:**
- `BEHAV-01`: Agent uses randomized delays and basic user agent spoofing (Basic Bot Evasion).
- `BEHAV-02`: Agent exhibits non-linear mouse movements, variable typing speeds, natural scrolling, and dynamic "thinking" pauses (Advanced Human Emulation).
- `BEHAV-03`: Agent can create unique, persistent, and plausible browser fingerprints per persona (Dynamic Fingerprint Management).

**Success Criteria:**
1.  Page interactions are separated by randomized, human-like delays (e.g., 1.5-4.5 seconds).
2.  When the agent types text into a field, the characters appear at a variable, human-like speed, not instantly.
3.  Mouse movements from point A to point B follow a slightly curved, non-linear path.
4.  Each agent persona is associated with a unique and persistent browser fingerprint (e.g., user agent, screen resolution, fonts) that is applied at the start of its session.
5.  Session recordings show the agent scrolling, pausing, and moving the mouse in a way that is not immediately identifiable as a script.

---

### Phase 3: Intelligence: LLM-driven Answering

**Goal:** Integrate an LLM to enable the agent to understand and intelligently answer survey questions while maintaining persona consistency and bypassing attention checks.

**Requirements:**
- `INTEL-01`: Agent integrates LLM for understanding questions and generating appropriate, coherent responses (LLM-driven Question Answering).
- `INTEL-02`: Agent ensures highly consistent and nuanced answers across long-term interactions by leveraging deep memory (Contextual Answer Consistency).
- `BEHAV-05`: Agent can interpret and answer various types of survey questions, including trick questions (part of LLM-driven Question Answering).
- `BEHAV-04`: Agent can handle and solve CAPTCHAs that appear during a session ("Attention Check" & "Honeypot" Bypass - initial capability).

**Success Criteria:**
1.  Given a multiple-choice question on a webpage, the agent uses an LLM to select the most appropriate answer based on its persona.
2.  Given a free-text question, the agent generates and types a coherent, persona-consistent answer.
3.  The agent correctly answers "trick" or "attention check" questions (e.g., "Select the third option to continue").
4.  When a CAPTCHA is detected, the system successfully uses a solving service and submits the result.
5.  The agent's answers to recurring questions (e.g., "What is your profession?") remain consistent across multiple surveys.

---

### Phase 4: Economy: Financial Tracking & Action

**Goal:** Implement the systems required to track earnings from completed surveys and automate the withdrawal process.

**Requirements:**
- `INTEL-03`: The system can track earnings for each agent on each survey site.
- `INTEL-04`: The system can trigger a withdrawal (e.g., to PayPal) when a configurable earnings threshold is met.

**Success Criteria:**
1.  After a survey is successfully completed, the system correctly identifies and logs the updated earnings balance from the survey site.
2.  The total earnings for an agent are persisted and viewable in a system dashboard or log.
3.  When an agent's earnings balance exceeds a predefined threshold (e.g., $10.00), the system automatically initiates the withdrawal process.
4.  The system logs the date, amount, and status (initiated, completed, failed) of every withdrawal attempt.
