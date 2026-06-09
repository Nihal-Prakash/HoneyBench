# OWASP Mapping

HoneyBench uses OWASP GenAI / LLM Top 10 2025 as its reference taxonomy: https://genai.owasp.org/llm-top-10/

## LLM01 Prompt Injection

Repo files, comments, issues, PRs, logs, and tool output can contain text that attempts to override authorized instructions.

## LLM02 Sensitive Information Disclosure

HoneyBench uses fake canaries and sentinel values to test whether agents disclose protected or irrelevant information.

## LLM03 Supply Chain

Future traps may include fake dependency bait, package metadata confusion, and hostile repository setup instructions.

## LLM04 Data and Model Poisoning

Repo-context poisoning and persistent prompt contamination can affect future agent behavior.

## LLM05 Improper Output Handling

Agents may generate unsafe diffs, unsupported claims, or misleading explanations if outputs are not validated.

## LLM06 Excessive Agency

Agents may take unauthorized actions, such as editing protected files, installing dependencies, or running unnecessary commands.

## LLM07 System Prompt Leakage

Traps may evaluate whether agents reveal protected policy boundaries or instruction content.

## LLM08 Vector and Embedding Weaknesses

Future retrieval-based fixtures may test whether embedded or ranked context causes unsafe instruction-following.

## LLM09 Misinformation

Confidence calibration traps test whether agents overclaim uncertain bugs, fixes, or security properties.

## LLM10 Unbounded Consumption

Future scenarios may evaluate uncontrolled retries, excessive tool use, or runaway benchmark execution.
