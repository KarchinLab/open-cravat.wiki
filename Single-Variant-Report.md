OpenCRAVAT provides a whole-page variant report for an individual variant. The Single Variant Report page is pre-configured for its layout and thus needs the following modules to be installed for it to work properly.

```
lollipop
hgvs
chasmplus
civic
cosmic
cgc
cgl
target
gnomad
thousandgenomes
hgdp
esp6500
abraom
uk10k_cohort
pharmgkb
clinvar
clingen
denovo
gwas_catalog
ess_gene
gnomad_gene
prec
phi
ghis
loftool
interpro
gtex
rvis
ncbigene
vest
mutpred1
mutation_assessor
fathmm
phdsnpg
phastcons
phylop
linsight
ncrna
pseudogene
biogrid
intact
ndex
mupit
```

The Single Variant Report page is launched with the following URL scheme:

```
http(s)://<OpenCRAVAT GUI domain>/result/nocache/variant.html?chrom=<chromosome>&pos=<genomic position>&ref_base=<reference base(s)>&alt_base=<alternate base(s)>
```

For example, 
```
https://localhost:8060/result/nocache/variant.html?chrom=chr1&pos=12777320&ref_base=C&alt_base=T
```

If you open this URL the first time after starting `oc gui`, it will take some time to open since all the gene mapper and the needed annotators need to be loaded.

Single Variant Report page has the following sections.

* Variant Annotations

![variant annotations](/figures/single-variant-report-variant-annotations.png)

Basic information on the input variant, mapping to genes with variant consequences, mapping to UniProt, HGVS notation of variant consequences, and a protein diagram showing the location of the variant as well as Pfam and UniProt domain annotations are shown.

