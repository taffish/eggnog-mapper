# eggnog-mapper

TAFFISH wrapper for eggNOG-mapper 2.1.15, a functional annotation tool that
assigns orthology-based annotations to proteins, CDS, genomes, transcriptomes,
and metagenomic gene catalogs using eggNOG databases.

Package identity:

- name: `eggnog-mapper`
- command: `taf-eggnog-mapper`
- version: `2.1.15-r1`
- kind: `tool`
- image: `ghcr.io/taffish/eggnog-mapper:2.1.15-r1`
- upstream: eggNOG-mapper tag `v2.1.15`
- runtime version: `emapper-2.1.15`
- expected upstream database version: eggNOG DB `5.0.2`
- app license: Apache-2.0
- upstream license: AGPL-3.0-only, based on upstream `LICENSE.txt`

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install eggnog-mapper
```

Install the exact release:

```sh
taf install eggnog-mapper 2.1.15-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Database Boundary

This app intentionally does not bundle the production eggNOG database. The
full DIAMOND, MMseqs2, HMMER, Pfam, novel-families, and annotation databases
are large, versioned scientific resources and should live in a user-provided
persistent directory.

Create and populate a host directory, then pass it to eggNOG-mapper with
`--data_dir`:

```sh
mkdir -p eggnog-data
taf-eggnog-mapper download_eggnog_data.py --data_dir "$PWD/eggnog-data"
```

For non-interactive downloads, use upstream's `-y` flag:

```sh
taf-eggnog-mapper download_eggnog_data.py --data_dir "$PWD/eggnog-data" -y
```

Downloading databases requires network access. Offline and flow-oriented runs
should pre-populate `eggnog-data/` and then run annotation against that
directory. The default container filesystem is not a good place for production
databases because it is not intended to be a persistent project data store.

eggNOG-mapper 2.1.15 is a v2 release and expects eggNOG DB 5.0.2. Databases
from the development v3/eggNOG v7 line are not interchangeable with this app.

## Usage

Show TAFFISH app help:

```sh
taf-eggnog-mapper --help
```

Show the TAFFISH package version:

```sh
taf-eggnog-mapper --version
```

Show upstream eggNOG-mapper help and version:

```sh
taf-eggnog-mapper -- --help
taf-eggnog-mapper -- --version
taf-eggnog-mapper emapper.py --version
```

Run protein annotation with DIAMOND:

```sh
taf-eggnog-mapper \
  -m diamond \
  -i proteins.fa \
  --itype proteins \
  --data_dir "$PWD/eggnog-data" \
  -o sample \
  --output_dir results \
  --cpu 8
```

Run a two-step search and annotation workflow:

```sh
taf-eggnog-mapper \
  -m diamond \
  -i proteins.fa \
  --itype proteins \
  --data_dir "$PWD/eggnog-data" \
  -o sample \
  --output_dir results \
  --no_annot \
  --cpu 8

taf-eggnog-mapper \
  -m no_search \
  --annotate_hits_table results/sample.emapper.seed_orthologs \
  --data_dir "$PWD/eggnog-data" \
  -o sample \
  --output_dir results
```

Run genome or metagenome annotation with upstream Prodigal gene prediction:

```sh
taf-eggnog-mapper \
  -m diamond \
  -i contigs.fa \
  --itype genome \
  --genepred prodigal \
  --data_dir "$PWD/eggnog-data" \
  -o genome_sample \
  --output_dir results \
  --cpu 8
```

Use MMseqs2 search if the MMseqs2 eggNOG database has been downloaded:

```sh
taf-eggnog-mapper \
  -m mmseqs \
  -i proteins.fa \
  --itype proteins \
  --data_dir "$PWD/eggnog-data" \
  -o sample_mmseqs \
  --output_dir results \
  --cpu 8
```

Use the standalone HMM mapper helper:

```sh
taf-eggnog-mapper hmm_mapper.py \
  -i proteins.fa \
  -d "$PWD/eggnog-data/hmmer/bact/bact.hmm" \
  -o sample_hmm \
  --output_dir results
```

Because command mode is enabled, helper scripts and bundled runtime tools are
called by naming the command explicitly:

```sh
taf-eggnog-mapper download_eggnog_data.py --help
taf-eggnog-mapper create_dbs.py --help
taf-eggnog-mapper hmm_mapper.py --help
taf-eggnog-mapper diamond --version
taf-eggnog-mapper hmmsearch -h
taf-eggnog-mapper mmseqs version
taf-eggnog-mapper prodigal -v
```

For option-leading arguments sent to the default upstream command `emapper.py`,
use the TAFFISH `--` separator:

```sh
taf-eggnog-mapper -- --help
taf-eggnog-mapper -- --version
```

## What Is Packaged

The container installs eggNOG-mapper from the official `v2.1.15` source archive
and verifies the archive SHA-256 checksum. The runtime includes:

- eggNOG-mapper Python scripts: `emapper.py`, `download_eggnog_data.py`,
  `create_dbs.py`, `hmm_mapper.py`, `hmm_server.py`, and `hmm_worker.py`
- Python runtime packages from Debian: Biopython, psutil, and XlsxWriter
- search and gene prediction backends: DIAMOND, source-built HMMER/Easel,
  MMseqs2, and Prodigal
- shell helpers used by upstream download and database-preparation scripts:
  `wget`, `curl`, `gzip`, `tar`, `awk`, `sed`, `grep`, and Bash

The upstream source archive contains prebuilt helper binaries. This TAFFISH
image replaces those package-local binaries with native commands on PATH:
DIAMOND, MMseqs2, and Prodigal come from Debian packages, while HMMER/Easel is
compiled from the official HMMER 3.4 source tarball so both `linux/amd64` and
`linux/arm64` builds use native runtime tools.

The image keeps a small upstream test fixture under
`/opt/eggnog-mapper/test-fixtures` only for build and smoke validation. That
fixture is not a production eggNOG database.

## Outputs

Typical `emapper.py` outputs include:

- `<prefix>.emapper.seed_orthologs`
- `<prefix>.emapper.annotations`
- `<prefix>.emapper.orthologs`, when ortholog reporting is enabled
- `<prefix>.emapper.pfam`, when Pfam annotation is enabled
- `<prefix>.emapper.genepred.fasta` and `<prefix>.emapper.genepred.gff`, for
  gene-prediction modes
- optional decorated GFF output, when GFF decoration is requested

Use `--output_dir` and `-o` to keep outputs predictable.

## Platform

The image is built for native `linux/amd64` and `linux/arm64`. The app avoids
using upstream's package-local prebuilt x86 binaries at runtime and instead
uses native DIAMOND, HMMER/Easel, MMseqs2, and Prodigal commands.

## Boundaries

This is a tool app, not a TAFFISH flow. It exposes upstream eggNOG-mapper and
does not perform read QC, assembly, gene calling outside upstream options,
workflow orchestration, database provenance management, or downstream summary
reporting.

Production eggNOG databases, Pfam databases, HMMER taxonomic databases,
MMseqs2 databases, novel-families databases, reference proteomes, and project
annotation bundles are not included. Runtime database downloads need network
access and a writable persistent `--data_dir`.

Smoke tests validate the upstream version/help surfaces, download simulation,
native helper executables, a real DIAMOND-backed annotation path using a small
upstream fixture, and `hmm_mapper.py` with a small custom HMM fixture. They do
not download full eggNOG databases, validate every taxonomic scope, or assess
biological suitability for a production annotation project.

The TAFFISH app packaging files are Apache-2.0. The packaged upstream
eggNOG-mapper software is distributed under the upstream repository license.
The repository `LICENSE.txt` is AGPL-3.0 text, while upstream Python package
metadata in `setup.cfg` says GPLv3; this app records the repository license as
the upstream license. Downloaded eggNOG databases and other external resources
may carry their own terms and are not bundled in this app.

## Upstream

- repository: <https://github.com/eggnogdb/eggnog-mapper>
- release: <https://github.com/eggnogdb/eggnog-mapper/releases/tag/v2.1.15>
- source archive: <https://github.com/eggnogdb/eggnog-mapper/archive/refs/tags/v2.1.15.tar.gz>
- v2 paper: <https://doi.org/10.1093/molbev/msab293>
- eggNOG 5.0 paper: <https://doi.org/10.1093/nar/gky1085>

If you use eggNOG-mapper in academic work, cite the upstream paper:

- Cantalapiedra et al. 2021, eggNOG-mapper v2, doi: `10.1093/molbev/msab293`,
  PMID: `34597405`
- Huerta-Cepas et al. 2019, eggNOG 5.0, doi: `10.1093/nar/gky1085`,
  PMID: `30418610`

Also cite the search backend used in your run, such as DIAMOND, HMMER,
MMseqs2, or Prodigal, following the upstream citation guidance.
