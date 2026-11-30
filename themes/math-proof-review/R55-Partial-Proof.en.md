# Partial Results Toward an Upper Bound for the Ramsey Number R(5,5)

**A neighborhood decomposition on 45 vertices and exclusion of counterexamples under fixed conditions**

Masao Takeuchi (Masao Gate Labs)  
Japanese manuscript v0.1.5, November 30, 2026 (JST) · English translation, December 1, 2026 (JST)

[Japanese source PDF](editions/MGL_Ramsey_R55_Partial_Proof_v0_1_5_20261130.pdf) · [Round 413 internal technical review](R55-Round413-Technical-Review.en.md)

## Abstract

We study red–blue edge colorings of the complete graph on 45 vertices that avoid monochromatic copies of $K_5$. Known upper bounds on the number of edges in color neighborhoods and a double count of triangles yield two cases covering all candidate colorings. Two implementations exhaustively check the Cayley colorings. When every vertex has degree 22 in each color and the two roots satisfy the specified conditions, a computational proof rules out the branch in which their common blue neighborhood $U$ has at most five blue edges. For six blue edges, the finalized Round 413 ledger excludes 257 of 462 parent cases. In the three settings $(78,2)$, $(90,2)$, and $(90,5)$, the number of blue edges in $U$ lies between seven and nine. The general upper bound of 45 remains open in this work.

## 1. Problem and notation

A $(5,5)$-coloring on $n$ vertices is a red–blue coloring of the edges of $K_n$ with neither a red nor a blue $K_5$. The Ramsey number $R(5,5)$ is the least $n$ for which no such coloring exists. Our goal, $R(5,5)\le 45$, is equivalent to showing that there is no $(5,5)$-coloring on 45 vertices.

Exoo's construction on 42 vertices and Angeltveit and McKay's exclusion on 46 vertices give the published bounds $43\le R(5,5)\le 46$ used here. [1, 2]

For a color $c\in\{R,B\}$, let $N_c(v)$ be the color-$c$ neighborhood of $v$ and let $t_c(v)=e_c(N_c(v))$ count its internal edges of color $c$. For disjoint sets $P,Q$, let $e_c(P,Q)$ count edges of color $c$ between them. Write $\mathcal R(s,t,n)$ for the family of graphs on $n$ vertices with no $K_s$ and no independent set of size $t$.

The computational propositions are accompanied by reproducibility data and certificates. Section 7 describes the conditions for each computation, the records used to check coverage, and the scope of reruns.

### Research roles and AI use

| Role | Attribution |
| --- | --- |
| Research organization | Masao Gate Labs |
| Research lead (orchestrator) | Masao Takeuchi |
| AI implementation | OpenAI Codex (model used: GPT-6.2 Sol) |

In Round 413, Codex checked the fixed set of cases, ran SAT on the 79 groups awaiting verification and generated DRAT certificates, managed the verification runs, applied and read back the finalized ledger, and revised the manuscript. TRACE-GATE and DRAT-trim independently checked the certificates. The review used the receipts for individual groups and the readback record of the finalized ledger. [13]

## 2. A neighborhood decomposition covering all 45-vertex candidates

**Lemma 1 (Case split by the number of edges in a neighborhood).** Exactly one of the following holds in any $(5,5)$-coloring on 45 vertices.

1. Some $v,c$ satisfy $t_c(v)\ge E_k-3$, where $k=|N_c(v)|$.
2. Every vertex has degree 22 in each color, and $t_c(v)=110$ in all 90 color neighborhoods.

Here $E_k$ is the maximum number of edges in $\mathcal R(4,5,k)$. The values below come from Appendix Table 1 of [2].

| Neighborhood order $k$ | 20 | 21 | 22 | 23 | 24 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Maximum $E_k$ | 100 | 107 | 114 | 122 | 132 |
| Threshold $E_k-3$ in case 1 | 97 | 104 | 111 | 119 | 129 |

**Proof.** The color-$c$ graph on a color-$c$ neighborhood contains neither a $K_4$ nor an independent set of size five. Adding $v$ to the former gives a color-$c$ $K_5$, and the latter gives a $K_5$ in the other color. The known value $R(4,5)=25$ bounds the size of each color neighborhood by 24. Since the two degrees sum to 44, the red degree $d(v)$ lies between 20 and 24. [2, 5]

Let $M$ count monochromatic triangles. The number of choices of two incident edges of different colors at $v$ is $d(v)(44-d(v))$. Each nonmonochromatic triangle is counted at two vertices. Together with $\sum_{v,c}t_c(v)=3M$, this gives

$$
M=\binom{45}{3}-\frac12\sum_v d(v)(44-d(v)). \qquad (1)
$$

$$
\sum_{v,c} t_c(v)=9900+\frac32\sum_v(d(v)-22)^2. \qquad (2)
$$

Let $D$ be the sum of the deficits $E_{|N_c(v)|}-t_c(v)$ over the 90 color neighborhoods. Then

$$
D=360-2n_{20,24}-\frac12n_{21,23}, \qquad (3)
$$

where $n_{i,j}$ counts vertices whose red degree is either $i$ or $j$. Indeed, by (2), the contribution $E_d+E_{44-d}-220-\tfrac32(d-22)^2$ for $d=20,21,22,23,24$ is $6,\tfrac{15}{2},8,\tfrac{15}{2},6$, respectively.

If case 1 fails, every deficit is at least four, so $D\ge360$. Equation (3) forces $d(v)=22$ for all $v$ and $D=360$. Every deficit is therefore exactly four, giving $t_c(v)=110$. Conversely, $110<E_{22}-3=111$, so case 2 excludes case 1. $\square$

## 3. Exhaustive check of Cayley colorings on 45 vertices

**Computational Proposition 2 (Exclusion of Cayley colorings).** Let $G$ be a group of order 45, and color the undirected edge $\{x,y\}$ according to the difference $x^{-1}y$. No such Cayley coloring is a $(5,5)$-coloring.

**Proof.** The number of Sylow subgroups of order 5 divides 9 and is congruent to 1 modulo 5. The number of Sylow subgroups of order 9 divides 5 and is congruent to 1 modulo 3. Both numbers are therefore one. The two subgroups are normal and intersect trivially, so they commute elementwise and their product is all of $G$. A group of order nine is either $C_9$ or $C_3\times C_3$. Thus $G$ is either $C_{45}$ or $C_3\times C_3\times C_5$.

For undirected edges, each pair $\{s,s^{-1}\}$ forms a single difference class. The group has odd order, so its 44 nonidentity elements form 22 such pairs. Color exchange preserves the property under test. We fix one pair to be red and check all $2^{21}$ assignments to the remaining pairs for each group. Left translation preserves differences, so it suffices to test five-vertex sets containing the identity for a monochromatic $K_5$.

Implementation A enumerated all $\binom{44}{4}=135{,}751$ five-vertex sets containing the identity. For each set, it encoded the difference classes of its ten edges as a bit set $D$. If $S$ is the set of red classes and $\overline S$ its complement, a red $K_5$ exists exactly when some $D\subseteq S$, and a blue $K_5$ exists exactly when some $D\subseteq\overline S$. Implementation B constructed edge orbits by translation independently of those bit sets and directly searched the red and blue neighborhoods of the identity for a $K_4$ in the corresponding color. [5]

| Group | Colorings tested | $K_5$ in exactly one color | $K_5$ in both colors | $(5,5)$-colorings |
| --- | ---: | ---: | ---: | ---: |
| $C_{45}$ | 2,097,152 | 748,398 | 1,348,754 | 0 |
| $C_3\times C_3\times C_5$ | 2,097,152 | 635,271 | 1,461,881 | 0 |

The implementations gave the same counts. While preparing the manuscript, we ran the Round 1 reproduction command and checked that both outputs agreed with the original record. $\square$

There are also partial exclusions for color-preserving automorphisms of order three in case 2 of Lemma 1. Round 5 excluded 15 and 18 fixed points, leaving only zero fixed points if such an automorphism exists in the regular case with 110 edges in each color neighborhood. Work through Round 19 further restricted the fixed-point-free case. The nonexistence of colorings in case 2 as a whole remains unresolved. [6]

## 4. Necessary conditions with two fixed roots

From here on, assume a $(5,5)$-coloring on 45 vertices with degree 22 in each color. The red neighborhood $A$ of a vertex $v$ is isomorphic to row 78 or row 90 of the published catalog of graphs on 22 vertices with 114 edges. Row numbers use the one-based order in the distributed file `r4522.114.g6`. Set $B=N_B(v)$, and impose the condition that a vertex $b\in B$ has exactly seven red edges to $A$. [2, 3, 7]

| Set | Definition using the colors of edges from $b$ | Vertices |
| --- | --- | ---: |
| $X$ | $A\cap N_R(b)$ | 7 |
| $Y$ | $A\cap N_B(b)$ | 15 |
| $W$ | $(B\setminus\{b\})\cap N_R(b)$ | 15 |
| $U$ | $(B\setminus\{b\})\cap N_B(b)$ | 6 |

Put $H=N_R(b)=X\cup W$. Neither $Y$ nor $W$ contains a monochromatic $K_4$. For each of the two colors, one of $v,b$ is adjacent in that color to every vertex of the set. A blue triangle in $U$ gives a blue $K_5$ with $v,b$, and a red $K_5$ in $U$ is also forbidden.

The number $t=e_B(U)$ of blue edges is at most nine. Indeed, the blue degrees of the endpoints of any blue edge in $U$ sum to at most six. Summing over edges gives $\sum_i d_i^2\le6t$, and $(\sum_i d_i)^2\le6\sum_i d_i^2$ with $\sum_i d_i=2t$ gives the bound. For $t=0$ or $1$, removing at most one vertex to eliminate any blue edge leaves a red $K_5$.

The set $X$ meets every blue $K_4$ in $A$. Otherwise, a blue $K_4$ in $Y$ gives a blue $K_5$ with $b$. Classifying the seven-vertex sets under color-preserving automorphisms of $A$ gives five representatives from 20 sets for row 78, and six from 24 sets for row 90. By Round 29, we had also shown that with this condition on $A$, each vertex of $B$ has at least seven red edges to $A$. This supplies the lower bound on red connections used in subsequent calculations. [7]

**Lemma 3 (Edge counts from regularity).** Write $w=e_B(W)$, $q=e_B(Y,U)$, and $h=e_R(H)$. Then

$$
h=214-e_B(Y)-t-q,\qquad 106\le h\le114. \qquad (4)
$$

$$
e_B(W,U)=100-t-w,\qquad e_B(A,U)=20-t+w. \qquad (5)
$$

**Proof.** At any vertex, write $a$ and $a'$ for the numbers of red edges within its red and blue neighborhoods, respectively, and $s$ for the number of red edges between the neighborhoods. Each neighborhood has 22 vertices. Summing red degrees yields $2a+s=22^2-22$ and $2a'+s=22^2$, so $a'=a+11$. Thus the number of red edges in the red neighborhood plus the number of blue edges in the blue neighborhood is $\binom{22}{2}-11=220$.

The number of blue edges in $N_B(b)=\{v\}\cup Y\cup U$ is $e_B(Y)+6+t+q$. The bound of 114 for each color neighborhood and the sum of 220 give (4). The number of blue edges in $B=\{b\}\cup W\cup U$ is $220-114=106$, and its terms are $6+w+t+e_B(W,U)$. Finally, the total blue degree over $U$ is $6\cdot22=12+2t+e_B(W,U)+e_B(A,U)$. These identities give (5). $\square$

## 5. At most five blue edges in the common blue neighborhood

**Computational Proposition 4 (Exclusion with fixed roots).** If a $(5,5)$-coloring on 45 vertices satisfies Section 4, then $6\le e_B(U)\le9$.

**Proof.** Section 4 excludes $t=0,1$ and gives $t\le9$. For $2\le t\le5$, we enumerate blue connections between $Y$ and $U$ for each type of $U$. The blue neighborhood $P_i$ of each $u_i\in U$ within $Y$ contains no blue triangle. Since $Y$ contains no red $K_4$ and $R(3,4)\le9$, we have $|P_i|\le8$. If $u_i,u_j$ are joined by a blue edge, $P_i\cap P_j$ has no blue edge. The common red neighborhood of a red $j$-clique in $U$, for $j=2,3,4$, contains no red $(5-j)$-clique. The resulting connection tables give an upper bound on $q=\sum_i|P_i|$. By (4), the required lower bound is $100-e_B(Y)-t$. [7]

- **$t=2,3$.** Round 30 excluded 40 of the 44 pairs $(X,U)$ by conditions on $Y$. The remaining four pairs forced $q=45$ and $h=114$. Gluing with the 114-edge catalog and enumerating connections between $W$ and $U$ reduced these to eight groups. Each failed the conditions for extension to 45 vertices.
- **$t=4$.** Round 31 examined 66 pairs and excluded 32 that could not reach the required lower bound. The other 34 had $h\in\{113,114\}$. We enumerated all gluings from the published catalogs in which $A$ and $H$ agree in color on $X$. The candidates meeting the connection conditions formed 210 groups, none of which extended to 45 vertices.
- **$t=5$.** Round 32 examined 88 pairs and obtained $h\ge112$. It excluded all 1,911 registered groups with $h=113$ or $114$. For $h=112$, four of 12 cases were excluded by necessary conditions on 30 vertices. Table 1 gives the handling of all groups in the remaining eight settings.

| Blue edges $w$ in $W$ | Types in the 15-vertex catalog | Exclusion of the eight remaining settings with $t=5$, $h=112$ |
| ---: | ---: | --- |
| 50 | 13 | Round 33 (38 groups tested for extension) |
| 51 | 96 | Rounds 34 and 35 (482 registered groups) |
| 52 | 211 | 1,688 groups excluded by Round 122 |
| 53 | 211 | 1,688 groups excluded by Round 227 |
| 54 | 96 | 768 groups excluded by Round 319 |
| 55 | 13 | 104 groups excluded by Round 345 |

*Table 1. All 640 types in the catalog $\mathcal R(4,4,15)$, by number of blue edges. Each group represents candidates sharing a shape or connection conditions.* [3, 8, 9]

In the notation $(A,X,U,q)$, the eight settings with $h=112$ are $(78,1,u,45)$ and $(78,4,61,44)$ for row 78, and $(90,4,u,45)$ and $(90,1,61,44)$ for row 90, where $u\in\{61,110,122\}$. Every $W$ lies in one of the rows of Table 1. The closure records for those rows cover all eight settings and exclude $t=2,3,4,5$. Section 7 explains how gluing coverage and unsatisfiability checking support this conclusion. $\square$

## 6. Finalized results for six blue edges

For $t=6$, choose six of the 15 edges on the six vertices of $U$, forbid blue triangles and red copies of $K_5$, and classify the results up to isomorphism. This gives seven types. Encode blue edges as bit masks in lexicographic edge order and represent each type by the minimum mask in its isomorphism class. The seven representatives are 126, 238, 246, 693, 700, 922, and 1880. The parent case key is $(A,X,U,w)$. The 11 representatives of $X$, seven types of $U$, and values $w=50,\ldots,55$ give $11\cdot7\cdot6=462$ parent cases. In Round 346, the 30-vertex necessary conditions were satisfiable in all 462 cases. Starting in Round 348, we split the cases further by the red-edge count $h$ in $H$. [10]

| Blue edges $w$ in $W$ | Parent cases | Excluded | Open |
| ---: | ---: | ---: | ---: |
| 50 | 77 | 77 | 0 |
| 51 | 77 | 25 | 52 |
| 52 | 77 | 24 | 53 |
| 53 | 77 | 24 | 53 |
| 54 | 77 | 30 | 47 |
| 55 | 77 | 77 | 0 |
| Total | 462 | 257 | 205 |

*Table 2. Recount of the cumulative Round 413 ledger. The parent cases are those with the fixed conditions of Section 4 and $t=6$.* [13]

Round 413 added one excluded parent to the 256 excluded by Round 412, giving 257 excluded and 205 open, as shown in Table 2. [11, 13]

**Corollary 5 (Blue-edge count in three settings).** Suppose a 45-vertex $(5,5)$-coloring satisfies Section 4 and the pair of the catalog row of $A$ and representative number of $X$ is $(78,2)$, $(90,2)$, or $(90,5)$. Then $7\le t\le9$.

**Proof.** For each setting, the seven types of $U$ at $t=6$ and the six values $w=50,51,52,53,54,55$ give 42 parent cases, all excluded in the cumulative ledger. [11, 13] Combine this with Computational Proposition 4. $\square$

### 6.1. Finalizing Round 413

The 96 groups of `a90-x1-u126-wb54-hr112` consist of 17 groups from the saved checkpoint, nine added individually, and 70 processed in a continuous run. We cross-checked the receipts for CNF regeneration and comparison and for independent DRAT verification under the same plan. We applied the TRACE-GATE ledger proposal and read back the ledger, confirming the exclusion of the corresponding parent case. [13]

The alternate certificate for `w009` is retained as additional evidence for the same CNF. It counts as one group.

### 6.2. What remains for the upper bound of 45

Under Section 4 and $t=6$, each of the 205 open parent cases has one child case left, with $h=112$. For type 126 of $U$ and $w=54$, nine of the 11 settings are excluded. The two open cases are `a78-x1-u126-wb54-hr112` and `a90-x4-u126-wb54-hr112`. [13]

The cases $t=7,8,9$ are outside this ledger's scope. For the general upper bound of 45, case 1 of Lemma 1 requires establishing coverage of the candidates with other edge counts, degrees, catalog rows, and root connection conditions. Case 2 requires excluding the remaining candidates, including those without an assumed symmetry.

## 7. Checking and reproducing the computational proofs

### 7.1. The roles of the formulas and exhaustive enumeration

Consider an arbitrary 45-vertex coloring satisfying the conditions of a branch. Coverage of the enumeration places it in at least one enumerated group. If the group is split, it also lies in at least one child group. Relabel vertices to match the chosen representative. For a 30-vertex CNF, restrict the coloring to the corresponding vertices. With suitable values for the auxiliary variables, the resulting edge-color assignment satisfies all clauses of the corresponding CNF. For every group whose candidate set is not already empty by local conditions, unsatisfiability of its CNF then rules out any coloring in the branch.

For example, let $x_{ij}=1$ denote a red edge. To forbid red and blue copies of $K_5$, impose the following for each five-vertex set $S$.

$$
\left(\bigvee_{\{i,j\}\in\binom{S}{2}}\neg x_{ij}\right)
\;\wedge\;
\left(\bigvee_{\{i,j\}\in\binom{S}{2}} x_{ij}\right). \qquad (6)
$$

The 45-vertex formulas additionally impose $\sum_{j\ne i}x_{ij}=22$, fixed edge colors, and connection-table constraints. The 30-vertex formulas restrict to $A\cup U\cup\{v,b\}$ and add necessary degree and edge-count conditions for extension outside that set. For example, every $u\in U$ must satisfy $d_B(u,A)=20-d_B(u,U)-d_B(u,W)$. If a 30-vertex formula is satisfiable, extension to 45 vertices is checked separately.

To check coverage, we use the complete local graph catalogs, connection tables, isomorphism representatives, and correspondence of group IDs. For example, in the main extension checks for $t=5$, representatives for the $Y,U$ table can be chosen using color-preserving permutations of $U$, and representatives for the $W,U$ table can then be chosen using color-preserving permutations of $W$. The latter do not change the selected $Y,U$ connections. With projection or a CNF encoding of a connection table, exclusion requires that the table retain a representative of every candidate. In parts of Rounds 122 and 227, we additionally checked that the clauses encoding multi-valued decision diagrams represented the original allowed tables. [7, 9]

Verification of a DRAT certificate establishes unsatisfiability of its corresponding CNF. Coverage and CNF generation require separate checks. In the Round 412 reproduction, a separate implementation checks the forbidden clauses over all $\binom{45}{5}=1{,}221{,}759$ sets of five vertices. The reproduction also compares the regenerated CNF and independently checks the DRAT certificate. Hashes identify the inputs and outputs being compared. [4, 11, 12]

### 7.2. Reproduction entry points

| Scope | Entry point and checks |
| --- | --- |
| Cayley colorings | Run `bash reproduce.sh` from Round 1. Rerun both implementations and compare them with the original record. [5] |
| Exclusion with fixed roots | Use `validate.sh` from Rounds 30–32 and the original Rounds 33–35 records. The terminal ledgers and evidence indexes for Rounds 122, 227, 319, and 345 document the closure of the eight fixed settings. [7, 8, 9] |
| Round 412 | See `root_ledger.jsonl`, `proof_index.json`, and `prior_indexes.json`. The independent verification package's `init-replay` command covers the seven new groups. [11, 12] |
| Round 413 saved checkpoint | See the saved-checkpoint index in `reference/` in the independent verification package. Compare group IDs and the SHA-256 values of the five volumes. [12] |

The following example rechecks the seven new Round 412 groups in a separate Linux workspace after extracting the independent verification package. Compare the resulting proposed ledger hash with the finalized ledger hash below. [12]

```bash
./run.sh init-replay /absolute/path/r412-replay
./run.sh check /absolute/path/r412-replay --seconds 7200 --max-groups 7 --workers 3
./run.sh status /absolute/path/r412-replay
```

## Materials and verification scope

For the initial manuscript, we reran the two Round 1 implementations, re-enumerated the seven types with $t=6$, and recounted results from Rounds 32, 122, 227, 319, 345, 346, and 412. In Round 209, `c03-w383` passed CNF and DRAT rechecking, as did `a78-x4-u126-wb54-hr112-w574` in Round 412. [12]

The additional review cross-checked the seven new Round 412 groups against the independent verification records and reran three of them. It cross-checked the other 89 groups against the original Round 410 and 411 indexes.

In Round 413 we combined the independent verification receipts for 17, nine, and 70 groups and checked them against the proof archives for all 96 groups. We read back the finalized ledger with 257 excluded and 205 open cases, and confirmed that all 42 cases in each of the three Corollary 5 settings had been excluded. [13]

The exclusion with fixed roots depends on completeness of the published catalogs and on the enumeration and proof records for the relevant rounds. This section and Section 6.1 describe the scope of rechecking.

The SHA-256 values for the finalized Round 412 archive and cumulative ledger are as follows.

```text
Final archive
aa8504629a660486fc0f79ab312bca1fc5433a4b153b78a1f71b16fa9d4334e4
root_ledger.jsonl
128b08ae95f2abcf58545db9d17de3c9edbee015a935780b1fde54592c249bfb
```

### Published references

**[1]** G. Exoo, “A lower bound for r(5, 5),” *Journal of Graph Theory* 13 (1989), 97–98. [Published article](https://doi.org/10.1002/jgt.3190130113).

**[2]** V. Angeltveit and B. D. McKay, “$R(5,5)\le46$,” *Journal of Graph Theory* 112 (2026), 198–208. [Published article](https://doi.org/10.1002/jgt.70029) · [Full text and Appendix Table 1](https://arxiv.org/html/2409.15709v2).

**[3]** B. D. McKay, [Ramsey Graphs](https://users.cecs.anu.edu.au/~bdm/data/ramsey.html). Public graph catalogs.

**[4]** N. Wetzler, M. J. H. Heule, and W. A. Hunt Jr., “DRAT-trim: Efficient Checking and Trimming Using Expressive Clausal Proofs,” *SAT* (2014), 422–429. [Published article](https://doi.org/10.1007/978-3-319-09284-3_31).

### Masao Gate Labs computational records, 2026

**[5]** Cayley colorings and neighborhood decomposition. Round 1, proof and reproduction code.

**[6]** Symmetry in the regular case with 110 edges per color neighborhood. Rounds 5 and 19.

**[7]** Red connection counts and local enumeration. Rounds 29–32.

**[8]** $t=5$, with 50 or 51 blue edges in $W$. Rounds 33–35.

**[9]** Completion of $t=5$ for 52–55 blue edges in $W$. Rounds 122, 227, 319, and 345.

**[10]** Parent and child cases at $t=6$. Rounds 346 and 348.

**[11]** Finalized Round 412 ledger, evidence indexes, and status record.

**[12]** Independent verification package, Round 413 saved-checkpoint index, migration test, and working ledger update record.

**[13]** Finalized Round 413 ledger, proof index for 96 groups, and TRACE-GATE integration record.

```text
MGL_Ramsey_R55_Round413_Long_Final_20261130.zip
cee4ddbffe3eebdd10e861cde2e26d355b835ce68006564ebe03c2b270ad9983
root_ledger.jsonl
449042cc4a41a39235fbf90536d779ebb6e845475114aeac17c60950f0b772a2
```
