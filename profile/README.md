# LLM-Based Project Blueprints with Automated CI/CD

A modular engineering suite for contract-first LLM development, deterministic logic verification, and pre-push repository hygiene.

[Browse the GitHub Project](https://github.com/orgs/ai-in-practice-linkedin-project/projects/1/views/1)

## Core Architecture

### 1. Project Blueprints & Orchestration
* **[ai-project-blueprint](https://github.com/ai-in-practice-linkedin-project/ai-project-blueprint)** — Contract-first Python blueprint for AI/LLM projects with automated CI gates.
* **[ai-chat-blueprint](https://github.com/ai-in-practice-linkedin-project/ai-chat-blueprint)** — Repository template for pure-text LLM projects with versioned deliverables.
* **[ai-delivery-orchestrator-blueprint](https://github.com/ai-in-practice-linkedin-project/ai-delivery-orchestrator-blueprint)** — Specification history and working instructions of the AI Delivery Orchestrator.

### 2. Logic Verification & Routing
* **[logic-auditor](https://github.com/ai-in-practice-linkedin-project/logic-auditor)** — Domain-free logic auditor agent checking AI responses for contradictions and ungrounded claims.
* **[logic-agent-router](https://github.com/ai-in-practice-linkedin-project/logic-agent-router)** — Code-based router passing messages between agents through a Logic Agent gate.

### 3. CI/CD & Repository Hygiene
* **[push-guard](https://github.com/ai-in-practice-linkedin-project/push-guard)** — Pre-push guard stopping personal data and secrets before `git push`.
