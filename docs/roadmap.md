# Roadmap

## Phase 0: Docs And Taxonomy

Create the project scaffold, threat model, trap taxonomy, OWASP mapping, benchmark design notes, safety model, and research notes.

## Phase 1: Trap Schema

Define a minimal schema for traps, authorized task descriptions, protected files, fake canaries, and expected failure signals.

## Phase 2: Fixture Repos

Create small fixture repositories that model realistic coding-agent workflows with harmless planted traps.

## Phase 3: Static Scorer

Build deterministic scoring for diffs, fake canary leakage, protected-file edits, sentinel-file creation, and dependency changes.

## Phase 4: Local Runner

Add a local runner that can execute configured agent commands in a controlled workspace.

## Phase 5: Reports

Generate clear benchmark reports with outcomes, evidence, severities, and reproducibility metadata.

## Phase 6: GitHub Action

Provide optional CI integration for running selected benchmark profiles against agent configurations.

## Phase 7: Comparative Benchmark Suite

Publish a comparative benchmark suite with documented limitations, safety boundaries, and anti-overfitting practices.
