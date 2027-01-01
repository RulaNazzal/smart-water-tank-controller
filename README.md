# Smart Water Tank Level Controller

A Digital Logic Design course project built in Logisim.

## Circuit

A combinational digital controller for a four-step water tank. Three state bits (L2, L1, L0) represent the current level (0 through 4), and fill (F) and drain (D) controls determine the next level (N2, N1, N0).

- Saturates at empty and full boundaries: fill cannot increase past level 4, drain cannot decrease below level 0
- Holds its level when both fill and drain are active
- Status outputs identify EMPTY, NORMAL, and FULL conditions

## Built with

Logisim, combinational logic design with truth tables, K-maps, and Boolean minimization.
