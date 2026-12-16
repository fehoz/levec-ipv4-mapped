# levec-ipv4-mapped design notes

These design notes explain why levec-ipv4-mapped keeps its ipv4 mapped report sorted, small and free of runtime dependencies.

Goals: ipv4 mapped for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Leading zeros in dotted IPv4 are octal to some libraries, so the parser treats that case explicitly.
