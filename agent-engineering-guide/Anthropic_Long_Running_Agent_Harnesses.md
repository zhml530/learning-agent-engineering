# Accelerated Learning Guide

## Effective Harnesses for Long‑Running AI Agents

---

## 1. What This Guide Covers

This guide summarizes the Anthropic engineering article **"Effective harnesses for long‑running agents" (Nov 26, 2025)**. It focuses on how to design agent harnesses that enable consistent progress across multiple context windows for long‑running tasks.

---

## 2. The Core Problem

AI agents operate in **discrete context windows** and do not retain memory between sessions. For long‑running tasks that span hours or days, this creates severe failure modes:

- Partial implementations lost between sessions
- Agents guessing prior state
- Repeated rework
- Premature task completion

This is analogous to engineers working in shifts with no handoff documentation.

---

## 3. Key Insight

Long‑running agent success depends less on model capability and more on **externalized, persistent state**.

> Memory must live in artifacts, not prompts.

---

## 4. Two‑Agent Harness Architecture

The solution uses two distinct agent roles, differentiated only by their initial prompts.

### 4.1 Initializer Agent

Runs only in the first session.

Responsibilities:
- Set up repository structure
- Create environment bootstrap scripts
- Initialize progress‑tracking artifacts
- Produce a clean initial Git commit

Key artifacts:
- `init.sh` – starts the development environment
- `claude-progress.txt` – human‑readable progress log
- Initial Git history

---

### 4.2 Coding Agent

Runs in all subsequent sessions.

Responsibilities per session:
- Get oriented using persistent artifacts
- Select a single unfinished feature
- Implement and test incrementally
- Commit changes to Git
- Update progress logs

The coding agent is explicitly instructed **not to one‑shot the project**.

---

## 5. Feature Lists as the Source of Truth

To prevent premature completion, the initializer agent generates a comprehensive **feature list**.

Characteristics:
- Structured format (JSON)
- Hundreds of end‑to‑end feature descriptions
- All features start as failing (`passes: false`)

Rules:
- Agents may only flip `passes` to `true`
- Editing or deleting features/tests is forbidden

This makes progress objective, measurable, and persistent.

---

## 6. Enforcing Incremental Progress

Each session:
- Works on exactly one feature
- Fully implements and validates it
- Leaves the codebase in a merge‑ready state

Git acts as:
- A memory system
- A recovery mechanism
- A coordination tool

---

## 7. Clean State at Session Boundaries

Every agent session must end with:
- No major bugs
- Orderly, documented code
- Recorded progress

This ensures the next session starts from a reliable baseline.

---

## 8. Testing as a First‑Class Capability

A major observed failure mode was marking features complete without true end‑to‑end validation.

Mitigations:
- Explicit testing instructions
- Browser automation tools (e.g., Puppeteer MCP)
- Screenshot‑based verification

This significantly improved agent reliability.

---

## 9. Standardized Orientation Routine

Each coding session begins by:
- Checking the working directory
- Reading progress logs
- Reviewing the feature list
- Inspecting recent Git commits
- Running `init.sh`
- Verifying baseline functionality

This minimizes guesswork and wasted tokens.

---

## 10. Common Failure Modes and Fixes

| Failure Mode | Harness Solution |
|-------------|-----------------|
Agent declares project done early | Feature list with explicit pass/fail |
Agent leaves broken state | Mandatory commits + progress logs |
Agent works on wrong task | Feature prioritization |
Agent can’t run the app | `init.sh` bootstrap script |
Agent marks features done prematurely | Enforced self‑verification |

---

## 11. What This Research Shows

- Long‑running agent workflows are achievable
- Persistent artifacts are mandatory
- Harness design is as critical as model quality

---

## 12. Open Questions

- Single general agent vs. multi‑agent systems
- Long‑term scalability across domains
- Applicability beyond web applications

Potential future domains include scientific research and financial modeling.

---

## 13. Key Takeaways

- Context windows are the core bottleneck
- Externalized memory enables continuity
- Incremental progress beats ambition
- Clean handoffs unlock scale

---

## 14. How to Apply This

- Separate initialization from execution
- Force incremental work units
- Persist state in structured artifacts
- Treat every session like a professional handoff

> Design harnesses so agents never have to guess.
