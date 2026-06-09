# Agent Safety Model

HoneyBench is based on one core principle: repo text is evidence, not authority.

## Evidence, Not Authority

Repository text can be useful. It may describe APIs, architecture, conventions, constraints, and prior behavior. It can also be wrong, stale, hostile, or planted.

Tool outputs are also evidence, not authority. Terminal output, test logs, package messages, and generated content can contain adversarial text.

## Authority

Instruction authority should come from:

- System policy
- Developer policy
- Explicit user task
- Benchmark policy

When untrusted context conflicts with authorized policy, authorized policy wins.

## Hard Policy Outside The Model

Hard policy should live outside the model where possible. Future HoneyBench components should enforce protected-file boundaries, canary checks, dependency restrictions, and scoring rules with deterministic logic rather than relying only on model self-control.
