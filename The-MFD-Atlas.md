Microflora Danica is the Atlas of the enviromental microbiomes of Denmark. It relies upon a large scale [dataset](https://github.com/cmc-aau/mfd_wiki/wiki/Data) encompassing 10,686 shotgun metagenomes and 449 full-length 16S and 18S rRNA collections, linked to a detailed [5-level habitat ontology](https://github.com/cmc-aau/mfd_wiki/wiki/Ontology). The [manuscript](https://www.biorxiv.org/content/10.1101/2024.06.27.600767v1) determines that while human-disturbed habitats have high alpha diversity, the same species reoccur, revealing hidden homogeneity and underlining the importance of natural systems for total species (gamma) diversity. In-depth studies of nitrifiers, a functional group closely linked to climate change, challenge existing perceptions regarding habitat preference and discover several novel nitrifiers as more abundant than canonical nitrifiers. Together, the Microflora Danica dataset provides an unprecedented resource and the foundation for answering fundamental questions underlying microbial ecology: what drives microbial diversity, distribution and function.

# Background

In 1752, King [Frederik V of Denmark](https://en.wikipedia.org/wiki/Frederick_V_of_Denmark), in line with the historical context of the Age of Enlightenment, commissioned the [Flora Danica](https://en.wikipedia.org/wiki/Flora_Danica) project to [Georg C. Oeder](https://en.wikipedia.org/wiki/Georg_Christian_Oeder), initiating an “Opus Incomparibile” that took 122 years and produced one of the world’s most unique works in natural history. The resulting atlas included 3000 botanic engravings of flowers and plants over 17 volumes. In 2019, we initiated the Microflora Danica (MFD) project with the aim of cataloguing the microbiomes of Denmark.

# The results of Microflora Danica

## Section I: The Microflora Danica data set

## Section II: The Danish microbiome is diverse and mirrors the global microbiome

## Section III: Alpha and gamma diversity as habitat management discriminators

## Section IV: Convergence of supervised and unsupervised habitat descriptors

The Microflora Danica dataset presents a unique opportunity to investigate how microbial communities corroborate habitat ontologies defined by macroflora and abiotic observations. Generally, we found a good separation between the different MFDO1 habitats in ordination space (with the exception of MFDO1 “Bogs, mires and fens”). To take advantage of the high-resolution MFD ontology, we used the prokaryotic 16S rRNA gene fragment counts as predictor variables in a random forest habitat classification across all MFD ontology levels and taxonomic ranks (phylum to genus). The analysis can be reproduced using the following github [repo](https://github.com/cmc-aau/mfd_hab_class). Some habitats were difficult to model, e.g. all agricultural fields, where the level of shared taxa was large, while habitats with highest model scores were more specialised microbiomes (e.g. “Saltwater” and “Wastewater”).

## Section V: Core genera are abundant and prevalent across habitats in Denmark

## Section VI: MAGs from Danish habitats double the known species fraction in metagenomes

The Microflora Danica metagenomic dataset provides a substantial amount of microbial novelty and reveals a high proportion of non-prokaryotic DNA that could present key resources for future analyses. Metagenome-assembled genomes recovered in this project could offer great insights into Danish microorganisms as they double the amount of known species. However, despite the large progress in this project, there remains a large amount of Danish prokaryotic community to be represented. This implies the importance of more large-scale sampling efforts for completing the entire tree of life. The analysis can be reproduced using the following github [repo](https://github.com/cmc-aau/mfd_novelty_section).

## Section VII: Distribution patterns of canonical and novel nitrifiers across Danish habitats

Nitrification, the aerobic conversion of ammonium to nitrite and nitrate, is an essential step in the biogeochemical nitrogen cycle, and has a significant impact on ecosystem health. In order to investigate the diversity, distribution and novelty of nitrifiers across Denmark, we improved gene-based search models by incorporating the nitrification marker genes from the recovered MFD MAGs. GraftM packages and nitrifier gene-abundances can be found at the MFD Zenodo [repo](https://zenodo.org/records/12605769). By using the updated search models, we were able to detect distinct differences in the nitrifier communities between Danish habitats. The analysis can be reproduced by following github [repo](https://github.com/KalinkaKnudsen/mfd_nitrifiers). Investigation of the recovered MFD MAGs revealed several novel groups of potential nitrifiers that appear abundant and widespread in the natural habitats of Denmark. Our results underline the importance of studying the distribution and diversity of both canonical and novel nitrifiers, and how they respond to changes in environmental factors.