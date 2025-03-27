## Installation
Thank you for your interest in Patpat, your use is our greatest support!
### Python Version
Patpat supports Python’s version 3.8 and above.

### Dependencies
When Patpat is installed, some packages are automatically installed, as shown below.

* [Requests](https://requests.readthedocs.io/en/latest/) is used to visit the database API.
* [Pyteomics](https://pyteomics.readthedocs.io/en/latest/index.html) is used to process some data formats of biology.
For example, Patpat implemented *In-Silico* enzymatic to FASTA files by Pyteomics.
* [tqdm](https://tqdm.github.io/) provides progress bar support.
* [pandas](https://pandas.pydata.org/docs/)

### Install Patpat from PyPI
**Note: This way will not get the latest updates**
```cmd
pip install patpat
```

### Pull via GitHub and install dependencies via UV (recommended)
Make sure you have the proper Python environment before installing (>=3.8)
```cmd
git clone https://github.com/PRIDE-Archive/pridepy.git

pip install uv
uv pip install -e .
```

Next, dive into [Quick Start](https://github.com/henry-leo/Patpat/wiki/Patpat-Runtime-Environment)!