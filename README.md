<div align="center">

# Wheat Rhizosphere Under Dual Stress

### Microbial and spatial reorganization of wheat rhizosphere functioning under combined drought and heat across crop rotation histories

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img alt="License MIT" src="https://img.shields.io/badge/Code-MIT-1F6FB4?style=for-the-badge&logo=opensourceinitiative&logoColor=white">
<img alt="License CC BY 4.0" src="https://img.shields.io/badge/Figures%20%26%20data-CC%20BY%204.0-C4451C?style=for-the-badge&logo=creativecommons&logoColor=white">
</p>
<p>
<img alt="Marker genes" src="https://img.shields.io/badge/16S%20%26%2018S%20rRNA-amplicon-2E7D5B?style=flat-square">
<img alt="Networks" src="https://img.shields.io/badge/networks-SPIEC--EASI%20%2F%20MB-0072B2?style=flat-square">
<img alt="Imaging" src="https://img.shields.io/badge/imaging-soil%20zymography-7A4A2E?style=flat-square">
<img alt="Raw data" src="https://img.shields.io/badge/raw%20reads-NCBI%20SRA-205880?style=flat-square&logo=ncbi&logoColor=white">
</p>

<img src="figures/preview/GraphicalAbstract.png" alt="Graphical abstract" width="860">

</div>

---

## What this study asks

Drought and heat are arriving together more often. The usual assumption is that combined
stress simply **suppresses** rhizosphere functioning. This study asks whether it instead
**reorganizes** it — and whether a field's cropping history changes the answer.

Wheat was grown in soils with contrasting rotation histories: **first wheat** after oilseed
rape, and **third consecutive wheat**. Prokaryotic and eukaryotic communities were profiled
by 16S and 18S rRNA amplicon sequencing, co-occurrence networks were inferred per condition,
and rhizosphere function was measured by *in situ* zymography, glucose imaging and
extracellular enzyme kinetics.

## Three findings

| | Result |
|---|---|
| **Composition moves** | Combined drought and heat produced clear taxonomic reassembly, and crop rotation history had a small but significant effect in both domains. |
| **Architecture does not** | Against a permutation null with the biological sample as the unit of replication, *no* network topology metric differed between optimum and combined stress — degree, density, modularity, clustering, betweenness, closeness. What did change was the **sign** of associations: positive associations rose from 40.4% to 57.3% (+16.9 percentage points, *P* = 0.003). |
| **Function depends on history** | C- and N-acquisition enzymes responded to combined stress **only after first wheat**. Leucine aminopeptidase reversed sign after third wheat (treatment × rotation *P* = 0.0018); β-glucosidase showed the same pattern (*P* = 0.0012). Chitinase fell regardless of rotation. |

> **On the network result.** The topology comparison is a negative finding and is reported
> as one. Network inference at these sample sizes is unstable — StARS edge instability ran
> 0.070–0.083 against a 0.05 threshold, and node-level keystone classifications did not
> survive leave-one-out refitting. The positive-association shift is the one network result
> that holds, and as one of 33 tests applied to these networks it corresponds to *q* = 0.10.
> Readers should weight it accordingly.

## Figures

| | |
|:--:|:--:|
| <img src="figures/preview/Figure1.png" width="400"><br>**1** · Community composition (PCoA) | <img src="figures/preview/Figure2.png" width="290"><br>**2** · Differentially abundant taxa |
| <img src="figures/preview/Figure3.png" width="400"><br>**3** · Network modules, Zi–Pi and permutation nulls | <img src="figures/preview/Figure4.png" width="400"><br>**4** · Spatial distribution of enzyme activity |
| <img src="figures/preview/Figure5.png" width="400"><br>**5** · Divergent spatial responses | <img src="figures/preview/Figure6.png" width="400"><br>**6** · Rhizosphere enzyme enrichment |
| <img src="figures/preview/Figure7.png" width="400"><br>**7** · Keystone taxa × enzyme kinetics | |

Full-resolution vector versions are in [`figures/`](figures).

## Repository layout

```
├── figures/            final figures (vector PDF; two raster panels) + web previews
├── data/               source data behind each figure panel
├── scripts/            analysis and figure code
└── docs/               before/after comparison tables for the re-analysis
```

### Source data

Every figure panel can be redrawn from the tables in [`data/`](data) without rerunning
the slow upstream steps (network inference and the permutation tests).

| File | Figure | Contents |
|---|---|---|
| `da18_rarefied_prev5.csv` | 2B | Differentially abundant eukaryotic taxa, depth-controlled |
| `da18_fulldesign_prev5.csv` | — | 18S differential abundance under the full factorial design |
| `zipi_all.csv` | 3B | Zi–Pi topology role of every genus in every network |
| `net_metrics.json` | 3 | Degree, density, modularity, clustering per network |
| `perm_results.json` | 3C | Topology metrics against 499 label permutations |
| `sweep_results.json` | 3C | Eight contrasts × four metrics, 299 permutations each |
| `posfrac.json` | 3 | Positive-association fraction and its permutation null |
| `posfrac_robust.json` | 3 | The same across sparsity penalties |
| `Figure7_associations.csv` | 7 | All 136 taxon × enzyme × parameter correlations |
| `enzyme_with_ids.csv` | 6, 7 | Enzyme kinetics (Vmax, Ka) per sample |
| `ga_net.json` | — | Signed network edges behind the graphical abstract |

Differentially abundant prokaryotic taxa (Figure 2A) are read from the project's own
DESeq2 output under `$WUDS_DATA`.

**Raw sequence reads** are deposited in the NCBI Sequence Read Archive; the accession is
given in the paper's data-availability statement. The ASV tables, taxonomy and metadata
are not redistributed here.

## Reproducing the analysis

```bash
git clone https://github.com/mghotbi/WheatUnderDualStress.git
cd WheatUnderDualStress
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Scripts that touch the raw ASV tables need them on disk. Point `WUDS_DATA` at your copy:

```bash
export WUDS_DATA=/path/to/the/project/data
```

Then run from `scripts/`, which is where the code expects to be:

```bash
cd scripts
python run.py          # PCoA, PERMANOVA, PERMDISP
python net.py          # network inference and StARS edge stability
python perm.py         # topology permutation test
python fig1c.py        # Figure 1
python fig3_abc.py     # Figure 3
```

Figures are written to `figures/generated/` (override with `WUDS_OUT`). Scripts that only
redraw a figure read their inputs from `data/`, so `fig3_abc.py`, `fig7_nature.py` and
`ga.py` run without `WUDS_DATA` and without repeating the permutation tests. Those tests
are the slow part: the contrast sweep rebuilds a network for every permutation.

### Key scripts

| Script | Produces |
|---|---|
| `lib.py` | Rarefaction, Bray–Curtis, PERMANOVA, PERMDISP, PCoA |
| `run.py`, `run2.py` | Community analyses; pairwise PERMANOVA and diversity models |
| `da18r.py`, `da18_full_design.py` | 18S differential abundance with sequencing-depth control |
| `net.py`, `netmetrics.py` | Signed Meinshausen–Bühlmann networks; StARS stability |
| `perm.py`, `sweep.py` | Permutation tests on network topology |
| `posfrac.py`, `posrobust.py` | Positive-association fraction and its robustness |
| `fig1c.py` … `fig7_nature.py` | Figures 1–7 |
| `ga.py` | Graphical abstract |

## Citing

If you use this code or the derived data, please cite the paper:

> Rashtbari, M., Ghotbi, M., Wandt, A.-M., Wang, S., Min, K., Braun-Kiewnick, A., Razavi, B. S.
> *Microbial and spatial reorganization of wheat rhizosphere functioning under combined drought
> and heat across crop rotation histories.*

A machine-readable record is in [`CITATION.cff`](CITATION.cff).

## Licence

Code is released under the [MIT Licence](LICENSE). Figures and derived data tables are
released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The graphical abstract and the wheat illustration were created in BioRender:
Ghotbi, M. (2026) https://BioRender.com/pmbzzs1
