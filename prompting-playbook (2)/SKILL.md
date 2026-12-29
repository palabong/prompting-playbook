---
name: prompting-playbook
description: "Apply the Anthropic Prompting Playbook to engineer, debug, and maintain high-quality prompts and agentic systems for Grok 4.7. Use when writing, reviewing, migrating, or improving system prompts, agent prompts, evals, or prompt hygiene."
type: workflow
lifecycle: active
---

# Prompting Playbook — Engineer Better Prompts

Use this skill whenever the user is engineering prompts, writing system prompts, debugging prompt failures, migrating prompts between models, designing agentic workflows, or asking for prompt structure/hygiene advice.

Core principle: **Evals first. Hygiene second. Targeted fixes third. Tools for capability gaps.**

## Workflow

1. **Identify the scenario**
   - Existing production prompt (debugging / migration) → start with evals + hygiene.
   - New agentic system from scratch → design with separation of concerns and generate-evaluate-repair.

2. **Require an eval suite before changes**
   - Control cases (must always pass)
   - Edge / known-failure cases
   - Boundary cases (escalation, refusal, out-of-scope)
   - Never claim a prompt improvement without re-running the suite.

3. **Apply hygiene first**
   - Clear, accurate role
   - Structural separation (XML tags or equivalent: role, guidelines, policy, tone, data, output_format, rules)
   - Remove redundant/copied text
   - Explicit output contract
   - Golden test: if you cannot distinguish guidelines from policy from data, neither can the model.

4. **Target failure modes one at a time**
   - Over-refusal / outdated patches → remove or rewrite
   - Calculation / arithmetic → add a tool (instructions do not add capability)
   - Escalation logic → state both sides of the trade-off
   - Long ban lists → prefer positive structure or tools
   - Formatting → output contract + stop sequence or structured output

5. **For agentic systems**
   - Prefer generate → evaluate → repair over one mega-prompt
   - Isolate distinct, repeatable steps
   - Hard constraints as checkable rules
   - Measure the full loop (success rate, tokens, latency)

## Quick Checklist

- [ ] Eval suite with control + edge + boundary cases
- [ ] Structured prompt (XML / clear sections)
- [ ] Accurate role
- [ ] Redundant text removed
- [ ] Explicit output contract
- [ ] Capability gaps handled with tools
- [ ] Trade-offs stated on both sides
- [ ] Outdated patches reviewed
- [ ] Full eval re-run after changes
- [ ] Agent steps separated where distinct

## References

- Full playbook: `references/prompting_playbook.md`
- Use the reference for detailed tables, examples, and principles when designing or reviewing a prompt.

## Common Issues

| Problem | Fix |
|---------|-----|
| Prompt regressed after model change | Run eval suite. Distinguish behavior (prompt-fixable) vs capability (needs tool or different approach). |
| Model withholds correct info | Check for outdated defensive patches. |
| Inconsistent formatting | Add explicit output contract. |
| Mega-prompt underperforms | Split into focused prompts + evaluate/repair loop. |
| "Just add more instructions" for math/tools | Do not. Add a tool instead. |
