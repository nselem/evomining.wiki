# EvoMining databases conformation  
This is a tutorial about how to conform EvoMining main databases   
- [Central DB](#central-db)  
- [Natural products DB](#natural-DB)  
- [Genomic DB](#genomic-db)  
- [AntiSMASH DB](#anti-smash-DB) (optional)  
![EvoMining.workflow](https://github.com/nselem/EvoMining/blob/master/images/EvoMiningWF.png)

EvoMining inputs are: (1) a custom genomic database (genomic-DB), (2) a central pathways database (central-DB) and (3) a natural product database (natural-DB) composed of genes that belongs to experimentally tested BGCs. These three databases are provided and can be modified replaced and expanded by the user. The genomic-DB is a collection of genomes in RAST format from taxonomically related organisms. The current central-DB contains  central pathways from Actinobacteria previously curated (Barona-Gómez, et al. 2012, Cruz-Morales et al. 2016 ).  The present natural-DB comprises all sequences that belongs to some BGCs from The Minimum Information about a Biosynthetic Gene cluster (MIBiG) (Medema et al. 2015).

## Central DB 
Central DB contains seeds of enzyme families that are candidates to posses expansions within a desired genomic-DB. Central-DB format is a fasta file with a special header.  
Central paths headers:  
`>SUBSYSTEM|Family number|Function_querynumber|Organism or comment  `

#### SUBSYSTEM    
Subsystem refers to metabolic subsystem. Each subsystem may have many Family numbers   

#### Family number 
Defines columns on heatplot 
Each family may have many queries, only one hit query relationship will be shown at the heatplot i.e. only non redundant hits will be considered.  
  
#### Function_querynumber  
Function explains the function of the family.  
querynumber a unique consecutive identifier.  

  
#### Organism or comment 
Organism name or comment.  

#### Example  
>3PGA_AMINOACIDS|1|Phosphoglyceratedehydrogenase_1|Cglu  

EvoMining curated [Actinobacteria central-DB](https://github.com/nselem/EvoMining/blob/master/databases/central-DB-Actinobacteria) is available. This central-DB contains enzymes from 9 metabolic subsystems.  
get the Actinobacteria central DB by `wget https://github.com/nselem/EvoMining/blob/master/databases/central-DB-Actinobacteria`  
  
## Natural Products
Currently using MiBig database http://mibig.secondarymetabolites.org/  
[natural-DB](https://github.com/nselem/EvoMining/blob/master/databases/natural-DB)  
  
## Genomic DB  
Actinobacteria database and RastIds files is available at Zenodo:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1162336.svg)](https://doi.org/10.5281/zenodo.1162336)

[Rast Ids]()  
Download the full Actinobacteria genomic DB and add you genome at the end  

[]()  
evomining  
SzbLaft1  

## antiSMASH DB (optional)  
[antiSMASH DB](https://github.com/nselem/EvoMining/blob/master/databases/antiSMASH-DB)