## **A comprehensive benchmark of graph-based genetic variant genotyping algorithms on plant genomes for creating an accurate ensemble pipeline**

Welcome to the wiki page that provides comprehensive details on the code utilized by the genome graph software featured in the EVG article. In this article, we have tested eight commonly used software which include [VG-MAP][VG_url], [VG-Giraffe][VG_url], [GraphAligner][GraphAligner_url], [Paragraph][Paragraph_url], [BayesTyper][BayesTyper_url], [GraphTyper2][GraphTyper2_url], [PanGenie][PanGenie_url] and [Gramtools][Gramtools_url].

[VG_url]: https://github.com/vgteam/vg
[GraphAligner_url]: https://github.com/maickrau/GraphAligner
[Paragraph_url]: https://github.com/Illumina/paragraph
[BayesTyper_url]: https://github.com/bioinformatics-centre/BayesTyper
[GraphTyper2_url]: https://github.com/DecodeGenetics/graphtyper
[PanGenie_url]: https://github.com/eblerjana/pangenie
[Gramtools_url]: https://github.com/iqbal-lab-org/gramtools

### BWA MEM
---
<hr style="border: none; border-top: 1px solid black;">
The data utilized in this study is described in the accompanying article. Our initial step involved using bwa to compare the second-generation data with the reference genome, consequently producing bam files for downstream analysis with Paragraph, BayesTyper, and GraphTyper2.
