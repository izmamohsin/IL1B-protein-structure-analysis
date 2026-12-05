# IL-1β Structure–Function Analysis (UniProt P01584)

An integrated bioinformatics study of human interleukin-1 beta (IL-1β): from sequence to predicted 3D structure, validation, function and evolutionary conservation.

## The question

How is human IL-1β organised, how does that structure explain its role as an inflammation signal, how well do computational tools predict it compared with experimental data, and which residues has evolution kept unchanged across mammals?

**Hypothesis:** if the receptor-binding surface of IL-1β is important for function, it should be more conserved than the rest of the protein, and AlphaFold should reproduce the experimental fold closely.

#### Short answer

IL-1β is made as a 269-residue precursor, and only residues 117–269 (153 aa, 17.4 kDa) form the active cytokine. The mature chain is hydrophilic (GRAVY −0.499, pI 5.91) and roughly half of it is β-strand (38.6–49.7% depending on the tool; 47.7% by DSSP on the crystal structure), with most of the rest in loops and turns, consistent with the β-trefoil fold. AlphaFold's model of the mature chain matches the 2.0 Å X-ray structure 1I1B closely (RMSD 0.515 Å over 151 residues, 0 twists in FATCAT) and also has near-ideal stereochemistry (MolProbity score 0.76, 91.1% of residues in most-favoured Ramachandran regions). AlphaFold was very confident across the mature chain (mean pLDDT 94.2), and the few differences from the crystal structure sit in the flexible N-terminus and one surface loop, where its confidence was lowest (pLDDT about 65–70). Across 13 mammalian orthologs plus human, 62 of 153 mature-chain positions (40.5%) are identical in every sequence, and each of five conserved stretches (mature numbering 15–17, 29–34, 44–49, 91–96, 103–108) contains residues that InterPro annotates as receptor-binding sites.

#### Key figures

|Secondary structure by tool|AlphaFold confidence (pLDDT)|
|-|-|
|!\[Fig 1. Secondary structure comparison](Figures/Secondary\_structures\_comparison\_chart.png)|!\[Fig 2. AlphaFold confidence](Figures/AlphaFold\_confidence\_chart.png)|

|Ramachandran plot: AlphaFold (117–269)|Ramachandran plot: SWISS-MODEL|
|-|-|
|!\[Fig 3. AlphaFold Ramachandran](Figures/AF-P01584-F1-model\_v6\_ramachandran.png)|!\[Fig 4. SWISS-MODEL Ramachandran](Figures/P01584\_swiss\_model\_ramachandran.png)|

|AlphaFold overlaid on experimental 1I1B|Conservation mapped on the structure|
|-|-|
|!\[Fig 5. Predicted vs experimental](Figures/pairwise\_alignment\_AlphaFold\_over\_experimental.png)|!\[Fig 6. Conservation](Figures/IL1B\_conservation\_ChimeraX.png)|

Every other output image (cartoon, charge surface, receptor-bound 1ITB, alignment, tree, tool screenshots) is saved in the [Figures](Figures) folder and linked, tool by tool, in [methods.md](methods.md).

#### Results at a glance

|Analysis|Key results|
|-|-|
|Sequence (UniProt)|269-aa precursor, 30,747.91 Da. Propeptide 1–116. Mature chain 117–269 (153 aa, 17,376.87 Da)|
|Physicochemical (ProtParam, mature chain)|pI 5.91; instability index 56.62 (above 40 = predicted unstable in vitro); aliphatic index 75.1; GRAVY −0.499 (hydrophilic)|
|Secondary structure (mature chain)|β-strand: SOPMA 38.6%, PSIPRED 49.7%, JPred 48.4%, DSSP (1I1B) 47.7%. Helix: SOPMA 9.2%, PSIPRED 1.3%, JPred 0%, DSSP 5.3% (all 3₁₀)|
|3D models|AlphaFold mean pLDDT 76.25 for the full 269-aa precursor (pulled down by the propeptide) and 94.22 ± 6.40 for the mature chain. SWISS-MODEL (template 2I1B, 100% identity): GMQE 0.92, QMEANDisCo 0.87 ± 0.07, QMEAN Z-score −1.2|
|Validation (AlphaFold / SWISS-MODEL / 1I1B)|Ramachandran most favoured (PROCHECK): 91.1% / 85.9% / 86.6%. MolProbity score: 0.76 / 2.86 / 2.22. Clashscore: 0.82 / 19.28 / 10.31. Rotamer outliers: 0% / 8.6% / 2.1%. ERRAT: 93.9 / 91.1 / 86.0. Verify3D: all pass (89.5% / 88.9% / 89.4%)|
|Prediction vs experiment|AlphaFold vs 1I1B (2.0 Å X-ray): RMSD 0.515 Å over 151 residues (0.406 Å over 149 pruned pairs, ChimeraX MatchMaker); FATCAT 0.51 Å, 0 twists|
|Function (InterPro / Reactome)|IL-1 family; IL-1 propeptide (1–103); β-trefoil domain (118–265); GO: cytokine activity, interleukin-1 receptor binding; Reactome: Immune System, Disease, Programmed Cell Death. Not an enzyme, so no catalytic triad|
|Conservation|13 orthologs + human (BLAST clusteredNR representatives, 67.8–96.1% identity to human); 62 of 153 positions (40.5%) identical in all sequences|

Full tables: [Data/IL1B\_results\_tracker.xlsx](Data/IL1B_results_tracker.xlsx)

#### Workflow

1. Sequence retrieval and annotation: UniProt
2. Primary structure: ExPASy ProtParam, EMBOSS Pepstats
3. Secondary structure: SOPMA, PSIPRED, JPred, and DSSP (ProteinIQ) on the experimental structure
4. Tertiary structure: AlphaFold DB, SWISS-MODEL
5. Validation: MolProbity, PROCHECK / SAVES (Ramachandran, ERRAT, Verify3D)
6. Functional annotation: InterPro, SMART, Reactome
7. Visualisation: UCSF ChimeraX
8. Comparison with experimental structure 1I1B: ChimeraX MatchMaker, FATCAT
9. Extension: BLASTp orthologs, Clustal Omega alignment, conservation mapped on the structure

Residue numbering: UniProt numbering (1–269) unless marked "mature numbering" (1–153). Mature = UniProt − 116. Exact tools, links, dates and settings: [methods.md](methods.md).

#### Limitations

* **Models, not experiments.** Secondary structure predictors are about 70–80% accurate per residue, and AlphaFold and SWISS-MODEL output is computational. Flexible loops are the least reliable.
* **The tools disagreed on what dominates.** SOPMA and JPred give coil as the largest class (48.4%, 51.6%), while PSIPRED and DSSP give strand (49.7%, 47.7%). In DSSP, strand (47.7%) and turn plus coil (47.0%) are almost tied, so "dominant" depends on the tool. PSIPRED and JPred have no turn class (turns count as coil). DSSP found no α-helix: all 8 helical residues are 3₁₀.
* **Only residues 117–269 are the active protein.** From the secondary structure step onward I analysed the mature chain. Experimental structures cover only this region, and PDB numbering differs from UniProt by 116. 1I1B starts at mature residue 3, so the comparison covers 151 of 153 residues.
* **Good geometry is not the same as accuracy.** The AlphaFold model scores better than the experimental structure on MolProbity, clashscore and ERRAT because its geometry is optimised, not because it is more correct. Accuracy is judged by the comparison with experiment (RMSD about 0.5 Å). AlphaFold was trimmed to residues 117–269 before validation, because the disordered propeptide made the full model fail Verify3D (52.8% passing). SWISS-MODEL's template (2I1B) is essentially identical to the target, so its scores mostly reflect the template.
* **Conservation is shallow.** The 13 orthologs are BLAST clusteredNR representatives (some predicted or partial), all mammals, so "conserved" means conserved across mammals. Conservation suggests importance, not mechanism.
* **No lab validation.** Conclusions about function rest on prediction, annotation and published structures.

#### What I learned

* **New tools:** this was my first time using almost all of these tools. ChimeraX and MolProbity were the most interesting. I learned to read a Ramachandran plot and to read a structure by its confidence colours.
* **What surprised me:** the secondary structure predictors disagreed more than I expected about what dominates the fold, and the experimental structure contains no true α-helix, only short 3₁₀ turns. I also learned that validating the full precursor made a good model look bad, so what you validate matters as much as how.
* **What I would do next:** compare IL-1β with another IL-1 family member such as IL-1α, add more distant orthologs (bird, fish), and test whether the conserved stretches overlap the receptor interface in 1ITB residue by residue.

#### Design decisions

* **Colour:** secondary-structure figures use the colour-blind-safe Okabe–Ito orange (#E69F00) and blue (#0072B2). AlphaFold figures use the standard pLDDT palette so they can be compared with the AlphaFold database. Conservation uses a cyan-to-maroon scale with a colour key.
* **Figure choices:** a bar chart compares secondary structure across tools because the categories are few. Cartoon views show the fold, surface views show charge and exposure, and the overlay shows prediction vs experiment in one orientation. The README shows only the six most informative figures, and everything else is linked from methods.md.
* **README order:** question and short answer first, then figures and a one-table summary. Anyone who wants to check the work can follow links to methods and raw data.

#### Repository contents

```
Data/       FASTA files, model and PDB files, results tables
Figures/    images (best ones shown in this README, all linked from methods.md)
methods.md  exact tools, links, dates, settings and workflow decisions
README.md   project overview (this file)
```

#### Data sources and credits

UniProt, ExPASy ProtParam, EMBOSS Pepstats, SOPMA (NPS@), PSIPRED, JPred, ProteinIQ (DSSP), AlphaFold Protein Structure Database, SWISS-MODEL, RCSB PDB (1I1B, 2I1B, 1ITB), MolProbity, SAVES (PROCHECK, ERRAT, Verify3D), InterPro, SMART, Reactome, UCSF ChimeraX, FATCAT, NCBI BLAST, EMBL-EBI Clustal Omega. See [methods.md](methods.md) for links and access dates.

