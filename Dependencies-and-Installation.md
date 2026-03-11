<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;Dependencies</h2>



- **Python 3.8+**

- **pandas**, **numpy**, **pysam**, **psutil** (Python libraries)

- **Bowtie2** or **Hisat2** - Read aligners

- **Salmon** - Quantification

- **Samtools** - BAM/SAM processing

- **Diamond** (optional, for reference-based analysis)



#### Ubuntu/Debian:

```bash

sudo apt-get install bowtie2 hisat2 salmon samtools diamond

pip install pandas numpy pysam psutil

```



<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;Installation</h2>



1. Clone the repository:

```bash

git clone https://github.com/ericbretz/transrate2.git

cd TransRate2

```



2. (Optional) Set up a virtual environment and install Python dependencies:

```bash

python3 -m venv venv

source venv/bin/activate

pip install pandas numpy pysam psutil

```

