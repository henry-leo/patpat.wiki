## Patpat Runtime Environment
We need to create a directory `patpat_env` to enable Patpat to run properly,
which contains four subdirectories, as follows:
```
patpat_env/
    |-- logs/
    |-- tmp/
    |-- result/
    |-- proteome/
```
* `logs/` store logs
* `tmp/` store cache to enable breakpoint transfers
* `result/` store search results
* `proteome/` store the FASTA file describing the proteome sequence

### First run
The methods for building the runtime environment are encapsulated in the function `utility.init()`.
In addition, through function `utility.initiate_uniprot_proteome_catalog()`,
[Proteome index file](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/reference_proteomes/README) 
is possible to download from the UniProt database, which is the file necessary for Patpat to
download the proteome FASTA from UniProt.
```python
import patpat.utility as utility
utility.init()
utility.initiate_uniprot_proteome_catalog()
```
After running:
```
patpat_env/
    |-- proteome/
        |-- UP_README_yyyy-mm-dd
```

That should get Patpat up and running, so let's build a search config! 
[Build search config via QueryHub](https://github.com/henry-leo/Patpat/wiki/Build-search-config-via-QueryHub)