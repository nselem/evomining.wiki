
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

