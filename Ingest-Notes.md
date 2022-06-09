The current method is using NIH/NCBI Virus Variation: https://www.ncbi.nlm.nih.gov/genome/viruses/variation/

* Hatcher, E.L., Zhdanov, S.A., Bao, Y., Blinkova, O., Nawrocki, E.P., Ostapchuck, Y., Schäffer, A.A. and Brister, J.R., 2017. Virus Variation Resource–improved response to emergent viral outbreaks. Nucleic acids research, 45(D1), pp.D482-D490.

Simplified to only fetch accession

```
curl "https://www.ncbi.nlm.nih.gov/genomes/VirusVariation/vvsearch2/?fq=%7B%21tag%3DSeqType_s%7DSeqType_s%3A%28%22Nucleotide%22%29&fq=VirusLineageId_ss%3A%282697049%29&q=%2A%3A%2A&cmd=download&dlfmt=csv&fl=genbank_accession%3Aid&email=email%40somewhere.com" > ncbi_gb.ids

head ncbi_gb.ids 
#> genbank_accession
#> 6X2G_E
#> 6X2G_F
#> 6XEZ_P
#> 6XEZ_T
#> 6XQB_E
#> 6XQB_F
#> 6XRZ_A
#> 7AAP_P
#> 7AAP_T
```


NCBI has a new improved interface at NCBI Virus: https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/ or https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/virus?SeqType_s=Nucleotide 

Which seems to recommend `datasets` and `dataformat` but has been in early stages and uncertain if it downloads the entire dataset. 

* https://www.ncbi.nlm.nih.gov/datasets/docs/v1/download-and-install/

