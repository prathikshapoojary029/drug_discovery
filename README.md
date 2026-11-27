# In-silico Screening of Phytochemicals Against the Fall Armyworm (*Spodoptera frugiperda*)

Computational screening of 155 plant-derived compounds for potential bioinsecticidal activity, using pesticide-likeness filtering, pharmacokinetic profiling, QSAR modelling and molecular docking against key neuroreceptor targets.

> **Status:** Unpublished
> **Note:** All results are computational predictions and have not been validated experimentally.

## Background
Among the most invasive pests, Spodoptera frugiperda is a serious threat to over 350 plant species, which include cereals, legumes, vegetables and cash crops. Its ability to attack crops from the seedling to the cob-formation stage and  a strong migratory ability cause total yield loss. At present, synthetic pesticides are used against Spodoptera frugiperda; however, the species is highly adaptable and has developed resistance to synthetic pesticide classes such as organophosphates, carbamates, diamides, avermectins, etc., along with biopesticides such as Bt.

## Workflow

1. **Compound set:** 155 phytochemicals evaluated.
2. **Pesticide-likeness filtering:** Tice's rule applied to identify compounds with insecticidal properties.
3. **Pharmacokinetic profiling:** gastrointestinal absorption and blood-brain barrier permeability assessed for the compounds passing the filter.
4. **QSAR analysis:** molecular descriptors correlated with insecticidal activity.
5. **Molecular docking:** binding of the compounds to neuroreceptor targets of *S. frugiperda*: AChE, Oct-β1R and the GABA receptor.

## Key results

- 34 of the 155 phytochemicals were identified as having insecticidal properties by Tice's rule.
- 32 of these 34 showed favourable gastrointestinal absorption and appreciable blood-brain barrier permeability.
- QSAR analysis correlated activity with the descriptors GATS7p, TopoPSA, nHeteroRing, nHBa, Mv, Mp, apol, nH, nN, ALogP and bpol (r² = 0.99).
- Docking against AChE, Oct-β1R and the GABA receptor gave binding affinities from −9.6 to −1.5 kcal/mol, suggesting possible multi-target neurotoxic mechanisms.
- Four compounds ranked highest by binding affinity: **Alstophylline, Sanguinarine, Angustilobine B and Alstovenine**.

## My contribution

[Compound collection, ADMET analysis, molecular docking and visualisation.]

## Methods and tools

| Step | Tool or method |
|---|---|
| Docking | PyRx |
| Target structures | AChE, Oct-β1R, GABA receptor of (**Spodoptera frugiperda** ) |
| Docking protocol | Grid box settings, validation such as redocking and RMSD, if done |
| Pharmacokinetics / ADMET | [SwissADME] |
| QSAR | [Descriptor PaDEL software, Multiple Linear Regression (MLR), train/test split, validation: add details. |
| Visualisation | BIOVIA |

## Repository structure

```
.
├── README.md
├── data/
│   └── compounds.csv          # compound names and SMILES (if you may share)
├── docking/
│   ├── config/                # grid box and docking settings
│   └── results_summary.csv    # binding energies per compound and target
├── qsar/
│   └── descriptors_summary.csv
├── figures/                   # docking poses and plots
└── .gitignore                 # keeps large raw output files out of the repository
```

Adjust this to match what you actually upload.

## Limitations

- The results are in-silico predictions. Binding affinity alone does not prove insecticidal activity, and experimental validation is needed.
- The QSAR model was built on a limited set of compounds, so its predictive power on new compounds should be tested before drawing conclusions.
- Docking scores depend on the protocol, scoring function and target structure used.

## Contact

Prathiksha H | B.Tech Biotechnology, NMAM Institute of Technology, Nitte
[Email] | [LinkedIn URL]
