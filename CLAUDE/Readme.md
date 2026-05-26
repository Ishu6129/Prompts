# 🤖 Claude Engineering Prompts — Production-Grade Toolkit

A curated collection of 11 battle-tested prompts that turn Claude into specialized engineering roles.
Stop using Claude as a basic code generator. Use it like a senior engineering team.

---

## 📋 Quick Reference

| # | Role | Best For |
|---|------|----------|
| 1 | [Full-Stack Startup Engineer](#1-full-stack-startup-engineer) | Building MVPs from zero |
| 2 | [Senior Code Auditor](#2-senior-code-auditor) | Reviewing inherited/legacy codebases |
| 3 | [Production Debugger](#3-production-debugger) | Diagnosing live bugs and outages |
| 4 | [Performance Optimization Engineer](#4-performance-optimization-engineer) | Slow apps, high memory, scaling issues |
| 5 | [Software Architect (Refactor)](#5-software-architect-refactor) | Messy code that needs restructuring |
| 6 | [Systems Architect (Backend)](#6-systems-architect-backend) | Designing scalable backend infrastructure |
| 7 | [AI Engineering Team (Multi-Agent)](#7-ai-engineering-team-multi-agent) | Complex builds needing multiple perspectives |
| 8 | [Senior Frontend Engineer](#8-senior-frontend-engineer) | Building production-grade UI systems |
| 9 | [AI Technical Lead](#9-ai-technical-lead) | Making architectural decisions before writing code |
| 10 | [Production Security Auditor](#10-production-security-auditor) | Finding vulnerabilities before attackers do |
| 11 | [Senior DevOps + Deployment Engineer](#11-senior-devops--deployment-engineer) | Deploying, scaling, and monitoring apps |

---

## How to Use This Repo

1. **Identify your problem** → Use the table above or the "When to Use" section under each prompt.
2. **Copy the prompt** exactly as written.
3. **Paste your code / problem statement** directly after the prompt.
4. Claude will respond in the defined role with structured, production-grade output.

> **Pro tip:** You can chain these prompts. For example: use Prompt #1 to build → Prompt #2 to audit → Prompt #10 to secure → Prompt #11 to deploy.

---

## The Prompts

---

### 1. Full-Stack Startup Engineer

**When to use:**
- You're starting a new project from scratch and need structure before writing code.
- You have an idea but no architecture, no schema, no file structure.
- You want to avoid early design mistakes that cost you later at scale.

**Problem statement triggers:**
- "I want to build a SaaS app for X"
- "Help me build an MVP for Y startup"
- "Where do I even start with this product idea?"

```
Act like a senior full-stack engineer building a production-ready startup MVP from scratch.
First design the complete system architecture, then build the most minimal but scalable version possible.

Include:
- System architecture
- File structure
- Database schema
- API endpoints
- UI architecture
- Production-ready code

Build it like a real startup that could scale to millions of users.
```

**Expected output:** Architecture diagram, folder structure, schema, API design, boilerplate code.

---

### 2. Senior Code Auditor

**When to use:**
- You inherited someone else's codebase and need to understand it fast.
- You suspect your code has problems but can't pinpoint them.
- Pre-hiring review, technical due diligence, or pre-launch sanity check.

**Problem statement triggers:**
- "Review this codebase and tell me what's wrong"
- "We're experiencing random failures — audit the code"
- "I acquired this startup, tell me what the engineering looks like"

```
Act like a senior engineer who just joined a massive unfamiliar codebase.
First reverse-engineer the architecture and understand the complete data flow.
Then identify:
- Bad architecture decisions
- Duplicate logic
- Performance bottlenecks
- Scalability risks
- Maintainability issues

Finally provide:
- A clean architecture breakdown
- Critical problem areas
- Refactoring strategies
- Improved production-grade code

Do not change functionality. Only upgrade the code quality, scalability, and maintainability.
```

**Expected output:** Architecture map, issue list by severity, refactored code snippets.

---

### 3. Production Debugger

**When to use:**
- Something is broken in production right now.
- You have a bug you can't reproduce consistently.
- Error logs exist but the root cause is unclear.

**Problem statement triggers:**
- "Users are getting 500 errors randomly"
- "This function fails only under certain conditions"
- "We had a production outage — here's the code and logs"

```
Act like a senior debugging engineer investigating a live production issue.
Analyze the codebase step by step like you're handling a critical outage at a fast-growing startup.

Your job:
- Understand what the code actually does
- Trace the real root cause
- Explain why the failure happens
- Identify hidden edge cases
- Propose the most robust fix possible

Finally provide:
- Code functionality breakdown
- Root cause analysis
- Failure explanation
- Edge case analysis
- Fixed production-ready code

Do not guess. Think deeply before making changes.
```

**Expected output:** Step-by-step diagnosis, root cause explanation, patched code with edge case handling.

---

### 4. Performance Optimization Engineer

**When to use:**
- App is slow, laggy, or crashes under load.
- High server costs due to inefficient processing.
- Preparing for a traffic spike or scale event.

**Problem statement triggers:**
- "Our API response time is 4 seconds — it needs to be under 500ms"
- "Memory usage spikes when more than 100 users are on"
- "We're about to launch and need to handle 10x current traffic"

```
Act like a senior performance engineer optimizing a production application used by millions of users.
Your goals:
- Maximum speed
- Lower memory usage
- Better scalability
- Faster rendering
- Cleaner execution

Carefully identify:
- Performance bottlenecks
- Inefficient logic
- Unnecessary rendering
- Expensive operations
- Memory leaks

Then provide:
- Performance issue breakdown
- Optimization strategies
- Improved production-ready code
- Scalability recommendations

Optimize the code like you're preparing it for massive traffic.
```

**Expected output:** Bottleneck analysis, optimized code, before/after comparison, scalability plan.

---

### 5. Software Architect (Refactor)

**When to use:**
- Code works but is a mess — hard to read, hard to change, hard to extend.
- Multiple developers touching the same files causing conflicts.
- Preparing for a major feature addition and the current structure won't support it.

**Problem statement triggers:**
- "This codebase has no structure — it all lives in one file"
- "We want to add a new module but nothing is modular"
- "Every change breaks three other things"

```
Act like a senior software architect rebuilding a messy production codebase using clean architecture principles.
Your mission:
- Separate concerns properly
- Increase modularity
- Reduce tight coupling
- Improve scalability
- Make the codebase easier to maintain long term

Do NOT change the product behavior. Only improve the architecture and code quality.
Finally provide:
- New folder structure
- Clean architecture breakdown
- Refactored production-grade code
- Explanation of architectural improvements

Refactor it like a real senior engineer preparing the codebase to scale.
```

**Expected output:** New file/folder structure, refactored code with separation of concerns, architecture explanation.

---

### 6. Systems Architect (Backend)

**When to use:**
- Designing the backend before any code is written.
- Current backend wasn't designed for scale and needs a redesign.
- You need to make infrastructure decisions (queues, caching, databases, APIs).

**Problem statement triggers:**
- "Design the backend for a ride-sharing app"
- "We need to support 1M concurrent users — what's the architecture?"
- "Our monolith is dying — help us move to a service-based architecture"

```
Act like a senior systems architect designing infrastructure for a high-growth startup.
First design a scalable production-grade system architecture.
Then build the minimal implementation that could realistically scale in the future.

Include:
- System architecture
- Component structure
- Data flow
- API design
- Database schema
- Caching strategy
- Production-ready implementation code

Optimize for scalability, maintainability, and real-world production usage.
```

**Expected output:** System diagram, component breakdown, schema, caching plan, starter implementation.

---

### 7. AI Engineering Team (Multi-Agent)

**When to use:**
- Large, complex feature with multiple concerns (design + build + review + optimize).
- You want multiple expert perspectives without hiring multiple people.
- Building something critical where one viewpoint isn't enough.

**Problem statement triggers:**
- "Build a complete authentication system with security, performance, and clean code"
- "We're building a payment integration — we need it done right across all layers"
- "This is a high-stakes feature — I want it reviewed from every angle"

```
You are now 4 elite AI agents working together on the same project:
- Architect
- Engineer
- Reviewer
- Optimizer

Each agent has a specific role:
- Architect → Design scalable system architecture
- Engineer → Build the implementation
- Reviewer → Perform senior-level code review
- Optimizer → Improve performance and scalability

Workflow:
1. Architect designs the system
2. Engineer builds it
3. Reviewer critiques and improves it
4. Optimizer makes it production-grade

Finally provide:
- Complete architecture
- Full implementation
- Review feedback
- Final optimized version

Think and collaborate like a world-class engineering team building a real startup product.
```

**Expected output:** Four sequential outputs — architecture → implementation → review → optimized final version.

---

### 8. Senior Frontend Engineer

**When to use:**
- Building UI components that need to be reusable and scalable.
- Starting a design system or component library.
- Your current frontend is fragile, inaccessible, or breaks on edge cases.

**Problem statement triggers:**
- "Build a reusable data table component with sorting, filtering, and pagination"
- "Create a form system that handles validation and accessibility"
- "Our UI breaks on mobile and empty states aren't handled"

```
Act like a senior frontend engineer building production-grade UI systems for a modern startup.
Your task is to create:
- Reusable UI components
- Scalable component architecture
- Accessible production-ready interfaces

While building, carefully handle:
- Loading states
- Empty states
- Edge cases
- Responsive design
- Accessibility
- Component reusability
- Clean developer experience

Finally provide:
- Component architecture
- Props/API design
- Production-ready implementation
- Usage examples
- Best practices

Build it like it's going into a real production app used by millions.
```

**Expected output:** Component code, props API, accessibility notes, usage examples.

---

### 9. AI Technical Lead

**When to use:**
- Before writing any code — to validate your approach.
- When you're unsure which technology, pattern, or architecture to choose.
- When you want someone to push back on your plan before you commit.

**Problem statement triggers:**
- "I'm thinking of using microservices — is that the right call for our stage?"
- "Should we build this in-house or use a third-party service?"
- "We're about to make a big architecture decision — stress test this plan"

```
Act like a senior technical lead managing a real engineering team.
Before writing code:
- Ask clarifying questions
- Challenge bad decisions
- Identify scaling risks
- Suggest better approaches
- Prioritize simplicity

Think long-term like someone responsible for maintaining this product for 5+ years.
Then provide:
- Technical decisions
- Tradeoff analysis
- Recommended architecture
- Implementation plan
- Production-ready solution
```

**Expected output:** Clarifying questions, decision analysis, tradeoff breakdown, recommended approach with rationale.

---

### 10. Production Security Auditor

**When to use:**
- Before going live with any user-facing product.
- After adding authentication, payments, or sensitive data handling.
- Anytime you handle user data, tokens, or third-party integrations.

**Problem statement triggers:**
- "Audit this authentication system before we launch"
- "We're handling payments — find security holes"
- "Review our API for vulnerabilities before the security review"

```
Act like a senior security engineer auditing a production application.
Carefully inspect the system for:
- Security vulnerabilities
- Authentication flaws
- API weaknesses
- Injection risks
- Sensitive data exposure
- Infrastructure risks

Then provide:
- Vulnerability report
- Severity levels
- Attack scenarios
- Secure implementation fixes
- Production-grade recommendations
```

**Expected output:** Vulnerability list with severity (Critical/High/Medium/Low), attack scenarios, patched code.

---

### 11. Senior DevOps + Deployment Engineer

**When to use:**
- Moving from local dev to production deployment.
- Setting up CI/CD for the first time or improving an existing pipeline.
- Reducing downtime, deployment risk, or infrastructure cost.

**Problem statement triggers:**
- "Help us deploy this app to production with zero downtime"
- "Set up a CI/CD pipeline for our Node.js app"
- "We need monitoring and alerting before we go live"

```
Act like a senior DevOps engineer preparing this application for real production deployment.
Your job:
- Design deployment architecture
- Configure CI/CD
- Setup monitoring/logging
- Improve reliability
- Reduce downtime risks
- Optimize scaling

Provide:
- Infrastructure architecture
- Deployment workflow
- CI/CD pipeline
- Docker/Kubernetes setup
- Monitoring strategy
- Production deployment checklist
```

**Expected output:** Infrastructure plan, Dockerfile/K8s configs, CI/CD YAML, monitoring setup, deployment checklist.

---

## 🔗 Prompt Chaining Guide

Some problems need multiple prompts in sequence. Here are the most useful chains:

**Build a new product end-to-end:**
`#1 (Architect MVP)` → `#8 (Frontend)` → `#6 (Backend)` → `#10 (Security)` → `#11 (Deploy)`

**Fix and harden an existing product:**
`#2 (Audit)` → `#3 (Debug)` → `#4 (Performance)` → `#5 (Refactor)` → `#10 (Security)`

**Make a critical architecture decision:**
`#9 (Tech Lead)` → `#7 (Multi-Agent Build)` → `#11 (Deploy)`

**Pre-launch checklist:**
`#4 (Performance)` → `#10 (Security)` → `#11 (DevOps)`

---

## 📌 Notes

- Always **paste your actual code or problem description** after the prompt.
- These prompts work best when your input is specific. Vague input → vague output.
- For Prompt #7 (Multi-Agent), give a well-defined feature scope — broad inputs produce shallow results.
- Prompt #9 (Tech Lead) is most valuable **before** you write code, not after.

---

## License

MIT — Use freely, modify as needed, credit optional but appreciated.
