<table>
<tr>
<td> <b> Argument </b></td>
<td> <b>Default </b></td>
<td><b> Description</b> </td>
</tr>

<tr>
<td> --genome_db,g </td>
<td>          Default los17</td>
<td>Genome files from RAST (*.faa, *.txt)
Each file should be named JobId.faa or JobId.txt same JobId as in RAST. Also JobId.faa.evo files can be used to save time. </td>
</tr>

<tr>
<td> --rast_ids,r </td>
<td>          Required when genome is used (No Default)</td>
<td>RAST ids tab-separated table  
Columns: Job id\tGenome id\tOrganism name </td>
</tr>

<tr>
<td> --natural_db,n </td>
<td> Default MiBIG_DB.faa</td>
<td> Natural products DB that will be used to detect expansions </td>
</tr>


<tr>
<td> --central_db,n </td>
<td> Default ALL_curado.fasta</td>
<td> Central pathways DB. All enzymes that are BBH with enzymes on this data base will be considered to be involved on central pathway and not on expansions </td>
</tr>

</table>
## 2 Run evomining image  

`docker run -i -t -p 80:80 nselem/newevomining /bin/bash  `
