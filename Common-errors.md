Here we keep track of errors might appear when running `metaGOflow` due to user's settings. 


## Long `min_length_required` 

In case you ask for a minimum length longer than your reads, `metaGOflow` will 
return the message `INFO [workflow qc_and_merge] completed permanentFail`. 
However your job will not be killed! 
So, keep in mind to always have a look in the `log` file while running. 

