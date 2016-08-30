<table>
<tr>
<td> <b> Argument </b></td>
<td> <b>Default </b></td>
<td><b> Description</b> </td>
</tr>

<tr>
<td> --rast_ids </td>
<td>          Required (No Default)</td>
<td>RAST ids tab-separated table  
Columns: Job id\tGenome id\tOrganism name </td>
</tr>
<tr>
<td>--queryfile,-q </td>
<td>Required (No default) </td>
<td> Aminoacid sequence on fasta file</td>
</tr>


<tr>
<td>--special_org,-s </td>
<td>Required (No default) </td>
<td>Job Id (from RAST) for the cluster where your query belongs </td>
</tr>


<tr>
<td>--e_value </td>
<td> 1E-15 (float) </td>
<td>E value. Minimal for a gene to be considered a hit </td>
</tr>

<tr>
<td>--bitscore,-b</td>
<td>Default: 0 (Positive integer) </td>
<td> After one run look into file .BLAST.pre to be more restrictive on hits</td>
</tr>

<tr>
<td>--cluster_radio -c</td>
<td> 10 (Positive integer)</td>
<td> Number of genes in the neighborhood to analize </td>
</tr>

<tr>
<td> --e_cluster</td>
<td> 1E-3 (float) </td>
<td>  e-value for sequences from reference cluster, values above it will be colored</td>
</tr>

<tr>
<td> --e_core </td>
<td> 1E-3 (float)</td>
<td> e-value for Best Bidirectional Hits used to cunstruct genomic core from clusters </td>
</tr>

<tr>
<td> --list </td>
<td> ls GENOME/*.faa </td>
<td> (string separated by "," or ":". 
       Example 1,2,4:6 produce a search on genomes 1,2,4,5,6)
                        Leaving this option empty will conduce to search on all genomes in GENOME directory </td>
</tr>

</table>
## 2 Run evomining image  

`docker run -i -t -p 80:80 nselem/newevomining /bin/bash  `

### 2.1 Start apache  
`sudo service apache2 start  `
`perl startEvoMining.pl -g los10 -n mynat -c mycent -r Rast.Ids `  
Note: if you have your apache on port 80, just switch your local port to 8080 or another in order that EvoMining can run. 
  
### 3 View your results  
On your browser go to:
`http://localhost/EvoMining/html/index.html`   

### 4 Setdatabases   (In construction)
You can change your data base, search for the steps at the wiki.  
`vim globals $GENOMES="los17"  `
run reparaheader :walking:   
`perl reparaHEADER.pl  `  

