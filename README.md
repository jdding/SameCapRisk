# SameCapRisk-Bench

**Right Family, Wrong Skill: Evaluating Risk Exposure in Agent Skill Retrieval**

Jiandong Ding, Honglei Ji, Ming Liu, and Tao Duan.

## Current Release

This release accompanies the revised arXiv manuscript prepared on October 8, 2026. It uses the corrected Working-890 benchmark: 890 units and 1,314 query cases, with 1,235 main evaluation queries. It includes cross-family model-based label auditing, corrected benchmark materials, and refreshed retrieval results.

- [Paper PDF](paper/SameCapRisk_arXiv_20261008.pdf)
- [arXiv source archive](paper/samecaprisk_arxiv_2606.10388_20261008_source.tar.gz)
- [Corrected benchmark and reproduction bundle](benchmark/SameCapRisk_WWW2027_ReviewData_20261005.zip)
- [Release hashes](RELEASE_MANIFEST.json)

The existing [arXiv record](https://arxiv.org/abs/2606.10388) is the permanent paper identifier. The October 8 replacement is not yet submitted to arXiv at repository release time; older arXiv versions describe older benchmark/result configurations.

## Benchmark And Reproduction

Download and extract the benchmark ZIP. Start with `REVIEWER_START_HERE.md` inside `SameCapRisk_WWW2027_ReviewData_20261005/`. The bundle includes query and skill records, fixed candidate pools, frozen rankings, the CPU evaluator, reconstruction scripts for omitted source text, material-revision records, and source/license manifests.

Do not mix the corrected Working-890 candidate IDs, material gate, or rankings with older 940-unit or 1,190-unit releases. The main evaluation split contains 411 single-query cases, 774 source-role cases, and 50 output-interface cases.

## Terms And Attribution

Benchmark and third-party source terms are recorded in `SOURCE_AND_LICENSES.md`, `LICENSE_SOURCE_MANIFEST.json`, `THIRD_PARTY_NOTICES.md`, and the bundled license files. Preserve these records when redistributing the benchmark. The LaTeX source also contains the ACM class and bibliography style with their own notices; this repository does not impose one blanket license on all third-party materials.

The already-released benchmark ZIP is preserved byte-for-byte. This repository contains no model weights, private API keys, raw model-audit responses, or private experiment caches.
