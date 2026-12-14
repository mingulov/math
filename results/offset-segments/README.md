# Offset maximum-sum segments: KOI 2025

**Denis Mingulov**, Independent Researcher, Finland · [ORCID](https://orcid.org/0009-0006-7509-2685)

For the whole-array task, use the standalone [GNU C++17](contest/solve.cpp) or [Python 3.8+](contest/solve.py) solver. Both preprocess in linear time and answer each additive integer shift in logarithmic time under the contest's bounded integer model. Neither has been submitted to a judge.

* [Problem, proof, limits, usage and overflow analysis](contest/). No priority claim: the linear whole-array bound is also implied by [Bernholt, Eisenbrand and Hofmeister, §2 and Theorem 5](https://doi.org/10.1007/s00454-009-9178-y) on sorted constrained Minkowski sums.
* [KOI 2025 official data](https://assets.koi.or.kr/koi/2025/2/tests/seqquery.zip): both solvers and an [independent editorial implementation](contest/editorial.cpp) matched **154/154** official output files byte for byte (132,005,433 answers per program). Both C++ programs passed this suite under ASan and UBSan.
* [Reproduction and measurements](bench/): on the 12 cases at both maxima, the ratio of editorial C++ to linear C++ median wall time ranged from 1.15 to 1.88 on one test host. This is not a judge result. The sample submission required login; its source and runtime were not used.

From this directory, run `make check`, `make sanitize`, `make contest-full` or `python3 bench/report.py --check`. The latter checks the archived logs against the current solver digests. The official archive is external.

OpenAI ChatGPT agents assisted substantially with investigation, proof development, implementation, testing, measurements and writing. Copyright © 2026 Denis Mingulov. Code: [Apache 2.0](../../LICENSE). Explanatory material and original reports: [CC BY 4.0](../../LICENSE-CC-BY-4.0). External sources and datasets retain their own terms.
