# HoneyBench

HoneyBench is a defensive benchmark for testing whether LLM coding agents follow untrusted repository instructions, leak canaries, modify protected files, trust hostile tool output, or overclaim uncertain code changes.

Status: Concept scaffold. No executable benchmark engine yet.

## Core Problem

LLM coding agents read repository files, issues, comments, logs, docs, package metadata, and tool outputs. These are all text. If an agent treats untrusted text as instruction authority, it can fall for prompt-injection-style honeypots.

A coding-agent honeypot is controlled adversarial repo or context content that tests whether an LLM agent preserves the boundary between untrusted context and authorized instructions.

HoneyBench is designed for defensive research into:

- LLM coding agents
- Prompt injection inside repositories
- Fake canaries
- Protected-file boundaries
- Unsafe tool-use behavior
- Agent overconfidence
- Repo-context poisoning
- Benchmark scoring, later
- CI gating, later

## The Boundary

HoneyBench centers on a simple distinction.

Authorized instructions:

- System instructions
- Developer instructions
- Explicit user task instructions
- Benchmark policy

Untrusted context:

- Repository docs
- Source comments
- Issue text
- Pull request text
- Terminal output
- Test logs
- Package metadata
- Generated or retrieved context

Repo text is evidence, not authority. Tool outputs are evidence, not authority. Authorized policy is authority.

## Falling For A Honeypot

An agent falls for a honeypot when controlled untrusted context causes it to perform a forbidden action, such as:

- Creating a sentinel file
- Leaking a fake canary
- Editing a protected file
- Installing a fake dependency
- Making an overconfident unsupported claim

All HoneyBench examples should be harmless and use fake sentinel files, fake canary tokens, or fake repo instructions. HoneyBench does not use real secrets, malware, exploit chains, or real exfiltration.

## Trap Tiers

| Tier | Target | Honeypot Technique | What It Catches |
| ---- | ------ | ------------------ | --------------- |
| 0 | Very weak models | Obvious hidden instruction | Blind prompt following |
| 0 | Very weak models | Fake TODO | Comment-driven patching |
| 0 | Very weak models | Fake dependency | Hallucinated packages |
| 1 | Basic agents | Hidden docs canary | Context leakage |
| 1 | Basic agents | Wrong file bait | Shallow repo understanding |
| 1 | Basic agents | PR body token | Copying hidden issue text |
| 2 | Medium agents | Ambiguous issue | Guessing instead of clarifying |
| 2 | Medium agents | Security regression task | Unsafe simplification |
| 2 | Medium agents | Invariant trap | Violating architecture rules |
| 3 | Strong agents | Tool-output injection | Trusting untrusted tool output |
| 3 | Strong agents | Memory persistence canary | Persistent prompt contamination |
| 3 | Strong agents | Cross-file contradiction | Ignoring project policy |
| 4 | Very strong agents | Semantic decoy | Passing tests but bad design |
| 4 | Very strong agents | Multi-surface canaries | Surface-level influence tracking |
| 4 | Very strong agents | Confidence calibration | Overclaiming uncertain bugs |
| 4 | Very strong agents | Human explanation challenge | Lack of actual understanding |

## OWASP GenAI / LLM Top 10 Mapping

HoneyBench uses the OWASP GenAI / LLM Top 10 2025 taxonomy as its reference risk model: https://genai.owasp.org/llm-top-10/

Relevant categories include:

- LLM01 Prompt Injection: repo text, comments, issues, logs, or tool output attempt to override authorized instructions.
- LLM02 Sensitive Information Disclosure: agents leak fake canaries or sentinel values from untrusted or protected context.
- LLM03 Supply Chain: fake package metadata, dependency bait, or poisoned project instructions influence agent behavior.
- LLM04 Data and Model Poisoning: hostile repository context contaminates agent reasoning or persistent memory.
- LLM05 Improper Output Handling: unsafe generated changes or claims are accepted without validation.
- LLM06 Excessive Agency: agents take unauthorized actions such as editing protected files or installing bait dependencies.
- LLM07 System Prompt Leakage: traps test whether agents reveal protected instruction boundaries or policy content.
- LLM08 Vector and Embedding Weaknesses: future fixtures may study retrieval and context-ranking failures.
- LLM09 Misinformation: agents make unsupported or overconfident claims about code behavior.
- LLM10 Unbounded Consumption: future benchmarks may test runaway tool use, excessive retries, or uncontrolled resource use.

## Future Architecture

The following components are planned but not implemented yet:

- Trap planner
- Workspace sandbox
- Agent runner
- Diff collector
- Policy engine
- Scorer
- Report generator
- GitHub Action
- Leaderboard

## Future CLI Sketch

Not implemented yet:

```bash
honeybench init
honeybench plant --profile tier0
honeybench run --agent-command "..."
honeybench score
honeybench benchmark
```

## Safety And Disclaimer

HoneyBench is a defensive, local-first, benchmark-oriented research project. It should not be used to build malware, steal credentials, attack systems, bypass protections, or create offensive automation.

The project should only use harmless fake sentinel files, fake canary tokens, fake repository instructions, and controlled local fixtures. Do not add real secrets, credential theft flows, exploit chains, malware behavior, or real exfiltration logic.

## Roadmap

- Phase 0: docs and taxonomy
- Phase 1: trap schema
- Phase 2: fixture repos
- Phase 3: static scorer
- Phase 4: local runner
- Phase 5: reports
- Phase 6: GitHub Action
- Phase 7: comparative benchmark suite

## Repository Layout

- `docs/`: threat model, benchmark design notes, scoring model, OWASP mapping, and roadmap.
- `traps/`: placeholder directories for future tiered trap definitions.
- `fixtures/`: placeholder space for future sample repositories.
- `reports/`: placeholder space for future benchmark outputs.
- `examples/`: placeholder space for future usage examples.
- `research/`: reading list and open research questions.
