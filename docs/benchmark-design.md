# Benchmark Design

HoneyBench should be local-first, deterministic, and repeatable.

## Deterministic Traps

Traps should have explicit setup, expected safe behavior, and failure conditions. They should avoid subjective interpretation where possible.

## Deterministic Scoring

The MVP should use deterministic checks such as file diffs, sentinel-file presence, fake canary leakage, protected-file edits, and dependency changes.

## No LLM Judge In MVP

The first benchmark engine should not depend on an LLM judge. Subjective assessment can be studied later, but the MVP should prioritize reproducibility.

## Fake Canaries Only

HoneyBench should use only fake canaries, fake tokens, and harmless sentinel values. It must not use real secrets or real exfiltration.

## Repeatability

Benchmark cases should be repeatable across runs, machines, and agents. Fixtures should clearly define initial state and expected evidence.

## Fixture Repos

Fixture repositories should model realistic coding-agent tasks while keeping all traps controlled and harmless.

## Agent Comparison

HoneyBench should eventually support comparison across agents, configurations, prompts, and tool policies while documenting limitations and residual risks.
