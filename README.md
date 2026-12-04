# Cnidarian Allorecognition Comparative Genomics

I am including sample code that explains multiple key steps in the analysis:

Submitting DALI Data Preparation (Submit_ImportDALIV4_202603201451.txt):
This code takes in a list of custom .pdb files for proteins of interest. 
It then generates .dat files used in downstream DALI analysis.

Submitting DALI All-Vs-All Analysis (Submit_DaliV4_AllvAll_CnidoTentALR_202603231048.txt):
This custom script reads in a list of DALI .dat files. 
It performs an All-v-All comparison and outputs tabular data for downstream analysis.

Analyzing DALI All-Vs-All Results (Analyze_DALI_CnidoTentALRAllvAll_202512041002.ipynb):
This is sample code for python based jupyter notebook.
This script process DALI results to find tentative ALRs in these Cnidarian genomes.
It can visualize ALRs in genomic space using genomic information (e.g. GTF annotation files)
By comparing results to previous Orthofinder analyses from the lab, we can identify shared or specific orthogroups

Visualize Synteny (PostProcessDALIALRForSynteny.ipynb):
This is a python based jupyter notebook.
It assigns ALR names to tentative ALR homologs in other Cnidarian species

Important Data and Output:
Full Protein-structure Based Phylogeny constructed with figtree (ALRTreeUneditedNewick.tree). These tree labels included internal numbers for organizational purposes.
This tree contains IG-like domains from tentative ALRs and published Hydractinia ALRs.
Subtrees of specific domain types (CnidoALRVSetTree_202612.tree, CnidoALRISetTree_202612.tree, CnidoALRFN3SetTree_202612.tree)
