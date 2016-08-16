# Genome Databases  
EvoMining docker applications comes with a demo set of 17 Actinobacteria genomes. This genomes comes from NCBI, they were annotated on RAST and their protein file (faa) and RAST annotation were used on this pipeline. In order to distinguish from antismash hits, this genomes were previously explored on [antiSMASH](http://antismash.secondarymetabolites.org/) for natural biosynthetic clusters, but this step is not necessary for the pipeline
      
## Construct your own Genome Database  
In order to explore your own genomes using evoMining pipeline, follow this instructions.

### 1. Annotate your genomes on RAST.  
Upload your genomes either fasta or gbk format to [RAST](http://rast.nmpdr.org/) annotator. Docker application myrast may be used to upload them on batch.    [docker-myrast](https://github.com/nselem/myrast).  

### 2. Download you genomes and place them on a folder, this directory will be called your volume.  
Genomes can be download from RAST directly at the web site or using docker-myrast application.

### 3. Set your database as the Genomic Database.    
After genomes have been donwload put them on a folder 
https://github.com/nselem/myrast

Inside directory DB 
`mkdyr myDB`  
`myDB.fasta`  

Where myDB.fasta is a fasta file with all your genomes on evomining format  
1. Downloaded from RAST  
2. RAST to evo script  

