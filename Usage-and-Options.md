
<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;Usage</h2>



### Basic Usage



```bash

python transrate2.py --assembly assembly.fasta --left reads_1.fq --right reads_2.fq

```



### Command Line Options




| Option             | Short | Description                                      | Default         |
|--------------------|-------|--------------------------------------------------|-----------------|
| `--assembly`       | `-a`  | Assembly file(s), comma separated                | *Required*      |
| `--left`           | `-l`  | Left reads file (FASTQ)                          |                 |
| `--right`          | `-r`  | Right reads file (FASTQ)                         |                 |
| `--reference`      | `-f`  | Reference file (FASTA, optional)                 |                 |
| `--bam`            | `-x`  | BAM file for pre-aligned reads                   |                 |
| `--output-dir`     | `-o`  | Output directory                                 | Current dir     |
| `--threads`        | `-t`  | Number of threads                                | `4`             |
| `--hisat2`         | `-s`  | Use Hisat2 aligner (default: Bowtie2)            | `False`         |
| `--bowtie2`        | `-b`  | Use Bowtie2 aligner                              | `True`          |
| `--clutter`        | `-c`  | Remove intermediate files                        | `False`         |
| `--quiet`          | `-q`  | Suppress terminal output                         | `False`         |
| `--nocolor`        |       | Disable colored terminal output                  | `False`         |
| `--config`         |       | Path to configuration file                       |                 |
| `--config-create`  |       | Create configuration template                    | `config.yaml`   |
| `--config-save`    |       | Save current arguments to config file            | `config.yaml`   |
| `--version`        | `-v`  | Print version                                    |                 |
| `--help`           | `-h`  | Display help message                             |                 |



> **Note:** TransRate2 supports a variety of input modes:
> - **Assembly-only mode**: Provide only `--assembly`
> - **Assembly + reads mode**: Provide `--assembly` with `--left` and/or `--right`
> - **BAM + assembly mode**: Provide `--bam` with `--assembly`
> - **BAM-only mode**: Provide only `--bam` with `--left` and/or `--right`
> - **Multi-assembly mode**: Provide multiple assemblies comma-separated to `--assembly`
> - **Reference-based analysis**: Add `--reference` to any mode for enhanced evaluation


<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;Configuration</h2>

#### Using configuration files (optional):
```bash
# Create a config template
python transrate2.py --config-create my_config.yaml

# Run with config file
python transrate2.py --config my_config.yaml

# Save current arguments to config
python transrate2.py -a assembly.fasta -l reads_1.fq -r reads_2.fq --config-save my_settings.yaml
```