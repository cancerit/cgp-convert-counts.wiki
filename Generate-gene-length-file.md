`gtftools.py` can be used to generate gene length files for other scripts in this project to use.

The script takes a GTF file as input. With option `--gene-length` (or `-l`), a tsv file containing mean, median, max and merging exon lengths of isoforms is generated. It's merging exon lengths that are of our interest. 

As an example, if generating gene length file from GTF file `ensembl.gtf`, we can use this command:

```bash
gtftools.py -l ensembl.gene_length.tsv ensembl.gtf
```

A new file `ensembl.gene_length.tsv` will be generated upon completion of the command.
