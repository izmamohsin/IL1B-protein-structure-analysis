# Methods log

Every step of the analysis: tool, input, settings, date and output files. Dates are access dates. Some tool result links (SWISS-MODEL, EMBOSS Explorer, ProteinIQ, FATCAT, Clustal Omega) are temporary job pages, so the outputs are saved as files in [Data](Data) and [Figures](Figures).

## Input

* Protein: human interleukin-1 beta, UniProt P01584 (IL1B\_HUMAN)
* Full precursor: residues 1–269. Mature chain: residues 117–269 (153 aa), numbered 1–153 in most PDB files (mature numbering = UniProt − 116)
* Files: [full precursor FASTA](Data/P01584_full%20precursor_Uniprot.fasta), [mature chain FASTA](Data/P01584_mature%20chain_Uniprot.fasta)

## Step log

|#|Step|Tool|Input|Settings|Date|Output files|
|-|-|-|-|-|-|-|
|1|Sequence retrieval|[UniProt](https://www.uniprot.org)|P01584|canonical isoform|26 Nov 2026|[mature FASTA](Data/P01584_mature%20chain_Uniprot.fasta), [precursor FASTA](Data/P01584_full%20precursor_Uniprot.fasta)|
|2|Physicochemical properties|[ExPASy ProtParam](https://web.expasy.org/cgi-bin/protparam/protparam)|FASTA of full precursor and mature chain|default|26 Nov 2026|[precursor](Figures/Expasy%20Protparam_fullprecursor_properties.png), [mature](Figures/Expasy%20Protparam_mature%20chain_properties.png)|
|3|Residue class percentages|[EMBOSS Pepstats](https://www.bioinformatics.nl/emboss-explorer/)|full precursor and mature chain|default|26 Nov 2026|values entered in [results tracker](Data/IL1B_results_tracker.xlsx), sheet 2|
|4|Secondary structure|[SOPMA (NPS@)](https://npsa-prabi.ibcp.fr/)|mature chain 117–269|window 17, similarity threshold 8, 4 states|26 Nov 2026|[SOPMA output](Figures/SOPMA_secondary_structure_prediction_mature%20peptide.png)|
|5|Secondary structure|[PSIPRED](http://bioinf.cs.ucl.ac.uk/psipred/)|mature chain 117–269|default|27 Nov 2026|[chart](Figures/psipredChart.png), [annotation grid](Figures/annotationGrid.png), [ss2 file](Data/PSIPRED_prediction_results.ss2)|
|6|Secondary structure|[JPred](https://www.compbio.dundee.ac.uk/jpred/)|mature chain 117–269|default|27 Nov 2026|[JPred output](Figures/JPred_secondary_structure_prediction_maturecahin.png)|
|7|3D model 1|[AlphaFold DB](https://alphafold.ebi.ac.uk/entry/AF-P01584-F1)|P01584 (full precursor 1–269)|default, model version v6|28 Nov 2026|[model PDB](Data/AF-P01584-F1-model_v6.pdb), [structure](Figures/AF-P01584-Structure.png), [confidence chart](Figures/AlphaFold_confidence_chart.png), [PAE plot](Figures/Predicted%20Alignment%20Error_PAE%20%20Plot%20and%20structure.png)|
|8|3D model 2|[SWISS-MODEL](https://swissmodel.expasy.org/)|mature chain 117–269|default; template 2I1B (2i1b.1.A)|28 Nov 2026|[model PDB](Data/P01584_swiss_model.pdb), [rainbow cartoon](Figures/Swiss_Model_Rainbow_Cartoon.png)|
|9|Trim AlphaFold model|[UCSF ChimeraX](https://www.cgl.ucsf.edu/chimerax/)|AF-P01584-F1-model\_v6.pdb|removed residues 1–116 (see Decision 2)|5 Dec 2026|[trimmed model](AF_mature.pdb)|
|10|Validation|[MolProbity](http://molprobity.biochem.duke.edu/)|trimmed AlphaFold model (117–269), SWISS-MODEL PDB, 1I1B PDB|default|5 Dec 2026|[AlphaFold Ramachandran](Figures/AF-P01584-F1-model_v6_ramachandran.png), [SWISS-MODEL Ramachandran](Figures/P01584_swiss_model_ramachandran.png)|
|11|Validation|[PROCHECK / ERRAT / Verify3D (SAVES)](https://saves.mbi.ucla.edu/)|trimmed AlphaFold model (117–269), SWISS-MODEL PDB, 1I1B PDB|default|5 Dec 2026|[SWISS-MODEL](Figures/saves_SWISS%20MODEL.png), [AlphaFold](Figures/saves_AlphaFold%20model.png)|
|12|Annotation|[InterPro](https://www.ebi.ac.uk/interpro/protein/UniProt/P01584/)|P01584|default|28 Nov 2026|[InterPro matches](Figures/Interpro_matched_findings_snapshot.png)|
|13|Annotation|[SMART](https://smart.embl.de/)|P01584|default|28 Nov 2026|domain architecture viewed (no separate output file)|
|14|Pathways|[Reactome](https://reactome.org/)|P01584|default|28 Nov 2026|recorded in [results tracker](Data/IL1B_results_tracker.xlsx), sheet 6|
|15|Experimental structure|[RCSB PDB entry 1I1B](https://www.rcsb.org/sequence/1I1B#A)|human IL-1β, wild-type, X-ray 2.0 Å|n/a|30 Nov 2026|[1I1B PDB](Data/1I1B.pdb), [FASTA](Data/rcsb_pdb_1I1B.fasta), [overview](Figures/1I1B_PDB%20original.png), [labelled H-bonds (ChimeraX session)](Figures/Experimental%20model_labelled_hbonds_residues.cxs)|
|16|Real secondary structure|[DSSP (ProteinIQ)](https://proteiniq.io/)|1I1B|default (see Decision 4)|30 Nov 2026|percentages in [results tracker](Data/IL1B_results_tracker.xlsx), sheet 3|
|17|Visualisation|[UCSF ChimeraX](https://www.cgl.ucsf.edu/chimerax/)|1I1B.pdb, SWISS-MODEL PDB, AlphaFold PDB, 1ITB (fetched from PDB)|default (commands in Decision 6)|30 Nov 2026|[cartoon](Figures/IL1B_cartoon.png), [charge surface](Figures/IL1B_Surface_charge_ChimeraX.png), [secondary structure](Figures/IL1B_secondary_structure_colored_ChimeraX.png), [confidence](Figures/IL1B_AlphaFold_confidence_ChimeraX.png), [receptor-bound](Figures/Receptor_bound_IL1B_ChimeraX.png)|
|18|Structure comparison|ChimeraX MatchMaker|AlphaFold model vs 1I1B|default|30 Nov 2026|RMSD values in Decision 7|
|19|Structure comparison|[FATCAT (jFATCAT flexible)](https://fatcat.godziklab.org/)|AlphaFold PDB and 1I1B PDB|default|30 Nov 2026|[pairwise alignment](Figures/experimental.AlphaFold.Pairwise%20alignment_FATCAT.color.jpeg)|
|20|Orthologs|[BLASTp](https://blast.ncbi.nlm.nih.gov/Blast.cgi)|mature chain 117–269|database: clusteredNR|30 Nov 2026|[selected alignments](Figures/NCBI_BLASTp_selected_sequences_alignment.png), [distance tree](Figures/distance_of_tree_results_BLAST.pdf)|
|21|Alignment|[Clustal Omega](https://www.ebi.ac.uk/jdispatcher/msa/clustalo)|FASTA of the 14 selected sequences (human + 13 orthologs)|protein; output format ClustalW with character counts|4 Dec 2026|[alignment](Data/Conserved_regions_ClustalOmega.aln)|
|22|Conservation mapping|[UCSF ChimeraX](https://www.cgl.ucsf.edu/chimerax/)|trimmed AlphaFold model, Clustal alignment|commands in Decision 8|4–5 Dec 2026|[conservation figure](Figures/conserved_regions-clustal_omega_ChimeraX.png)|

## Definitions

* Hydrophobic residues: A, V, I, L, M, F, W
* Aromatic residues: F, W, Y
* Mature chain boundaries: taken from the UniProt "Molecule processing" features (117–269)
* Numbering: UniProt numbering unless stated. Many PDB entries number the mature chain 1–153, so add 116 to convert to UniProt numbering

## Decisions and problems

##### 1\. Mature chain, not the full precursor

Parts I and II (UniProt, ProtParam, Pepstats) were done on both the full precursor and the mature chain. From secondary structure prediction onward I used the mature chain only (117–269), because the propeptide (1–116) is cleaved off in the active protein and the experimental structures cover only the mature region.

##### 2\. AlphaFold model trimmed before validation

My first validation run used the full 269-residue AlphaFold model, which includes the disordered propeptide. That model failed Verify3D (52.79% of residues passing), while SWISS-MODEL and 1I1B (both mature-chain only) passed. The comparison was not like-for-like, so I removed residues 1–116 in ChimeraX (`delete #1:1-116`, then saved the model) and reran MolProbity and SAVES on all three structures. The trimmed model passed Verify3D (89.54%). The Ramachandran percentages in the results tracker are the four PROCHECK categories (most favoured, additional allowed, generously allowed, disallowed).

##### 3\. Which experimental structure to compare against

SWISS-MODEL used 2I1B as its template at 100% sequence identity, so comparing it with 2I1B would be circular. AlphaFold was compared with a different structure, 1I1B (wild-type human IL-1β, X-ray, 2.0 Å).

##### 4\. How I got the real secondary structure percentages (DSSP)

1. Ran 1I1B through DSSP on ProteinIQ and downloaded the CSV.
2. Opened it in Excel. The secondary-structure letters are in column H, rows 2–152, which is 151 residues (the first two mature residues, A117 and P118, are not resolved in 1I1B, so the numbering starts at residue 3).
3. Total residues: `=ROWS(H2:H152)` gives 151.
4. ProteinIQ groups the DSSP codes into three classes: helix (H, G, I), strand (E, B), turn/bend (T, S), and coil (blank, P). Formulas, with the total in `$H$153`:

   * Helix %: `=(COUNTIF(H2:H152,"H")+COUNTIF(H2:H152,"G")+COUNTIF(H2:H152,"I"))/$H$153\\\*100`
   * Strand %: `=(COUNTIF(H2:H152,"E")+COUNTIF(H2:H152,"B"))/$H$153\\\*100`
   * Turn %: `=(COUNTIF(H2:H152,"T")+COUNTIF(H2:H152,"S"))/$H$153\\\*100`
   * Coil %: `=100-SUM(H154:H156)`
5. Result: 8 helix residues (all G, which is 3₁₀ helix; no α-helix), 72 strand (70 E + 2 B), 41 turn/bend (13 T + 28 S), 30 coil (27 unassigned + 3 P), giving 5.30%, 47.68%, 27.15% and 19.87%.

##### 5\. Reading JPred and PSIPRED graphical output

JPred and PSIPRED show a prediction track above or below the sequence. I counted the residues assigned to each class and divided by the 153-residue length. Helix is a red cylinder or tube, strand is a yellow or green arrow, and coil is a thin line or dashes. Both tools predict only three states, so turns are counted as coil. JPred predicted no helix (0%).

##### 6\. ChimeraX commands for the figures

Model #1 is the AlphaFold model. First `delete #1:1-116` to remove the propeptide.

Figure 1, cartoon, N to C rainbow:

```
hide #!2 models
cartoon #1
hide #1 atoms
rainbow #1
2dlabels create fig1 text "Figure 1: Cartoon representation of human IL-1 beta (AlphaFold)" xpos 0.05 ypos 0.05 size 10 bold true color black
view
save IL1B\\\_cartoon.png
```

Figure 2, surface coloured by charge:

```
surface #1
coulombic #1
2dlabels create fig2 text "Fig 2. Human IL-1Beta (117-269aa) shown as surface, coloured by charge. Red = negative, blue = positive, white = neutral. AlphaFold model. Rendered in UCSF ChimeraX." xpos 0.05 ypos 0.05 size 8 bold true color black
view
save IL1B\\\_Surface\\\_charge\\\_ChimeraX.png
```

Figure 3, secondary structure (Okabe–Ito colour-blind-safe colours):

```
dssp #1
color #1 lightgray target c
color #1::ss\\\_type=1 #E69F00 target c
color #1::ss\\\_type=2 #0072B2 target c
view
2dlabels create fig3 text "Fig 3. Human IL-1β (117-269aa) shown as secondary structure, orange = helix, blue = strand, grey = coil. AlphaFold model. Rendered in UCSF ChimeraX." xpos 0.05 ypos 0.05 size 8 bold true color black
save IL1B\\\_secondary\\\_structure\\\_colored\\\_ChimeraX.png
```

Figure 4, AlphaFold confidence:

```
color bfactor #1 palette alphafold
view
2dlabels create fig4 text "Fig 4. Human IL-1β (117-269aa) shown as AlphaFold Confidence, dark blue above 90, light blue 70-90, yellow 50-70, orange below 50. Rendered in UCSF ChimeraX." xpos 0.05 ypos 0.05 size 8 bold true color black
save IL1B\\\_AlphaFold\\\_confidence\\\_ChimeraX.png
```

Figure 5, binding-site view (IL-1β bound to its receptor, PDB 1ITB):

```
open 1itb
hide solvent
color /A dodger blue
color /B salmon
show (/A \\\& /B :< 4.5) atoms
style (/A \\\& /B :< 4.5) stick
hbonds /A restrict /B reveal true
2dlabels create caption text "Human IL-1β (Chain A, blue) bound to IL-1RI (Chain B, salmon)\\\\nPDB 1ITB: interface residues (<4.5 Å) and H-bonds shown" size 24 color black xpos 0.05 ypos 0.05
view
save Receptor\\\_bound\\\_IL1B\\\_ChimeraX.png
```

##### 7\. Comparison of the AlphaFold model with 1I1B

The AlphaFold model of mature human IL-1β (117–269) was aligned to PDB 1I1B (X-ray, 2.0 Å). ChimeraX MatchMaker gave an RMSD of 0.406 Å over 149 pruned atom pairs and 0.515 Å over all 151 pairs. jFATCAT gave 0.51 Å (optimal RMSD; 0.44 Å chain RMSD) over 151 residues with 0 twists.

The largest differences were at residues 117–120 (the N-terminus) and a surface loop around residues 149–152, which correspond to low pLDDT (64.8–70) and a flexible region. Residues 117–118 (A, P) are not resolved in 1I1B, which starts at residue 3 (VRSL…), equal to residue 119 in the AlphaFold sequence. That is why 151 of the 153 mature residues were compared. The model reproduces the β-trefoil fold accurately, and its uncertainty is concentrated in the flexible N-terminus and surface loops.

##### 8\. Conservation analysis (BLASTp, Clustal Omega, ChimeraX)

**BLASTp.** I searched the mature chain (117–269) against clusteredNR. Each result row is a cluster representative, so one row can stand for many sequences. I selected 14 sequences: human (5MVZ chain U) and 13 mammalian representatives (primates \[rhesus macaque], Coquerel's sifaka, flying lemur, rabbits and hares, gray squirrel, house mouse, pangolin, carnivores \[meerkat], fin whale, dog, tooth whales \[bottlenose dolphin], cat family, pig). Identity to human ranged from 67.8% (pig) to 96.1% (macaque). Some entries are predicted, partial or hypothetical proteins. I downloaded the selected sequences as FASTA (aligned sequences) and saved the BLAST distance tree.

**Clustal Omega.** I pasted the 14 sequences with default settings. Symbols in the alignment: `\\\*` fully conserved, `:` strongly similar, `.` weakly similar. Counting the `\\\*` columns in the mature region gave 62 of 153 positions (40.5%) identical in all sequences. I also downloaded the phylogram from the tree tab as a sanity check that related mammals group together.

**ChimeraX.** I opened the AlphaFold model, deleted residues 1–116, then opened the saved `.aln` alignment in the sequence viewer and ran:

```
color byattr seq\\\_conservation palette cyanmaroon key true
surface
color byattr seq\\\_conservation target s palette cyanmaroon
show @@seq\\\_conservation>0.8 atoms
measure sasa protein setAttribute true
select protein \\\& ::area<10
info residues sel
```

The first two commands colour the structure by conservation and show a colour key. The last three identify residues with a solvent-accessible area under 10 Å², which I treated as buried.

