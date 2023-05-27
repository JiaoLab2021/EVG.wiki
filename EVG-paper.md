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

## Data

The data utilized in EVG is described in the article. For convenience, let's assume the following file names for the input:
* `read.1.fq.gz` and `read.2.fq.gz`
* `refgenome.fa`
* `input.vcf.gz`

## BWA MEM

Our initial step involved using [BWA][BWA_url] to map the second-generation data with the reference genome, consequently producing BAM file for downstream analysis with [Paragraph][Paragraph_url], [BayesTyper][BayesTyper_url] and [GraphTyper2][GraphTyper2_url].

```shell
# get the BAM file
bwa mem -R '@RG\tID:foo\tSM:bar\tLB:library1' -t 10 refgenome.fa read.1.fq.gz read.2.fq.gz | samtools view -b -S | samtools sort --write-index -@ 8 -o out.bam
```

## VG MAP

To begin, the initial step involves building a genome graph and creating index:

```shell
# vg autoindex
vg autoindex -T ./temp/ -M 50G -t 10 -R XG --workflow map -r refgenome.fa -v input.vcf.gz -p out
# vg snarls
vg snarls -t 10 out.xg 1>out.snarls
```

Next, the sequencing reads are aligned to the graph:

```shell
# vg map
vg map -t 10 -g out.gcsa -x out.xg -f read.1.fq.gz -f read.2.fq.gz 1>out.gam
```

Finally, genotyping the variants in the graph using the `out.gam` file:

```shell
# vg pack
vg pack -t 10 -x out.xg -g out.gam -o out.pack
# vg call
vg call -t 10 -s out out.xg -k out.pack -r out.snarls 1>out.vcf
```

## VG Giraffe

Similar to `VG MAP`, the initial step involves building a genome graph and creating index:

```shell
# vg autoindex
vg autoindex -T ./temp/ -M 50G -t 10 -R XG --workflow giraffe -r refgenome.fa -v input.vcf.gz -p out
# vg snarls
vg snarls -t 10 out.xg 1>out.snarls
```

Next, the sequencing reads are aligned to the graph:

```shell
# vg giraffe
vg giraffe -t 10 -x out.xg -Z out.giraffe.gbz -m out.min -d out.dist -f read.1.fq.gz -f read.2.fq.gz 1>out.gam
```

Finally, genotyping the variants in the graph using the `out.gam` file:

```shell
# vg pack
vg pack -t 10 -x out.xg -g out.gam -o out.pack
# vg call
vg call -t 10 -s out out.xg -k out.pack -r out.snarls 1>out.vcf
```

## GraphAligner

Similar to `VG MAP`, the initial step involves building a genome graph and creating index:

```shell
# vg construct
vg construct -t 10 -r refgenome.fa -v input.vcf.gz 1>out.vg
# vg index
vg index -t 10 -x out.xg out.vg
# vg snarls
vg snarls -t 10 out.xg 1>out.snarls
```

Next, the sequencing reads are aligned to the graph:

```shell
# GraphAligner
GraphAligner -t 10 -g out.vg -x vg -f read.1.fq.gz -f read.2.fq.gz -a out.gam
```

Finally, genotyping the variants in the graph using the `out.gam` file:

```shell
# vg pack
vg pack -t 10 -x out.xg -g out.gam -o out.pack
# vg call
vg call -t 10 -s out out.xg -k out.pack -r out.snarls 1>out.vcf
```

## Paragraph

The required input files for [Paragraph][Paragraph_url] include a reference genome, a VCF file, and a configuration file that specifies the path path to BAM file. The configuration file format is specified below:

```shell
id      path      depth     read length
out     out.bam   30        150
```
