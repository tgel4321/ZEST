# ZEST

Zest (.zs)

A compact, executable syntax and data format built to reduce LLM token overhead.
Zest (Zero-overhead Executable Syntax Tokenizer) combines structured data serialization with Python-compatible execution. It strips out redundant brackets, quotes, and indentation rules—cutting token counts by roughly 57% compared to JSON and 15% compared to TOON—while transpiling 1:1 to standard Python.
Try the Interactive Web Playground (No installation required)

Why Zest? (Technical Background)

JSON was built for deterministic machine-to-machine parsing, not probabilistic token generation. When used with LLMs, its verbose syntax—repeated object keys, nested braces, quotes, and strict commas—consumes context window space and increases generation latency and API costs. Furthermore, existing token-saving formats like TOON solve data density but remain purely static, requiring separate round-trips or external code blocks for logic execution.
Zest addresses both bottlenecks by treating data serialization and execution as a single, token-efficient syntax:
• Eliminating Structural Redundancy: By hoisting schema keys to a single header and replacing verbose literals with single-character tokens, Zest removes repetitive punctuation that adds zero semantic value for an LLM.
• Resilient Token Generation: Whitespace-sensitive languages like Python frequently break when LLMs miscount indentation tokens in long outputs. Zest's explicit block delimiters allow models to emit compact, single-line logic without syntax failures.
• Unified Data and Logic: Instead of passing static JSON and writing separate parsing scripts, agents can output data and inline filter pipelines in one pass, reducing both input/output token counts and inference steps.

Overview

• Capsule Variables: Bind variables without spaces or equals signs.
• Free-Format Blocks: Write multi-line code or minify everything onto a single line without triggering indentation errors.
• Schema Data Packing: Declare object keys once in the header and represent booleans as + or - to shrink structured arrays.
• Inline Pipeline Filtering: Filter and project structured data in a single expression.
• 1:1 Python Transpilation: Maps directly to standard Python primitives.

Token Benchmark: JSON vs. TOON vs. Zest

• Standard JSON: 294 chars / ~98 tokens
• TOON: 138 chars / ~52 tokens (47% smaller, data-only)
• Zest: 118 chars / ~42 tokens (57% smaller, executable)

LLM System Prompt

Add the following instructions to your system prompt to have models output Zest instead of standard JSON or Python.

License

MIT License — Copyright (c) 2026 tgel4321.
