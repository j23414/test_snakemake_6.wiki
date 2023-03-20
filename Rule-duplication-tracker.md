
### Fetch from GenBank rule(s)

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

### Geolocation Rules

```
rule fetch_general_geolocation_rules:
    output:
        general_geolocation_rules="data/general-geolocation-rules.tsv",
    params:
        geolocation_rules_url=config["transform"]["geolocation_rules_url"],
    shell:
        """
        curl {params.geolocation_rules_url} > {output.general_geolocation_rules}
        """


rule concat_geolocation_rules:
    input:
        general_geolocation_rules="data/general-geolocation-rules.tsv",
        local_geolocation_rules=config["transform"]["local_geolocation_rules"],
    output:
        all_geolocation_rules="data/all-geolocation-rules.tsv",
    shell:
        """
        cat {input.general_geolocation_rules} {input.local_geolocation_rules} >> {output.all_geolocation_rules}
        """
```

* [monkeypox/blob/master/ingest/workflow/snakemake_rules/transform.smk#L16-L36](https://github.com/nextstrain/monkeypox/blob/master/ingest/workflow/snakemake_rules/transform.smk#L16-L36)
* [rsv/blob/master/ingest/workflow/snakemake_rules/transform.smk#L15-L34](https://github.com/nextstrain/rsv/blob/master/ingest/workflow/snakemake_rules/transform.smk#L15-L34)
* (code variant1)[zika/blob/ingest/ingest/workflow/snakemake_rules/transform.smk#L16-L47](https://github.com/nextstrain/zika/blob/ingest/ingest/workflow/snakemake_rules/transform.smk#L16-L47) <- this one
* (code variant1)[dengue/blob/new_ingest/ingest/workflow/snakemake_rules/transform.smk#L16-L47)
](https://github.com/nextstrain/dengue/blob/new_ingest/ingest/workflow/snakemake_rules/transform.smk#L16-L47)
* (code variant1)[ebola/blob/ingest/ingest/workflow/snakemake_rules/transform.smk#L16-L47](https://github.com/nextstrain/ebola/blob/ingest/ingest/workflow/snakemake_rules/transform.smk#L16-L47)

```
from doctest import debug_script
from snakemake.utils import min_version

if not config:
    configfile: "config/config.yaml"

# 1) Import rules from modules
module transform:
    snakefile:
        github(
            "nextstrain/zika",
            path="ingest/workflow/snakemake_rules/transform.smk",
            branch="ingest",
        )
    config:
        config

# 2) Connect inputs and outputs
use rule fetch_general_geolocation_rules from transform with:
    output:
        general_geolocation_rules="data/general-geolocation-rules.tsv",
    params:
        geolocation_rules_url="https://raw.githubusercontent.com/nextstrain/ncov-ingest/master/source-data/gisaid_geoLocationRules.tsv",

use rule concat_geolocation_rules from transform with:
    input:
        general_geolocation_rules="data/general-geolocation-rules.tsv",
        local_geolocation_rules="source-data/geolocation-rules.tsv",
    output:
        all_geolocation_rules="data/all-geolocation-rules.tsv",
```

```
mkdir source-data
touch source-data/geolocation-rules.tsv
mkdir config
wget https://raw.githubusercontent.com/nextstrain/zika/ingest/ingest/config/config.yaml
mv config.yaml config/.
snakemake --snakefile local.smk -c 1 concat_geolocation_rules
```

Needs to pull original config file, push one order down, to allow for multiple config sections per module.

* https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html#use-with-modules

### Transform rule

```
rule transform:
    input:
        sequences_ndjson="data/sequences.ndjson",
        all_geolocation_rules="data/all-geolocation-rules.tsv",
    output:
        metadata="data/metadata_raw.tsv",
        sequences="data/sequences.fasta",
    log:
        "logs/transform.txt",
    params:
        field_map=config["transform"]["field_map"],
        strain_regex=config["transform"]["strain_regex"],
        strain_backup_fields=config["transform"]["strain_backup_fields"],
        date_fields=config["transform"]["date_fields"],
        expected_date_formats=config["transform"]["expected_date_formats"],
        articles=config["transform"]["titlecase"]["articles"],
        abbreviations=config["transform"]["titlecase"]["abbreviations"],
        titlecase_fields=config["transform"]["titlecase"]["fields"],
        authors_field=config["transform"]["authors_field"],
        authors_default_value=config["transform"]["authors_default_value"],
        abbr_authors_field=config["transform"]["abbr_authors_field"],
        annotations=config["transform"]["annotations"],
        annotations_id=config["transform"]["annotations_id"],
        metadata_columns=config["transform"]["metadata_columns"],
        id_field=config["transform"]["id_field"],
        sequence_field=config["transform"]["sequence_field"],
    shell:
        """
        (cat {input.sequences_ndjson} \
            | ./bin/transform-field-names \
                --field-map {params.field_map} \
            | ./bin/transform-string-fields --normalize \
            | ./bin/transform-strain-names \
                --strain-regex {params.strain_regex} \
                --backup-fields {params.strain_backup_fields} \
            | ./bin/transform-date-fields \
                --date-fields {params.date_fields} \
                --expected-date-formats {params.expected_date_formats} \
            | ./bin/transform-genbank-location \
            | ./bin/transform-string-fields \
                --titlecase-fields {params.titlecase_fields} \
                --articles {params.articles} \
                --abbreviations {params.abbreviations} \
            | ./bin/transform-authors \
                --authors-field {params.authors_field} \
                --default-value {params.authors_default_value} \
                --abbr-authors-field {params.abbr_authors_field} \
            | ./bin/apply-geolocation-rules \
                --geolocation-rules {input.all_geolocation_rules} \
            | ./bin/merge-user-metadata \
                --annotations {params.annotations} \
                --id-field {params.annotations_id} \
            | ./bin/ndjson-to-tsv-and-fasta \
                --metadata-columns {params.metadata_columns} \
                --metadata {output.metadata} \
                --id-field {params.id_field} \
                --sequence-field {params.sequence_field} ) 2>> {log}
        """
```

* [monkeypox/blob/master/ingest/workflow/snakemake_rules/transform.smk#L39-L96](https://github.com/nextstrain/monkeypox/blob/master/ingest/workflow/snakemake_rules/transform.smk#L39-L96)

```
from doctest import debug_script
from snakemake.utils import min_version

if not config:
    configfile: "config/config.yaml"

# 1) Import rules from modules
module transform:
    snakefile:
        github(
            "nextstrain/zika",
            path="ingest/workflow/snakemake_rules/transform.smk",
            branch="ingest",
        )
    config:
        config

use rule transform from transform as transform with:
    input:
        sequences_ndjson="data/genbank_pathogen.ndjson",
        all_geolocation_rules="data/all-geolocation-rules.tsv",
    output:
        metadata="data/metadata_raw.tsv",
        sequences="data/sequences.fasta",
  
```

```
snakemake --snakefile local.smk -c 1 transform
```

### Using Snakemake v6 Modularity features

Since Snakemake v6, snakemake rules can be modularized and connected, reducing rule duplication across repositories. 

* https://snakemake.readthedocs.io/en/stable/snakefiles/modularization.html#snakefiles-modules

An example modular pipeline from `fetch_sequences` through `transform` is provided below:

```
from doctest import debug_script
from snakemake.utils import min_version

if not config:
    configfile: "config/config.yaml"

# 1) Import rules from modules
module fetch_sequences:
    snakefile:
        github(
            "nextstrain/zika",
            path="ingest/workflow/snakemake_rules/fetch_sequences.smk",
            branch="ingest",
        )

module transform_module:
    snakefile:
        github(
            "nextstrain/zika",
            path="ingest/workflow/snakemake_rules/transform.smk",
            branch="ingest",
        )
    config:
        config

# 2) Connect inputs and outputs
use rule fetch_from_genbank from fetch_sequences as fetch_pathogen with:
    params:
        ncbi_taxon_id="64320"
    output:
        genbank_ndjson="data/genbank_pathogen.ndjson"

use rule fetch_general_geolocation_rules from fetch_sequences as fetch_general_geolocation with:
    output:
        general_geolocation_rules="data/general-geolocation-rules.tsv",
    params:
        geolocation_rules_url=config["transform"]["geolocation_rules_url"],

use rule concat_geolocation_rules from fetch_sequences as concat_geolocation with:
    input:
        general_geolocation_rules="data/general-geolocation-rules.tsv",
        local_geolocation_rules=config["transform"]["local_geolocation_rules"],
    output:
        all_geolocation_rules="data/all-geolocation-rules.tsv",

use rule transform from transform_module as transform_pathogen with:
    input:
        sequences_ndjson="data/genbank_pathogen.ndjson",
        all_geolocation_rules="data/all-geolocation-rules.tsv",
    output:
        metadata="data/metadata_raw.tsv",
        sequences="data/sequences.fasta",
    log:
        "logs/transform.txt",
```