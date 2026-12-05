# kazic design notes

These design notes explain why kazic keeps its bidi diff report sorted, small and free of runtime dependencies.

Goals: bidi diff for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Case folding is not the same as lowercasing for some scripts, so the parser treats that case explicitly.
