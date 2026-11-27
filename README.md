# Comparing bacteria by their 16S rRNA gene (Python + Biopython)

The 16S rRNA gene is the standard barcode for identifying bacteria. This notebook downloads RefSeq 16S sequences for 8 bacteria from NCBI and compares them.

**Bacteria:** *E. coli*, *Salmonella enterica*, *Pseudomonas aeruginosa*, *Bacillus subtilis*, *Staphylococcus aureus*, *Lactobacillus acidophilus*, *Streptomyces coelicolor*, *Bacteroides fragilis*.
**Tools:** Python, Biopython (Entrez, SeqIO, PairwiseAligner, Phylo), pandas, matplotlib.

**Steps**
1. Download sequences from NCBI with Entrez.
2. Length and GC content (own function, checked against Biopython).
3. Locate the V4 region with the 515F / 806R primers (handling degenerate bases).
4. Pairwise global alignment and % identity heatmaps (full gene and V4).
5. UPGMA tree from the identity matrix.

**Key results**
- GC content ranges from 50.5% (*Bacteroides*) to 59.3% (*Streptomyces*).
- The V4 region is 253 bp in all 8 bacteria.
- Closest pair: *E. coli* and *Salmonella* (92.3% identity over the full gene, 96.0% over V4). The least similar pairs all involve *Bacteroides* (about 70 to 75%).

**Run it:** open the notebook in Google Colab and choose Runtime > Run all.

Author: Divyaan Pandya, UC San Diego
