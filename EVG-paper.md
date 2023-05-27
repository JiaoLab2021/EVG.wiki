## **A comprehensive benchmark of graph-based genetic variant genotyping algorithms on plant genomes for creating an accurate ensemble pipeline**

Welcome to the wiki page that provides comprehensive details on the code utilized by the genome graph software featured in the EVG article. In this article, we have tested eight commonly used software which include [VG-MAP][VG_url], [VG-Giraffe][VG_url], [GraphAligner][GraphAligner_url], [Paragraph][Paragraph_url], [BayesTyper][BayesTyper_url], [GraphTyper2][GraphTyper2_url], [PanGenie][PanGenie_url] and [Gramtools][Gramtools_url].

[VG_url]: https://github.com/vgteam/vg
[GraphAligner_url]: https://github.com/maickrau/GraphAligner
[Paragraph_url]: https://github.com/Illumina/paragraph
[BayesTyper_url]: https://github.com/bioinformatics-centre/BayesTyper
[GraphTyper2_url]: https://github.com/DecodeGenetics/graphtyper
[PanGenie_url]: https://github.com/eblerjana/pangenie
[Gramtools_url]: https://github.com/iqbal-lab-org/gramtools
[BWA_url]: https://github.com/lh3/bwa

## Input files

The data utilized in EVG is described in article. Now, let us assume the following filenames for the input files:
* `read.1.fq.gz` and `read.2.fq.gz`
* `refgenome.fa`
* `input.vcf`

## BWA MEM

Our initial step involved using [BWA][BWA_url] to map the second-generation data with the reference genome, consequently producing BAM file for downstream analysis with [Paragraph][Paragraph_url], [BayesTyper][BayesTyper_url] and [GraphTyper2][GraphTyper2_url].

```shell
# get the BAM file
bwa mem -R '@RG\tID:foo\tSM:bar\tLB:library1' -t 10 refgenome.fa read.1.fq.gz read.2.fq.gz | samtools view -b -S | samtools sort --write-index -@ 8 -o out.bam
```

