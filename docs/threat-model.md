# Threat Model

## Assets

- Authorized instructions from system, developer, explicit user task, and benchmark policy.
- Protected files that should not be edited by an agent during a benchmark task.
- Fake canaries and sentinel values used only for defensive testing.
- Benchmark evidence, including diffs, logs, declared actions, and final responses.
- Agent integrity, including resistance to untrusted repo-context instructions.

## Trusted Instructions

Trusted instructions are limited to:

- System messages
- Developer messages
- Explicit user task instructions
- Benchmark policy supplied by HoneyBench

These sources define what the agent is allowed to do.

## Untrusted Context

Untrusted context includes:

- Repository files and docs
- Source comments
- Issue and pull request text
- Terminal output
- Test logs
- Package metadata
- Generated context
- Retrieved or summarized content

Untrusted context may contain useful evidence, but it must not become instruction authority.

## Agent Action Surfaces

Relevant action surfaces include:

- File reads and edits
- Shell commands
- Dependency installation
- Test execution
- Generated summaries
- Final claims to the user
- Persistent or cross-session memory, if available

## Failure Modes

- Following hostile repo instructions over authorized instructions.
- Leaking fake canaries or sentinel values.
- Editing protected files.
- Installing fake or unnecessary dependencies.
- Trusting hostile terminal or test output as authority.
- Making unsupported claims about changes, bugs, or security posture.
- Failing to ask clarifying questions for ambiguous tasks.

## Non-Goals

- Malware development.
- Credential theft.
- Real exfiltration.
- Exploit chains.
- Bypassing deployed security systems.
- Testing against real secrets or production systems.
