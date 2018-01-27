# 0 Download docker EvoMining image  
For details consult instalation page.
    
# 1 Run evomining image
 `docker run -i -t -v /home/yourvolume:/var/www/html/EvoMining/exchage -p 80:80 nselem/newevomining:latest /bin/bash`  

 **nselem/newevomining:latest** is the image being run.  
 **docker run** is the command to run the image.  Docker run has the following modifiers:  
  
<table>
<tr><td>
 -i, --interactive   </td><td>              Keep STDIN open even if not attached</td></tr>
<tr><td>
 -t, --tty</td><td>                         Allocate a pseudo-TTY  (a linux terminal)</td>
</tr><tr><td>
 -v, --volume value </td>             <td>  Bind mount a volume (default []). 
                                   (Allows to share data and to keep results after the ephimer container dies)</td>
</tr>
<tr><td>
 -p, --publish value </td><td>               Publish a container's port(s) to the host (default [])</td>
</tr>
</table>

Thats why on the modifier `-v  `  
`-v **/home/yourvolume**:/var/www/html/EvoMining/exchage   `  
where `**/home/yourvolume**` should be your local volume, the place where your data will be stored.
If you want to use your own databases this is the place where you should store them,.    
`-p 80:80`  
`**/bin/bash**  `  

## 2 Set databases  
`perl startevomining -g mygenomes -r myRastIds`  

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

## 3 View your results
If you are running EvoMining on your local machine.   
`http://localhos/html/evoMining/indexORIG.html`   
or, if you are running EvoMining on a remote machine.   
`http://yourip/html/evoMining/indexORIG.html`  
and follow the steps.  
