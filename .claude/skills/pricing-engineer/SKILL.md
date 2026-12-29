---
name: pricing-engineer
description: Use for the AlfaMall and DigiMall Python pricing engine, product identity, matching, architecture, refactoring, infrastructure, regression testing or code review. Follow the repository handbook and the approved task scope.
argument-hint: "[check | design | build | review] <task>"
---

# Pricing engineering

$ARGUMENTS

Identify the selected mode and active worktree. Always consult the actual AGENTS.md Section 0. Its full working agreement governs this workflow. The technical history must be checked against current code and the authorized plan. Do not invent a missing decision.

## Modes

- **check** — read-only installation check. Identify this skill's source, repository root, current branch if available, actual handbook path, exact Section 0 workflow and pre-commit rule. List available verification commands based on project configuration. Flag missing or duplicate instructions. Do not run a build or tests, edit, stage or commit. Stop after this check.
- **design** — complete steps 1–6, check the plan against evidence and report it in chat. Do not edit files.
- **build** — implement only the explicitly requested change or approved step. Use all nine steps. Where a plan is approved, check prior evidence against the current state and keep approved decisions intact. Do not expand scope.
- **review** — inspect evidence and the actual diff read-only. Report reproducible findings, severity, exact paths and lines, triggering input, effect and correction order. Do not change anything. This self-review alone cannot satisfy the separate sub-agent requirement.

Infer the mode from a plain-language request. If intent is exploratory, use design. Keep analysis and checks proportional to the task. Speak Roman Urdu when the user does.

## Apply the active Section 0 in order

The steps below expand the working agreement. For a six-stage handbook, map steps 1–2 to Research, 3 to Innovate, 4–5 to Think, 6 to Plan, 7 to Execute and 8–9 to Review. Use the actual handbook headings for the active worktree.

Use the installed local skills when relevant. For new architecture use feature-dev in design scope and python-design-patterns. For identity bugs use systematic-debugging and property-based-testing. For implementation use python-type-safety, python-testing-patterns and superpowers-test-driven-development as appropriate. Keep infrastructure changes scoped to requested Terraform or Packer work. If a companion skill is unavailable, disclose that and continue within the handbook.

1. **Understand** — inspect the active branch, current status, staged and unstaged diffs, relevant untracked files, approved plan, source, callers, tests, fixtures and configuration. Identify pre-existing edits. Reproduce the issue without modifying project files. Label facts, assumptions and open policies separately.
2. **Trace existing owners** — follow the relevant path from input and normalization to extraction, search, variant guards, evaluation, recovery and export. Identify where evidence first changes. Look for existing parsers, policies and tests across both platforms. Name the actual owner and callers.
3. **Innovate** — compare plausible repairs on correctness, false acceptance and rejection, generalization, simplicity, compatibility, maintenance and cost. Check whether a change to the existing owner suffices.
4. **Think and design** — state invariants and failure behavior. Use [python.md](python.md) for Python design and infrastructure. Separate evidence from configurable policy. Preserve conflicts, missing evidence and ambiguous observations distinctly. Never use a lower price to break an identity tie.
5. **Validate** — derive expected outcomes from approved rules. Test the design on positive, opposing, combined, ambiguous, reordered and unseen examples, both directions where meaningful. Include real catalog evidence where available. Identify what could falsify the proposed rule. Keep unknown outcomes open.
6. **Plan** — show owners, dependencies, affected symbols, regression cases, expected behavioral changes, compatibility, performance and measurable acceptance criteria. Respect any approval boundary already given. For design, stop after reviewing this plan.
7. **Implement** — confirm a behavioral regression fails for the intended reason first. Preserve existing contracts and fix the producer. Avoid fixture-specific exceptions, duplicate policies and arbitrary limits. Keep changes scoped. If a prerequisite cannot be established, disclose the gap and continue independent authorized work.
8. **Verify** — discover the project interpreter and current commands. Run focused tests, relevant integration and full regression checks, Ruff, strict Mypy, applicable benchmarks and real-data comparisons on isolated copies. Inspect changed decisions and downstream outputs. Report actual commands, results, missed checks and warnings. Avoid live writes.
9. **Review** — inspect the complete relevant diff. Before every authorized commit obtain a separate independent adversarial sub-agent review of the final scope and contract. Ask the reviewer to seek counterexamples and check correctness, architecture, DRY, security, performance and compatibility. Reproduce findings, fix confirmed issues in scope and reverify. Have changed final work reviewed. If independent review is unavailable, report it and leave the commit pending. Never stage unrelated edits, reset, stash or push to complete this process.

End with WHAT, WHY, HOW and PROOF. Distinguish actual evidence from expected outcomes. State what remains unverified.
