# Masao Gate Labs Internal Technical Review

**Partial results toward an upper bound for the Ramsey number R(5,5), Round 413**

Masao Gate Labs · Japanese review v0.1.1, consolidated November 30, 2026 (JST) · English translation, December 1, 2026 (JST)

[Japanese source PDF](editions/MGL_Ramsey_R55_Round413_Technical_Review_v0_1_1_ja_20261130.pdf) · [Partial proof, English translation](R55-Partial-Proof.en.md)

## Review outcome

**The MGL internal technical review supports Corollary 5 and Section 6.1 of partial proof v0.1.5 within the scope stated below.** The independent verification records for 96 groups confirm that the corresponding parent case was excluded in Round 413. In the three specified settings, the common blue neighborhood $U$ has between seven and nine blue edges.

| Review record | Details |
| --- | --- |
| Research organization | Masao Gate Labs |
| Research lead (orchestrator) | Masao Takeuchi |
| AI technical review | OpenAI Codex (model used: GPT-6.2 Sol) |
| Independent certificate checking | TRACE-GATE / DRAT-trim |
| Manuscript reviewed | Partial Results Toward an Upper Bound for the Ramsey Number R(5,5), v0.1.5 |
| Verification environments | Independent verification records: WSL2 and Ubuntu 24.04. Readback and independent recount for this review: Windows and Python 3.12.14. |

**Fixed conditions.** Assume a red–blue coloring of the edges of the complete graph on 45 vertices, with no monochromatic $K_5$ and degree 22 in each color. The red neighborhood $A$ of a vertex $v$ is the 22-vertex, 114-edge graph in catalog row 78 or 90. A root $b$ is joined by a blue edge to $v$. Let $X$ be the seven vertices in $A$ joined to $b$ by red edges. Let $U$ be the six vertices joined by blue edges to both $v$ and $b$, and $W$ the 15 vertices joined by blue edges to $v$ and red edges to $b$. See Section 4 of the manuscript.

**Scope of the finding.** The verdict applies to Corollary 5 under these fixed conditions and to confirmation of the exclusion of child case `a90-x1-u126-wb54-hr112`. For the exclusion of at most five blue edges in Computational Proposition 4, the review relies on the finalized records of the earlier independent review.

**Verification procedure.** We used TRACE-GATE's independent verification receipts for CNF regeneration and the DRAT verdict recorded when each group was solved. For this review, we opened the seven finalized volumes and compared the proof archives and receipts for every group. We also reconstructed the set of parent cases, the changes in the finalized ledger, and the basis for Corollary 5 separately from the certificate checker.

**Finalized status.** Of the 462 parent cases with six blue edges in $U$, 257 are excluded and 205 remain open. For type 126 of $U$ and 54 blue edges in $W$, nine of 11 settings are excluded.

## Review sequence and responsibilities

At the request of research lead Masao Takeuchi, we fixed the set of groups to be checked and traced the proof records from MGL's Left-Brain Core, independently checked by TRACE-GATE, through the finalized ledger to the manuscript.

| Step | Scope checked | Finding or open work |
| --- | --- | --- |
| 01 | Determine the target cases from the catalogs for $A$, $X$, $U$, and $W$ and the fixed conditions. | Match 462 parent cases and 96 groups in the target child case. |
| 02 | Combine the independent verification receipts from 17 saved, nine individual, and 70 continuous-run groups under one plan. | Zero missing or duplicate group IDs. All 96 are recorded as `verified-unsat`. |
| 03 | Read back the TRACE-GATE proposal and the finalized archive applied in the research directory. | Readback passed. One parent case moved to excluded. |
| 04 | Compare Corollary 5, Table 2, and the open cases in Section 6 with the finalized ledger. | Supports Corollary 5. Two settings remain for type 126 of $U$ and 54 blue edges in $W$. |

### 01. Fixing the set of groups

**Question and assumptions.** A blue triangle in $U$ with the two roots would form a blue $K_5$. A red $K_5$ in $U$ is also forbidden. For six blue edges, we chose six of the 15 edges on six vertices, kept the graphs satisfying both conditions, and classified them up to vertex permutation.

**Checks and findings.** The seven representatives for $U$ are 126, 238, 246, 693, 700, 922, and 1880. For catalog row 78 of $A$, there are 20 sets $X$ and five representatives. For row 90, there are 24 sets and six representatives. All 640 rows of the published 15-vertex catalog for $W$ contain no monochromatic $K_4$, and their blue-edge counts are the six values from 50 to 55. The constructed set of $11\times7\times6=462$ keys matches the finalized ledger. There are 96 types of $W$ with 54 blue edges, and their group IDs match the set fixed by TRACE-GATE. Catalog completeness relies on public reference [3] in the manuscript.

### 02. Cross-checking the independent verification records

**Checks and findings.** The same plan SHA-256 covered the 17, nine, and 70 groups. For each group, we checked the SHA-256 of the proof archive, the identifiers of the CNF and DRAT files, and the status of the receipt. None of the 96 groups had a missing $K_5$-forbidding clause. The alternate `w009` DRAT certificate corresponds to the same CNF and was retained as additional evidence. The group was counted once.

**Continuous run.** During the run of 70 groups, a Windows state-file contention issue required one restart of the process manager. The run resumed with its saved proofs and in-flight work, and all 70 groups were handed over as verified.

### 03. Applying the finalized ledger and reading it back

**Question and assumptions.** In the finalized Round 412 ledger, the parent case `a90-x1-u126-wb54` had three child cases, with red-edge counts $h=112,113,114$. The only open child case was $h=112$. We checked whether the integrated TRACE-GATE result removed that child from the pending list and marked the corresponding parent excluded.

**Checks and findings.** We compared the pre-update ledger SHA-256 recorded in the TRACE-GATE proposal with the finalized Round 412 ledger. We read back the finalized Round 413 archive, its seven proof volumes, and the 96 receipts from the research directory. The post-update ledger SHA-256 matched the proposal. The difference was confined to the status and pending list in the relevant parent row. Earlier evidence indexes were carried forward.

| Scope | Finalized Round 412 ledger | Finalized Round 413 ledger |
| --- | --- | --- |
| All 462 parent cases with six blue edges in $U$ | 256 excluded, 206 open | 257 excluded, 205 open |
| The 11 settings with type 126 of $U$ and 54 blue edges in $W$ | Eight excluded, three open | Nine excluded, two open |

### 04. Corollary 5 and the open cases

**Argument.** Under Section 4, the manuscript's Computational Proposition 4 gives $6\le t\le9$, where $t$ counts blue edges in $U$. Since $U$ has no blue triangle, the blue degrees at the endpoints of any blue edge sum to at most six. Summing over blue edges bounds the sum of squared blue degrees by $6t$. By the Cauchy–Schwarz inequality and the degree sum $2t$, we get $4t^2\le36t$, hence $t\le9$. For each pair $(78,2)$, $(90,2)$, and $(90,5)$ of the catalog row of $A$ and the representative of $X$, the ledger excludes all 42 cases formed by the seven types of $U$ with $t=6$ and the six blue-edge counts in $W$. Therefore $7\le t\le9$.

**Applicability.** The exclusion of 42 cases in each of the three settings was already recorded in Round 412. The parent case newly excluded in Round 413 belongs to the pair $(90,1)$.

**Open cases.** For type 126 of $U$ and 54 blue edges in $W$, the two remaining child cases are `a78-x1-u126-wb54-hr112` and `a90-x4-u126-wb54-hr112`. Across the entire ledger for six blue edges in $U$, 205 parent cases remain open, each with one $h=112$ child case. An assessment of the general upper bound of 45 still requires examining the cases with seven, eight, or nine blue edges in $U$ and the candidates outside the fixed conditions of Section 4.

## What readers can check

| Scope | Method and inputs | Observed or expected result |
| --- | --- | --- |
| Proofs for the target child case | Match Round 413's `proof_index.json`, the seven proof volumes, and TRACE-GATE receipts by group ID and SHA-256. | All 96 groups are recorded as `verified-unsat`. The additional `w009` certificate corresponds to the same CNF. |
| Ledger difference | Compare `root_ledger.jsonl` from the finalized Round 412 and 413 archives using the example below. | 462 rows, one changed parent row, 257 excluded and 205 open. |
| Corollary 5 | Select settings $(78,2)$, $(90,2)$, and $(90,5)$ in the Round 413 ledger and count the 42 cases at $t=6$ for each setting. | Every case is `excluded`. Together with Computational Proposition 4, this gives $7\le t\le9$. |

### SHA-256 values of the materials checked

The manuscript hash identifies the Japanese PDF reviewed in the original report.

```text
Japanese manuscript PDF, v0.1.5
MGL_Ramsey_R55_Partial_Proof_v0_1_5_20261130.pdf
ef7c2f2e259013a415942c151f02c387aab3c159335399332b5c853c4fa13833
Round 412 root_ledger.jsonl
128b08ae95f2abcf58545db9d17de3c9edbee015a935780b1fde54592c249bfb
Finalized Round 413 archive
cee4ddbffe3eebdd10e861cde2e26d355b835ce68006564ebe03c2b270ad9983
Round 413 root_ledger.jsonl
449042cc4a41a39235fbf90536d779ebb6e845475114aeac17c60950f0b772a2
TRACE-GATE ledger_proposal.json
704c6f6a595a1863986ffa5209232a83f17dbb3cc120e0b5deb2c7b7133f0e11
```

### Quick check of the ledger difference

Run this Python 3 example in the directory containing the finalized Round 412 and Round 413 archives.

```python
from collections import Counter
from json import loads
from zipfile import ZipFile

def ledger(name):
    with ZipFile(name) as z:
        return {r["tag"]: r for r in
                map(loads, z.read("root_ledger.jsonl").splitlines())}

a = ledger("MGL_Ramsey_R55_Round412_Long_Final_20261128.zip")
b = ledger("MGL_Ramsey_R55_Round413_Long_Final_20261130.zip")
assert a.keys() == b.keys() and len(b) == 462
assert [k for k in a if a[k] != b[k]] == ["a90-x1-u126-wb54"]
assert Counter(r["status"] for r in b.values()) == {"excluded": 257, "open": 205}
```

Format reference: `Family266-v0.2.0-ja.pdf` (MGL technical review).
