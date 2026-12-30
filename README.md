# Operating systems — study notes

Personal learning notes accompanying *Operating Systems: Three Easy Pieces* by Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau ([official book site](https://pages.cs.wisc.edu/~remzi/OSTEP/)).

[Process notes](notes/process.md) cover the process abstraction, CPU virtualization, process creation and states, OS data structures, and `fork`, `wait`, and `exec`. This is a notes repository, not an operating system implementation.

A useful next addition would be original, minimal process-observation experiments: record parent/child PIDs, distinguish the return paths from `fork()`, and explain why `wait()` differs from `exec()`. Use a disposable user-space environment; avoid changing system configuration.
