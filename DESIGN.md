# turop-link-rel-tool design notes

These design notes explain why turop-link-rel-tool keeps its link rel report sorted, small and free of runtime dependencies.

Goal: link rel for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Relative links resolve against the base element when one is present, so this case is handled explicitly.
