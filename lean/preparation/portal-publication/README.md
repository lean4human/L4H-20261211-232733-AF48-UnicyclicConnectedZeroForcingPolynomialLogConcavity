# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Log-concavity of the connected zero forcing polynomial of a unicyclic graph

## Original statement

    Let $G$ be a finite unicyclic graph. For each $k\ge 0$, let $a_k(G)$ count the $k$-element vertex sets that induce a connected subgraph and can color the entire graph by zero forcing. Its connected zero forcing polynomial is
    $$
    Z_C^G(x)=\sum_{k=0}^{|V(G)|} a_k(G)x^k .
    $$
    Is $Z_C^G(x)$ log-concave for every such graph? Equivalently, does every such graph satisfy
    $$
    a_k(G)^2\ge a_{k-1}(G)a_{k+1}(G)
    \qquad \text{for every integer } k\ge 1?
    $$

## Source or original work

    Sanjay Mukherjee and Papi Ray, On the connected zero forcing polynomial of finite trees, arXiv preprint, version two, 2026. Section Six, Problem Six dot Two, second sentence, printed page twenty-five.

## Definitions and assumptions

    A unicyclic graph is a connected simple undirected graph with exactly one simple cycle. Traversals that differ by starting point or direction represent the same cycle. Starting with precisely the vertices in $S$ colored, a colored vertex with exactly one uncolored neighbor may color that neighbor. The connectivity condition applies to the subgraph induced by the initial set $S$. Coefficients in degrees above $|V(G)|$ are zero.
