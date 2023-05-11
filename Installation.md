
## Dependencies

To run metaGOflow you need to make sure you have the following set on your computing environmnet first:

- python3 [v 3.8+]
- [Docker](https://www.docker.com) [v 19.+] or [Singularity](https://apptainer.org) [v 3.7.+]/[Apptainer](https://apptainer.org) [v 1.+]
- [cwltool](https://github.com/common-workflow-language/cwltool) [v 3.+]
- [rdflib](https://rdflib.readthedocs.io/en/stable/) [v 6.+]
- [rdflib-jsonld](https://pypi.org/project/rdflib-jsonld/) [v 0.6.2]
- [ro-crate-py](https://github.com/ResearchObject/ro-crate-py) [v 0.7.0]
- [pyyaml](https://pypi.org/project/PyYAML/) [v 6.0]
- [Node.js](https://nodejs.org/) [v 10.24.0+]
- Available storage ~160GB for databases

### Storage while running

Depending on the analysis you are about to run, disk requirements vary.
Indicatively, you may have a look at the metaGOflow publication for computing resources used in various cases.

## Installation

### 1. Dependencies

#### Ensure that `Node.js` is installed on your system before running `metaGOflow`

If you have root access to your system, you can run the commands below to install it:

##### DEBIAN/UBUNTU
```bash
sudo apt-get update -y
sudo apt-get install -y nodejs
```

##### RH/CentOS
```bash
sudo yum install rh-nodejs<stream version> (e.g. rh-nodejs10)
```

#### Setting the environment using Conda

- ```bash
  conda create -n EOSC-CWL python=3.8
  ```

- ```bash
  conda activate EOSC-CWL
  ```

- ```bash
  pip install cwlref-runner cwltool[all] rdflib-jsonld rocrate pyyaml
  ```

- ```bash
conda activate EOSC-CWL
``` 

### 2. Get the EOSC-Life marine GOs workflow

```bash
git clone https://github.com/emo-bon/MetaGOflow
cd MetaGOflow
```

### 3. Download necessary databases (~160GB)

You can download databases for the EOSC-Life GOs workflow by running the
`download_dbs.sh` script under the `Installation` folder.

```bash
bash Installation/download_dbs.sh -f [Output Directory e.g. ref-dbs] 
```
If you have one or more already in your system, then create a symbolic link pointing
at the `ref-dbs` folder or at one of its subfolders/files.

The final structure of the DB directory should be like the following:

````bash
user@server:~/MetaGOflow: ls ref-dbs/
db_kofam/  diamond/  eggnog/  GO-slim/  interproscan-5.57-90.0/  kegg_pathways/  kofam_ko_desc.tsv  Rfam/  silva_lsu/  silva_ssu/
````