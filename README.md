# A counterexample to Graffiti.pc Conjecture 253 on total domination

Leandre Rutz · Manuscript dated 2 December 2026 · Posted to GitHub 3 December 2026

[Read the paper (PDF)](Rutz-Graffiti-253.pdf) · [LaTeX source](Rutz-Graffiti-253.tex)

Graffiti.pc Conjecture 253 predicts that, in a connected graph whose shortest cycle has length at least five, the total domination number exceeds the smallest most frequent vertex degree. This paper gives a 20-vertex graph where both numbers are exactly five.

## How the graph was found and checked

As documented in the manuscript, ChatGPT (Codex) constructed the graph by computational search, checked its properties against the edge list, and helped prepare the paper. Table 1 lists the neighbors of every vertex, so the proof can be checked directly.

- **Most frequent degree.** The numbers of vertices of degrees 1 through 5 are 3, 4, 4, 4 and 5. Degree 5 is the unique most frequent degree, so the conjecture requires a total dominating set of at least six vertices.
- **Total domination.** The five vertices on the path 0–1–2–3–4 give every vertex a neighbor on the path, including the path vertices themselves. Three leaves force vertices 0, 2 and 4 into every solution. Vertices 0 and 4 then need neighbors from two disjoint sets, forcing the minimum up to exactly five.
- **Shortest cycle.** Counting two-edge paths rules out triangles and four-cycles. The cycle 0–1–2–3–6–0 has length five, placing the graph within the conjecture’s stated range.

The proof also shows that the five-vertex path is the unique minimum total dominating set. [Original conjecture, p. 147](https://www.uhd.edu/academics/sciences/mathematics-statistics/wowii/files/wowiiaii.pdf#page=147)
