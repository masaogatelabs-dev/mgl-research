# Mathematical Research and Proof Verification

[日本語](README.md) · **English**

Masao Gate Labs · Mathematics and AI-assisted review

<a name="ramsey-r55"></a>

## The Ramsey number R(5,5) — upper-bound search and partial proof

We investigate whether the edges of the complete graph on 45 vertices can be colored red and blue without a monochromatic complete graph on five vertices. Under fixed neighborhood conditions, we used computational proofs to rule out some configurations. The proof of the general upper bound of 45 is in progress.

| Document | English edition | Japanese source | Citation |
| --- | --- | --- | --- |
| Partial results toward an upper bound for the Ramsey number R(5,5), v0.1.5 | [Web](R55-Partial-Proof.en.md) · [A4 PDF](editions/R55-Partial-Proof-v0.1.5-en.pdf) | [PDF](editions/MGL_Ramsey_R55_Partial_Proof_v0_1_5_20261130.pdf) | [MGL-REF-018](../../citations/README.en.md#mgl-ref-018) |
| Round 413 MGL internal technical review, v0.1.1 | [Web](R55-Round413-Technical-Review.en.md) · [A4 PDF](editions/R55-Round413-Technical-Review-v0.1.1-en.pdf) | [PDF](editions/MGL_Ramsey_R55_Round413_Technical_Review_v0_1_1_ja_20261130.pdf) | [MGL-REF-019](../../citations/README.en.md#mgl-ref-019) |

The internal review covers Corollary 5 and Section 6.1 of the manuscript. The English editions were published on December 1, 2026 (JST).

### Round 413 verification data

[`w009` replay archive](https://github.com/masaogatelabs-dev/mgl-research/releases/download/r55-round413-verification/MGL_Ramsey_R55_Round413_w009_Direct_Check_20261201.zip) · [CNF inputs for all 96 groups (ZIP)](https://github.com/masaogatelabs-dev/mgl-research/releases/download/r55-round413-verification/MGL_Ramsey_R55_Round413_CNFs_96_20261201.zip) · [Replay instructions and SHA-256 checksums](https://github.com/masaogatelabs-dev/mgl-research/releases/tag/r55-round413-verification)

The `w009` archive includes the CNF and DRAT proof for one group and a Linux x86_64 checker. The 96-group archive contains the CNF inputs for the same child case, `a90-x1-u126-wb54-hr112`.

## About AI-assisted review

[Navier–Stokes technical review](NavierStokes-Technical-Review.en.md)

MGL's AI-assisted review uses AI to examine a manuscript's claims, assumptions, arguments, and supporting references, and to record the process and findings. Its ultimate goal is to review the entire target manuscript and assess the validity of each claim and proof.

While verification is in progress, we publish the scope checked so far, the parts still unchecked or undecided, and the reasons for holding a judgment open. These records support human reviewers in tracing the evidence and deciding where further examination or replication is needed.

The [citation catalogue](../../citations/README.en.md) identifies verification records by bibliographic ID, version, and pinned URL. Together with the review index and links to the original manuscripts in each record, it helps readers understand which manuscript and revision were examined, what was established within the checked scope, and what remains undecided.

The review index below lists MGL's technical reviews of mathematical manuscripts publicly released by OpenAI.

The review index identifies the formats available for each article, including web editions and printable A4 PDFs. It also links to the source manuscripts, verification scope, revision history, citations, and Lean materials corresponding to the manuscript.

Introduction updated 2026-12-01 JST

## Ask a question or make a proposal

Share questions or independent checks in the [T01 v0.1.1 discussion (MGL-MATH-001 and MGL-MATH-002)](https://github.com/masaogatelabs-dev/mgl-research/discussions/2). Use [Research Proposals](https://github.com/masaogatelabs-dev/mgl-research/discussions/categories/research-proposals) to suggest a manuscript for review or propose a collaboration. Posts in Japanese and English are welcome.

[Reproduce the Family 088 rational comparison](T01-rational-check.md) · [Report a publication correction](https://github.com/masaogatelabs-dev/mgl-research/issues/new?template=publication-correction.yml)

## Review index

| MGL review ID | OpenAI Family | Manuscript / pinned revision | Scope | Status | Lean materials | Verification record |
| --- | --- | --- | --- | --- | --- | --- |
| MGL-MATH-001 | 088 | [A product counterexample to the simplex maximum for projection-body volume](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/preprints/A-product-counterexample-to-the-simplex-maximum-for-projection-body-volume-September-24-2026/paper.pdf) | Rational comparison and extraction tests | Limited record published | [Formalization scope](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/lean/docs/088.md) | [T01 PDF v0.1.1](https://github.com/masaogatelabs-dev/mgl-research/blob/17ae9cb70ba781d99969a92ba46c7009a3f761f5/themes/math-proof-review/editions/T01-v0.1.1-en.pdf) · [Scope and history](T01.en.md#mgl-math-001) |
| MGL-MATH-002 | 353 | [A Smooth Nonquadratic Entire Affine Maximal Graph in Dimension Ten](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/preprints/Smooth-Nonquadratic-Affine-Maximal-Graph-in-Dimension-Ten-October-5-2026/affine-maximal-dimension-ten.pdf) | Extraction tests; whole proof unevaluated | Limited record published | Correspondence open | [T01 PDF v0.1.1](https://github.com/masaogatelabs-dev/mgl-research/blob/17ae9cb70ba781d99969a92ba46c7009a3f761f5/themes/math-proof-review/editions/T01-v0.1.1-en.pdf) · [Scope and history](T01.en.md#mgl-math-002) |
| MGL-MATH-003 | 173 | [A proof of Seymour’s second-neighborhood conjecture](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-proof-of-Seymours-second-neighborhood-conjecture-September-23-2026/paper.pdf) | Technical review of Theorem 1.1 and Corollaries 5.1 and 6.1 | Technical review record published | [OpenAI formalization scope](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/lean/docs/173.md) | [Web v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/140574b7c4bc1c54be98ce3c8443c48370b7790d/themes/math-proof-review/Family173.en.md) · [A4 PDF v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/140574b7c4bc1c54be98ce3c8443c48370b7790d/themes/math-proof-review/editions/Family173-v0.1.0-en.pdf) · [Citation](../../citations/README.en.md#mgl-ref-010) |
| MGL-MATH-004 | 156 | [A nine-dimensional counterexample to Borsuk’s covering assertion](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-nine-dimensional-counterexample-to-Borsuks-covering-assertion-September-23-2026/paper.pdf) | Theorem 1.1, Corollary 7.1, and reconstruction from four and five labels | Technical review record published | [OpenAI formalization scope](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/lean/docs/156.md) | [Web v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/Family156.en.md) · [A4 PDF v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/editions/Family156-v0.1.0-en.pdf) · [Citation](../../citations/README.en.md#mgl-ref-011) |
| MGL-MATH-005 | 161 | [A counterexample to Sidorenko’s conjecture](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-counterexample-to-Sidorenkos-conjecture-September-23-2026/paper.pdf) | Technical review of Theorem 1.1 and Corollaries 1.2 and 1.3 | Technical review record published | [OpenAI formalization scope](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/lean/docs/161.md) | [Web v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/Family161.en.md) · [A4 PDF v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/editions/Family161-v0.1.0-en.pdf) · [Citation](../../citations/README.en.md#mgl-ref-012) |
| MGL-MATH-006 | 162 | [Balanced counterexamples to Ryser’s conjecture at prime orders](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/preprints/Balanced-Counterexamples-to-Rysers-Conjecture-at-Prime-Orders-September-27-2026/paper.pdf) | Theorem 1.1 and Corollary 1.2, finite checks and general argument | Technical review record published | [OpenAI formalization scope](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/lean/docs/162.md) | [Web v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/Family162.en.md) · [A4 PDF v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/editions/Family162-v0.1.0-en.pdf) · [Citation](../../citations/README.en.md#mgl-ref-013) |
| MGL-MATH-007 | 181 | [A linear cycle-and-edge decomposition of every graph](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/preprints/A-linear-cycle-and-edge-decomposition-of-every-graph-September-24-2026/main.pdf) | Equation (3.6) in Lemma 3.1, MGL’s amendment, and two applications | Interim report published, pinned manuscript review on hold | [OpenAI formalization scope](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/lean/docs/181.md) | [Web v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/Family181.en.md) · [A4 PDF v0.1.0](https://github.com/masaogatelabs-dev/mgl-research/blob/beb2caa3f4a7c8e3ce7ead43496f43597578d688/themes/math-proof-review/editions/Family181-v0.1.0-en.pdf) · [Citation](../../citations/README.en.md#mgl-ref-014) |
| MGL-MATH-008 | 266 | [The maximum number of mutually unbiased bases in dimension six](https://github.com/openai/math/blob/42907c9e999cc00d6abe7a50bfc1023250edd1b9/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026.pdf) | Replayed the computation for Theorem 1.1 under the manuscript’s arithmetic conditions, with zero unresolved cases | Technical review record published | [Formalized upper bound of five](https://github.com/openai/math/blob/42907c9e999cc00d6abe7a50bfc1023250edd1b9/lean/docs/266.md) | [Web v0.2.0](https://github.com/masaogatelabs-dev/mgl-research/blob/41bd45f6d3697cf864198d39e646b8ff4eca8ace/themes/math-proof-review/Family266.en.md) · [A4 PDF v0.2.0](https://github.com/masaogatelabs-dev/mgl-research/blob/41bd45f6d3697cf864198d39e646b8ff4eca8ace/themes/math-proof-review/editions/Family266-v0.2.0-en.pdf) · [Citation](../../citations/README.en.md#mgl-ref-015) · [Engine case study](../../reports/README.en.md#mgl-high-precision-engine-family-266) · [Supplement: candidate-ball comparison](Family266-Independent-Implementation.en.md) |
| MGL-MATH-009 | — | [Finite Time Blowup for Navier–Stokes](https://cdn.openai.com/pdf/32d9f210-8b73-45e0-91bc-82a30aef8a9a/navier-stokes.pdf) | Theorem 1.1 (whole space) and Corollary 10.6 (periodic domain) with smooth forcing | MGL technical review complete; supports the stated results | [Pinned Lean code consulted](https://github.com/openai/NavierStokesAndEuler/tree/f9e8bc5b38b6e212696e8a30e3e91517af887bbd) | [English Web v0.1.5](https://github.com/masaogatelabs-dev/mgl-research/blob/2675ad94bc37066496242dff0f15cb39d6e886f4/themes/math-proof-review/NavierStokes-Technical-Review.en.md) · [English A4 PDF](https://github.com/masaogatelabs-dev/mgl-research/blob/2675ad94bc37066496242dff0f15cb39d6e886f4/themes/math-proof-review/editions/NavierStokes-Technical-Review-v0.1.5-en.pdf) · [Japanese Web](https://github.com/masaogatelabs-dev/mgl-research/blob/bee30fce15e85514c9a70f9d0de998202c2b26d2/themes/math-proof-review/NavierStokes-Technical-Review.ja.md) · [Japanese A4 PDF](https://github.com/masaogatelabs-dev/mgl-research/blob/2675ad94bc37066496242dff0f15cb39d6e886f4/themes/math-proof-review/editions/NavierStokes-Technical-Review-v0.1.5-ja.pdf) · [Citation](../../citations/README.en.md#mgl-ref-017) |

First published 2026-11-11 JST · Updated 2026-11-11 JST · v0.1.1

PDF published 2026-11-11 JST

[MGL-REF-001 / Citation catalogue](../../citations/README.en.md)

The Lean column identifies supporting materials for the target manuscript. At the pinned revision, Family 088 includes the twenty-dimensional counterexample in the target manuscript. Family 353's formalization covers a separate manuscript on dimensions three through nine.

## How to record the source

- Use the [OpenAI manuscript catalogue](https://github.com/openai/math/blob/main/CONTENTS.md) to identify the family number and manuscript title. If a family contains several manuscripts, identify the individual manuscript under review.
- Pin the manuscript link to the commit SHA under review. If a revision is checked later, add a separate row and record its relationship to the earlier version.
- Use the format `MGL-MATH-001` for MGL review IDs. Status labels such as Planned, In review, and Record published describe workflow progress. The record gives the mathematical findings and open points.

**Source citation example (not a registered review)**  
Family 002 · [Exact Birch–Swinnerton-Dyer Formula from Low Selmer Corank](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/preprints/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/exact-bsd-low-selmer-corank.pdf) · [Manuscript catalogue at the same revision](https://github.com/openai/math/blob/4eaee87548250b2682affda7d05d947c05554bae/CONTENTS.md)

## What each verification record includes

1. The theorem, lemma, or section examined and the assumptions stated in the manuscript.
2. Arguments examined, dependencies consulted, and independently reproduced checks with supporting evidence.
3. Unverified or open points and what is needed to resume checking them.
4. If Lean is used, the scope of formalization, the corresponding theorem, and the revision checked. Document how that formal statement relates to the prose manuscript.

[Research themes](../README.en.md) · [Home](../../README.en.md)


