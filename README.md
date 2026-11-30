# In-silico Screening of Phytochemicals Against the Fall Armyworm (*Spodoptera frugiperda*)

Computational screening of 155 plant-derived compounds for potential bioinsecticidal activity, using target-activity prediction, chemical classification, ADMET profiling, QSAR modelling and molecular docking against key neuroreceptor targets.

> **Status:** [Unpublished ]
> **Note:** All results are computational predictions and have not been validated experimentally.

## Background

The fall armyworm is a highly destructive agricultural pest that causes significant crop losses worldwide. Sustainable, eco-friendly control strategies are needed, and plant-derived compounds are a promising source. This project screens phytochemicals in silico to prioritise candidates for further study.

## Workflow

1. **Compound collection:** 155 phytochemicals were collected from the published literature, searching PubMed, Scopus and Google Scholar with the terms "phytochemical", "allelochemical", "compounds", "natural compound" and "natural phytocompound".
2. **Dataset screening:** ProTox-II was used to predict activity against selected insect neuroreceptors, including the GABA receptor and acetylcholinesterase (AChE).
3. **Classification:** all compounds were classified into chemical classes using the ClassyFire web server.
4. **ADMET analysis:** performed with the SwissADME web server,Tice's rule was used to identify compounds with insecticidal properties.
5. **QSAR analysis:** molecular descriptors correlated with insecticidal activity.
6. **Molecular docking:** binding of the compounds to neuroreceptor targets of *S. frugiperda*: AChE, Oct-β1R and the GABA receptor.

## Key results

- 34 of the 155 phytochemicals were identified as having insecticidal properties by Tice's rule.
- 32 of these 34 showed favourable gastrointestinal absorption and appreciable blood-brain barrier permeability.
- QSAR analysis correlated activity with the descriptors GATS7p, TopoPSA, nHeteroRing, nHBa, Mv, Mp, apol, nH, nN, ALogP and bpol (r² = 0.99).
- Docking against AChE, Oct-β1R and the GABA receptor gave binding affinities from −9.6 to −1.5 kcal/mol, suggesting possible multi-target neurotoxic mechanisms.
- Four compounds ranked highest by binding affinity: **Alstophylline, Sanguinarine, Angustilobine B and Alstovenine**.

## My contribution

[compound collection, ADMET analysis, molecular docking and visualisation. ]

## Methods and tools

| Step | Tool or method |
|---|---|
| Literature search | PubMed, Scopus, Google Scholar |
| Target-activity prediction | ProTox-II |
| Chemical classification | ClassyFire |
| ADMET | SwissADME |
| QSAR | [PaDDEL software,Multiple Linear Regression (MLR) implemented in EasyQSAR software] |
| Docking | [ PyRx] |
| Target structures | [AChE, Oct-β1R, GABA receptor: add PDB IDs or model source] |
| Docking protocol | [Grid box settings, validation such as redocking and RMSD, if done] |
| Visualisation | [PyMOL / BIOVIA: add only what you used] |

## Repository structure

```
.
├── README.md
├── data/
│   └── admet_passed_compounds.csv   # compounds that passed ADMET screening
├── docking/
│   ├── config/                      # grid box and docking settings per target
│   └── results_summary.csv          # binding energies per compound and target
├── qsar/
│   └── descriptors_summary.csv      # descriptors and activity used for QSAR
├── figures/                         # docking poses and plots
└── .gitignore                       # keeps large raw output files out of the repository
```

Adjust this to match what you actually upload. The full 155-compound list is not included.

## Limitations

- The results are in-silico predictions. Binding affinity alone does not prove insecticidal activity, and experimental validation is needed.
- The QSAR model was built on a limited set of compounds, so its predictive power on new compounds should be tested before drawing conclusions.
- Docking scores depend on the protocol, scoring function and target structure used.

## Contact

Prathiksha H | B.Tech Biotechnology, NMAM Institute of Technology, Nitte
[Email] | [LinkedIn URL]
