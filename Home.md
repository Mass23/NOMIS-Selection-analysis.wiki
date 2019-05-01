# Introduction
1. Create curated genes databases out of available data
- List functional properties
- Search available sequences
- Manually curate the sequences to get high-quality alignments

2. Find orthologues in the metagenomes
- Run diamond to find orthologues
- Manually curate the orthologues and align them to the reference database

3. Search signs of positive selection
- Run HyPhy aBSREL algorithm to find evidence for positive selection on all the branches that lead to metagenome leaves

# Functional properties
### Sulfur:
- soxAC

### Ammonium:
- amoA

### Carbon-monoxide:
- coxLM

### Aerobic anoxygenic phototrophs:
RC an LH1 subunits:
- pufBALM

Transcriptional regulators:
- ppsR

### Adaptation to energy limited ecosystems:
- Proteorhodopsin

### Adaptation to cold and oligotrophic environments:
- Translation initiation factors
- Osmoprotectants
- Cryoprotectants
- Fatty acids desaturase
- aceE, aceF
- EPS production

https://aem.asm.org/content/78/2/549#T2

### Photo/Heterotrophs interactions:

- Carbohydrate-active enzymes (CAZymes):
  - glycoside hydrolase
  - fucosidase
  - fucose permease

- Quorum sensing:
  - AHL synthesis
  - Motility
  - Chemotaxis
  - Indole-3-acetic acid (IAA)
  - Tryptophan
  - Cobalamin metabolism: metH, metE

# Genes databases
- Two databases per genes: one for the prokaryotes and one for the archaeas