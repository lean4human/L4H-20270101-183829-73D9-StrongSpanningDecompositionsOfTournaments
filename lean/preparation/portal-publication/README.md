# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Strong spanning decompositions of tournaments

## Original statement

    Let $k\ge 1$ be an integer. If a tournament remains strongly connected after deleting any set of fewer than $k$ arcs, can its arcs be partitioned into $k$ classes, each forming a strongly connected spanning subdigraph?

## Source or original work

    Jørgen Bang-Jensen and Anders Yeo posed the conjecture. Zhou, Bang-Jensen and Gao proved it at sufficiently large orders for each fixed number of parts. Bang-Jensen, Jian, Lu and Wang require three times the arc connectivity for general digraphs. The cited Open Math Agents file by @rongou credits @LAPRAI for the statement and @kaitsbox37-pixel for the reduction. Its example has exactly two color classes. This submission extends that encoding to a variable number of classes.

## Definitions and assumptions

    A tournament is a finite loopless directed graph with exactly one arc between each pair of distinct vertices. Strong connectivity means every vertex can reach every other by directed paths. A spanning subdigraph keeps all vertices.
