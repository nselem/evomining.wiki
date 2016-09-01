# 0 Download docker EvoMining image  
For details consult instalation page.
    
#1 Run evomining image
 `docker run -i -t -v /home/yourvolume:/var/www/html/EvoMining/exchage -p 80:80 nselem/newevomining:latest /bin/bash`  

 ##nselem/newevomining:latest## is the image being run.  
 ##docker run## is the command to run the image.  Docker run has the following modifiers:  
<table>
<td></td>
<tr>
 -i, --interactive   </tr><tr>              Keep STDIN open even if not attached</tr></td>
<td><tr>
 -t, --tty</tr><tr>                         Allocate a pseudo-TTY  (a linux terminal)</tr>
</td></table>
 -v, --volume value                Bind mount a volume (default []). 
                                   (Allows to share data and to keep results after the ephimer container dies)
 -p, --publish value               Publish a container's port(s) to the host (default [])

/bin/bash  

##2 Set databases  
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

##3 View your results
If you are running EvoMining on your local machine.   
`http://localhos/html/evoMining/indexORIG.html`   
or, if you are running EvoMining on a remote machine.   
`http://yourip/html/evoMining/indexORIG.html`  
and follow the steps.  
