# jenaf design notes

These design notes explain why jenaf keeps its entity sort report sorted, small and free of runtime dependencies.

Goal: entity sort for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
