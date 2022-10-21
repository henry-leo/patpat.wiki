## Patpat Runtime Environment

```
patpat_env/
    |-- logs/
    |-- tmp/
    |-- result/
    |-- proteome/
```
```python
import patpat.utility as utility
utility.init()
utility.initiate_uniprot_proteome_catalog()
```
```
patpat_env/
    |-- proteome/
        |-- UP_README_yyyy-mm-dd
```