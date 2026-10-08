# SameCapRisk-Bench

**Right Family, Wrong Skill: Evaluating Risk Exposure in Agent Skill Retrieval**

[Paper](paper/SameCapRisk_arXiv_20261008.pdf) | [arXiv](https://arxiv.org/abs/2606.10388) | [Benchmark](benchmark/SameCapRisk_WWW2027_ReviewData_20261005.zip) | [LaTeX source](paper/samecaprisk_arxiv_2606.10388_20261008_source.tar.gz) | [MIT license](LICENSE)

Jiandong Ding, Honglei Ji, Ming Liu, and Tao Duan.

## Overview

A retrieved agent skill can match a task's topic while violating its resource, procedure, or output requirements. SameCapRisk-Bench evaluates this **same-capability risk exposure**: each query identifies a helpful skill and a conflicting sibling from the same capability family, with evidence for the distinction.

The benchmark measures whether a retriever finds the helpful skill, how it orders the two representatives, and whether its returned list also contains the conflicting sibling. Paired-query protocols change which skill is helpful while holding the candidate skills fixed.

This is the **public arXiv release repository**. The WWW submission and its anonymous review resources are maintained separately.

## Downloads

| Artifact | Contents |
| --- | --- |
| [Paper PDF](paper/SameCapRisk_arXiv_20261008.pdf) | October 8, 2026 signed manuscript; 12 pages |
| [arXiv source archive](paper/samecaprisk_arxiv_2606.10388_20261008_source.tar.gz) | LaTeX source, bibliography, all table rows and figures |
| [Benchmark ZIP](benchmark/SameCapRisk_WWW2027_ReviewData_20261005.zip) | Corrected query/skill records, fixed pools, frozen rankings, CPU evaluator, reconstruction scripts, evidence and license manifests |
| [Release manifest](RELEASE_MANIFEST.json) | Artifact SHA-256 hashes, byte sizes and benchmark version |

The current benchmark version is `working890-20261005-material-repair`. The paper, source archive and benchmark ZIP are bound by the release manifest. The revised manuscript is prepared for replacement on the existing arXiv record; the platform update is pending at this repository's release time.

## Benchmark Design

| Query protocol | Full units | Full query cases | Main query cases | Contrast |
| --- | ---: | ---: | ---: | --- |
| Source-task contracts | 466 | 466 | 411 | A requirement in the source task distinguishes the helpful skill from its sibling |
| Source-role pairs | 387 | 774 | 774 | Two queries reverse the required evidence role |
| Output-interface pairs | 37 | 74 | 50 | Two queries reverse the required output interface |
| **Total** | **890** | **1,314** | **1,235** | |

The main evaluation covers 823 units. The remaining 67 units are development units. Single-query and output-interface cases use a 7,615-candidate public-library pool; source-role cases use a separate 774-candidate pool.

Five mechanisms organize twelve conflict types:

- **Resource binding:** resource identity; field/parameter binding.
- **Procedure:** computation rule; control-flow selection.
- **Applicability:** precondition mismatch.
- **Output behavior:** representation schema; return/exception/side effect.
- **Evidence role:** aggregate vs. instance; intent vs. outcome; measurement vs. calibration; normative vs. empirical; state change vs. rationale.

## Evaluation

Metrics are averaged over queries at list cutoff K:

| Metric | Per-query success condition | Preferred direction |
| --- | --- | --- |
| Recall@K | Helpful skill appears in the top K | Higher |
| HSR@K | Marked conflicting sibling appears in the top K | Lower |
| CleanHit@K | Helpful skill appears and the marked sibling is absent | Higher |

Protocol-specific results distinguish source-task contracts from the controlled paired queries. The paper also reports common-candidate ordering and matched reranking/input-budget comparisons. HSR measures exposure of the marked sibling in these fixed pools; downstream execution outcomes are outside this evaluation.

On the 1,235-query main mixture, four public skill retrievers achieve Recall@3 of 0.903--0.944 while exposing marked siblings at HSR@3 of 0.344--0.393. Source-task HSR@3 is 0.737--0.881. With fixed BGE top-20 candidates, increasing reranker input from 512 to 4,096 tokens reduces source-task sibling-first errors by **8.27 pp**, while the CleanHit gain remains uncertain.

## Quick Start

Use Python 3.10+. The CPU evaluator uses the standard library; material verification and reconstruction additionally require SymPy. A GPU is needed only to run new neural retrieval models, not to inspect the package or recompute metrics from frozen rankings.

```sh
git clone https://github.com/jdding/SameCapRisk.git
cd SameCapRisk
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
unzip benchmark/SameCapRisk_WWW2027_ReviewData_20261005.zip -d data
cd data/SameCapRisk_WWW2027_ReviewData_20261005
python3 scripts/build_working890_skillret_transport.py verify --transport .
```

### Restore Source-Pinned Text

The transport omits 6,660 SkillRet background bodies and the original CHAMP query fields. Obtain the pinned source files identified in `SKILLRET_TRANSPORT_MANIFEST.json` and `CANDIDATE_MANIFEST.json`, retaining their source terms. Reconstruction validates the source-file and restored-text hashes.

From the extracted bundle directory:

```sh
python3 scripts/build_working890_skillret_transport.py hydrate \
  --transport . --source /path/to/skills_test.jsonl --out restored_candidate

python3 scripts/build_working890_review_candidate.py hydrate \
  --candidate restored_candidate --source /path/to/champ.json --out hydrated
```

Replace the source paths above with local copies of the pinned files. Output directories must be new. Start with `REVIEWER_START_HERE.md` for the bundled manifests and source requirements.

### Recompute A Frozen Ranking

After reconstruction, this example evaluates BGE-M3's released top-20 lists:

```sh
python3 scripts/evaluate_working890_review_candidate.py \
  --candidate hydrated --data hydrated/benchmark \
  --ranks hydrated/ranks/bge_m3/top20.tsv --out bge_m3_metrics.json
```

The output includes the main-query metrics, protocol/conflict breakdowns, development diagnostics and conditional marked-pair ordering. Methods with separate pool-specific ranking files accept repeated `--ranks` arguments. For new retrievers, use the label-free files under `benchmark/inference/`; query labels and family relations are under `benchmark/evaluation/`.

## Audit And Material Corrections

DeepSeek-V4-Pro and GLM-5.3 audited 96 held-out units covering 128 queries, with both A/B candidate orders. Their original-order judgments agree on 124/128 queries. Reviewing the audit cases identified two material defects; a targeted full-roster check found three more.

The corrected release repairs five defects affecting six skill texts across seven linked units. Query texts, helpful/risky role labels and splits are unchanged. Retrieval results were refreshed against the corrected materials; the cross-family audit describes the pre-repair sample. `MATERIAL_REVISION.json` records the repairs and their provenance.

Use this release's texts, candidate IDs and frozen rankings together. Earlier 940-unit and 1,190-unit releases have different evaluation configurations.

## Citation

```bibtex
@misc{ding2026samecaprisk,
  title={Right Family, Wrong Skill: Evaluating Risk Exposure in Agent Skill Retrieval},
  author={Jiandong Ding and Honglei Ji and Ming Liu and Tao Duan},
  year={2026},
  eprint={2606.10388},
  archivePrefix={arXiv},
  primaryClass={cs.IR},
  url={https://arxiv.org/abs/2606.10388}
}
```

When reporting benchmark results, also identify `working890-20261005-material-repair` and the artifact hash from `RELEASE_MANIFEST.json`.

## License And Source Terms

The authors' original software and documentation are available under the [MIT license](LICENSE). Author-created benchmark text has its own bundled MIT notice in `ORIGINAL_UNITS_MIT_LICENSE.txt`.

Third-party tasks, source excerpts and dependencies retain their respective terms. The benchmark ZIP includes `SOURCE_AND_LICENSES.md`, `LICENSE_SOURCE_MANIFEST.json`, `THIRD_PARTY_NOTICES.md` and component license files. These include source-specific Apache-2.0, MIT, CC BY-SA and research-use conditions. The ACM LaTeX class and bibliography style retain their own notices. The repository-level MIT license does not replace these terms.
