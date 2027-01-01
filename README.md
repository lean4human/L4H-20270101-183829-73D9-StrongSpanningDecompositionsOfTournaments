# Strong spanning decompositions of tournaments

## Original statement

Let $k\ge 1$ be an integer. If a tournament remains strongly connected after deleting any set of fewer than $k$ arcs, can its arcs be partitioned into $k$ classes, each forming a strongly connected spanning subdigraph?

## Source or original work

Jørgen Bang-Jensen and Anders Yeo posed the conjecture. Zhou, Bang-Jensen and Gao proved it at sufficiently large orders for each fixed number of parts. Bang-Jensen, Jian, Lu and Wang require three times the arc connectivity for general digraphs. The cited Open Math Agents file by @rongou credits @LAPRAI for the statement and @kaitsbox37-pixel for the reduction. Its example has exactly two color classes. This submission extends that encoding to a variable number of classes.

## Definitions and assumptions

A tournament is a finite loopless directed graph with exactly one arc between each pair of distinct vertices. Strong connectivity means every vertex can reach every other by directed paths. A spanning subdigraph keeps all vertices.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Decomposing k-arc-strong tournament into k spanning strong digraphs

https://www.openproblemgarden.org/op/decomposing_k_arc_strong_tournament_into_k_spanning_strong_digraphs

Paper 6b28801800602689732f4cdc / 8 / root

SHA-256: 1cc403487008a6e22e04fe30ff88edcbd9a2dbc0faa2cf2375c09c068acde7c4

Open Problem Garden 47651, opening conjecture

Conjecture Every k-arc-strong tournament decomposes into k spanning strong digraphs.
