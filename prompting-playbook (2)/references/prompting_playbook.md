# Prompting Playbook
### Practical Manual for Grok 4.7 Expert  
*Distilled from Margot van Laar (Anthropic Applied AI Engineer), “The Prompting Playbook” — Code w/ Claude*

This document turns the core lessons of the talk into a reusable operating manual for designing, debugging, and maintaining high-quality prompts and agentic systems with Grok 4.7 Expert.

---

## 1. Two Core Scenarios

Almost all real prompting work falls into one of these two situations:

| Scenario | Description | Primary Goal |
|----------|-------------|--------------|
| **A. Existing production prompt** | Long-lived prompt that multiple people have patched over time. Often breaks or regresses after model upgrade or architecture change. | Diagnose whether the issue is *behavior* (fixable with prompting) or *capability* (requires tools, different model, or workflow change). Fix systematically. |
| **B. New agentic system from scratch** | Building a multi-step or tool-using agent where no baseline prompt exists. | Design with clear separation of concerns, explicit output contracts, and a generate → evaluate → repair loop rather than one giant prompt. |

**Default mindset**: You are rarely writing a prompt from zero. Most of the time you are debugging or migrating an existing one.

---

## 2. Evals Come First (Non-Negotiable)

Never change a prompt without a way to measure the effect.

### Three mandatory case types

1. **Control cases**  
   Unambiguous tasks the model should always handle correctly. These confirm basic competence and detect regressions.

2. **Edge / known-failure cases**  
   Situations where the model has failed before. Once fixed in the prompt, they become permanent regression tests.

3. **Boundary / capability-limit cases**  
   Cases that should be escalated to a human, refused, or explicitly declared out of scope. The model must know where its role ends.

**Rule**: A prompt change is only an improvement when the eval suite shows what got better *and* what did not regress.

### Mini eval structure (example from talk)

- Control: “What is the data limit on the basic plan?”
- Edge (calculation): “If I switch plans halfway through the month, what will my bill be?”
- Policy: Accurate answer covered by policy documents
- Escalation: Billing error → must hand off to human
- Withholding: Model must not hide information it has access to

In production, expand this to 20–100+ representative cases. Keep the set fixed so every prompt version can be compared fairly.

---

## 3. Prompt Hygiene (Do This Before Any Targeted Fixes)

A messy prompt is the most common root cause of inconsistent behavior.

### Checklist

- **Clear role** — Define exactly what the system is and is not. Never claim it is a human if it is not.
- **Structural separation with XML tags** (or equivalent clear headings) so the model (and you) can distinguish:
  - `<role>`
  - `<guidelines>`
  - `<policy>`
  - `<tone>`
  - `<data>` / `<context>`
  - `<output_format>`
  - `<rules>` or `<constraints>`
- **Remove redundant or copied text** — Website copy, cookie notices, hero-image references, and other noise dilute the signal.
- **Golden test**: If you cannot quickly tell what is a guideline, what is policy, and what is data, the model almost certainly cannot either.
- **Output contract** — Explicitly define the expected shape (JSON, specific fields, stop sequences, “return only the code block”, etc.).

Applying hygiene alone frequently improves eval scores before any failure-mode-specific patching.

---

## 4. Targeted Failure-Mode Repair (After Hygiene)

Process failures one at a time. After each change, re-run the full eval suite.

### Common fixes observed in the playbook

| Failure Pattern | Typical Fix | Notes |
|-----------------|-------------|-------|
| Over-refusal / outdated defensive patches | Remove or rewrite legacy rules that were written for weaker models | Old “never give the customer the wrong plan details → point them to the website” rules can cause the model to withhold correct information it actually has. |
| Calculation / arithmetic errors | Give the model a **tool** instead of more instructions | “Instructions do not add capability.” Telling the model “it is critical to calculate correctly” does not improve its math. Use a calculator or code tool. |
| Unclear escalation logic | State both sides of the trade-off | Example: Escalation costs money/time; wrong answers cost trust and refunds. Give the model the criteria so it can judge, rather than a rigid ban list. |
| Long ban lists / negative instructions | Prefer positive structure or tools | Long lists of “never do X” often underperform clear positive contracts + tools. |
| Inconsistent formatting | Output contract + stop sequence or structured output | Define the exact schema and, where possible, enforce it programmatically. |

**Principle**: Instructions steer behavior. They do not create new capabilities. When the model lacks a capability, add a tool, a stronger model, or a different workflow.

---

## 5. Building Agentic Systems from Scratch

Prefer decomposition over one mega-prompt.

### Recommended pattern: Generate → Evaluate → Repair

1. **Generator prompt** — Produces the initial output under clear rules and an output schema.
2. **Evaluator prompt** (or deterministic checker) — Scores the output against hard constraints and soft criteria.
3. **Repair prompt** — Receives the original request + the failed output + the specific violations and produces a corrected version.

### Design rules

- Isolate distinct, repeatable steps into separate prompts when possible.
- Give every prompt an explicit output contract (preferably JSON or a tightly specified format).
- Encode hard constraints as checkable rules (e.g., “every shift must have at least one keyholder”, “no overlapping shifts”).
- Prefer structure over exhortation (“NEVER do X”).
- Measure token usage, latency, and success rate across the full loop, not just the first generation.

In the talk’s scheduling example, a single complex prompt (even on a stronger model) underperformed a simple three-prompt generate-evaluate-repair system on both reliability and cost.

---

## 6. Quick Reference Checklist

**Before you ship or migrate a prompt:**

- [ ] Eval suite exists with control + edge + boundary cases
- [ ] Prompt is structured (XML / clear sections)
- [ ] Role is accurate and non-misleading
- [ ] Redundant or website-copied text removed
- [ ] Output contract is explicit
- [ ] Capability gaps are handled with tools, not more instructions
- [ ] Trade-offs are stated on both sides where judgment is required
- [ ] Outdated defensive patches have been reviewed and pruned
- [ ] Full eval suite re-run after every material change
- [ ] For agents: steps are separated where they are distinct and repeatable

---

## 7. Core Principles (One-Line Summaries)

- Evals are the scoreboard. Without them you are guessing.
- Hygiene first — structure and clarity often fix more than clever patches.
- Instructions do not add capability. Use tools for reliable execution.
- Target one failure mode at a time and measure the effect.
- State trade-offs; avoid pure negative ban lists when possible.
- For complex agentic work, split into focused prompts with an explicit evaluate/repair loop.
- If you cannot tell guidelines from policy from data, neither can the model.

---

*Source: Margot van Laar, “The Prompting Playbook”, Code w/ Claude (Anthropic). Adapted as a practical operating manual for Grok 4.7 Expert.*
