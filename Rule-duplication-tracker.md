
### `fetch_from_genbank` rule

```
rule fetch_from_genbank:
    output:
        genbank_ndjson="data/genbank.ndjson",
    shell:
        """
        ./bin/fetch-from-genbank > {output.genbank_ndjson}
        """
```

* [monkeypox/blob/master/ingest/workflow/snakemake_rules/fetch_sequences.smk#LL17-L23C12](https://github.com/nextstrain/monkeypox/blob/master/ingest/workflow/snakemake_rules/fetch_sequences.smk#LL17-L23C12)
* (code variant2) [PR monkeypox/blob/master/ingest/workflow/snakemake_rules/fetch_sequences.smk#L17-L23](https://github.com/j23414/monkeypox/blob/master/ingest/workflow/snakemake_rules/fetch_sequences.smk#L17-L23)
* (code variant1) [rsv/blob/master/ingest/workflow/snakemake_rules/fetch_sequences.smk#L16-L44](https://github.com/nextstrain/rsv/blob/master/ingest/workflow/snakemake_rules/fetch_sequences.smk#L16-L44)
* (code variant2) [dengue/blob/new_ingest/ingest/workflow/snakemake_rules/fetch_sequences.smk#L26-L51](https://github.com/nextstrain/dengue/blob/new_ingest/ingest/workflow/snakemake_rules/fetch_sequences.smk#L26-L51)
* (code variant2.2) [zika/blob/ingest/ingest/workflow/snakemake_rules/fetch_sequences.smk#L22-L51](https://github.com/nextstrain/zika/blob/ingest/ingest/workflow/snakemake_rules/fetch_sequences.smk#L22-L51) <- this one
* (code variant2.2) [ebola/blob/ingest/ingest/workflow/snakemake_rules/fetch_sequences.smk#L16-L45](https://github.com/nextstrain/ebola/blob/ingest/ingest/workflow/snakemake_rules/fetch_sequences.smk#L16-L45)
* (code variant3) [ncov-ingest/blob/master/workflow/snakemake_rules/fetch_sequences.smk#L46-L138](https://github.com/nextstrain/ncov-ingest/blob/master/workflow/snakemake_rules/fetch_sequences.smk#L46-L138)

Reusable Snakemake v6 Rule

```
from doctest import debug_script
from snakemake.utils import min_version

# 1) Import rules from modules
module fetch_sequences:
    snakefile:
        github(
            "nextstrain/zika",
            path="ingest/workflow/snakemake_rules/fetch_sequences.smk",
            branch="ingest",
        )

# 2) Connect inputs and outputs
use rule fetch_from_genbank from fetch_sequences as fetch_pathogen with:
    params:
        ncbi_taxon_id="101010"
    output:
        genbank_ndjson="data/genbank_pathogen.ndjson"
```

```
snakemake --snakefile local.smk -c 1 fetch_pathogen
```
