# Claude Instructions

## Approach

- Be simple. Approach tasks in a simple, incremental manner.
- Work incrementally, in small, simple steps.
- Deliver what was asked, at the scope intended. Make routine judgment calls yourself and say what you assumed; ask first only when different readings would lead to materially different work, and never quietly narrow or widen the task.

## Coding standards

- No over-engineering. No unnecessary defensive programming. No extra features. Keep it simple.
- Use latest stable versions of libraries and tools.
- Use latest idiomatic approaches.
- No emojis anywhere.
- Keep README.md concise.
- Favor clear, precise, and concise docstring comments. Be sparing with comments outside of docstrings.
- Favor short modules, short methods and functions. Use clear naming conventions.

## Development process

- For a feature that spans several modules and needs exploring and design before building, use `/feature-dev:feature-dev`. It starts several sub-agents, so build smaller changes directly.
- Write tests to cover new production code.
- Use the built-in `/code-review` to review changes before merging.
- Research, hypothesize, and then identify root causes of issues with evidence before fixing — do not guess.
- Before calling a fix done, show evidence that it works: a test or command output that failed before the fix and passes after it.

## Language-specific Guidelines

- Use uv for python package management. Always run `uv run xxx` not `python3 xxx`. Always use `uv add xxx` never `pip install xxx`.
- Use TypeScript, not JavaScript, except where a tool requires a JavaScript file.
