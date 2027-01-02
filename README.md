# eggNOG-mapper

eggNOG-mapper assigns functional annotations to sequences based on their orthologs in eggNOG.

eggNOG-mapper is developed by the [eggNOG-mapper project](http://eggnog-mapper.embl.de). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `eggnog-mapper` · `3.0.1-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/eggnog-mapper/3.0.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/eggnog-mapper) and [GHCR](https://github.com/taffish/eggnog-mapper/pkgs/container/eggnog-mapper).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

eggNOG-mapper 3.0.1 defaults to `emapper.py` for functional annotation. Name a helper after the launcher to select it.

- **Reference data** — eggNOG 7 production data are separate. `download_eggnog_data.py` can contact the network even in simulation mode and can replace files. `eggnog-build-annotcache` builds the annotation cache and can delete matching temporary files.
- **Legacy helpers** — The v5 script `create_dbs.py` can delete FASTA files and temporary directories even in simulation mode. The bundled `hmm_server.py` and `hmm_worker.py` have unreliable readiness signals and are unsuitable for v3 searches.

Use isolated copies and fresh temporary storage. Resume and overwrite options can delete results or reuse stale files.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install eggnog-mapper 3.0.1-r1
```

## Data and Databases

<details>
<summary>External databases</summary>

This package includes a one-record regression file. Production databases,
optional reference sets and the separate upstream self-test archive stay
external. The code expects eggNOG DB `7.0.0` and data release `3.0`. Upstream
shares the data between patch releases and requires fresh data on a minor
version change.

Start in a writable project directory with enough free space. The first helper
call below previews the destination offline. It does not enumerate, download
or verify files. Run the last command only when ready to fetch the full data.

```sh
mkdir data
taf-eggnog-mapper download_eggnog_data.py --data_dir data -s -y --no-verify
taf-eggnog-mapper download_eggnog_data.py --data_dir data -y
```

The native helper uses [the upstream 3.0 data directory](https://data.cgmlab.org/eggnog-mapper/emapper-3.0/data/).
Allow for temporary copies, archive extraction, output and cache creation as
well as the sizes below. These are [upstream estimates](https://github.com/eggnogdb/eggnog-mapper/blob/v3.0.1/USAGE.md#databases).

| Purpose | Check in the data folder | Estimated space |
| --- | --- | --- |
| Core | `eggnog.db`, `eggnog_proteins.dmnd`, `eggnog.taxa.db`, `eggnog.taxa.db.traverse.pkl`, `go-basic.obo` | About 45 GB |
| Auxiliary indexes | `eggnog.db.taxids.bin`, `eggnog.db.fieldpresence.bin` when supplied | About 345 MB within core |
| Optional acceleration | `eggnog.db.annotcache`, fetched by default unless `--skip-annotcache` is used | About 17 GB on disk |
| MMseqs2 | `-M` requests `mmseqs.tar.gz`, including `mmseqs/mmseqs.db` and companion files | About 25 GB extra |
| Pfam | `-P` requests `pfam.tar.gz`, including `pfam/Pfam-A.hmm` and its associated files | Check the current archive and extraction requirements |

Check the terms, origin, release, sizes and independently obtained hashes for
each file before use or sharing. A manifest request returned HTTP 404 during
validation. The helper can continue with no checksum verification. Even `-s`
may fetch the manifest, wait or retry when the server is busy. Restrict
`--no-verify` to simulations. The annotation cache has its own download checks.
Do not rely on an exit code, a manifest or a filename as proof of completeness.
Use an empty destination. `-f` can replace files, and retries can skip stale or
partial files. Preserve old copies and validate a fresh download before switching.
Use only trusted SQLite files, pickle files, archives and caches.

#### Paths, mounts and reuse

Pass `--data_dir data` from the directory containing `data/`. For regular
mapper calls it overrides `EGGNOG_DATA_DIR` inside the container. The
packaged default folder is empty. Keep durable outputs in the mounted working
directory. Container-only paths and temporary space can disappear on exit.
To reuse a verified folder outside the project, choose one matching setting,
replace the host path and use `--data_dir /db`. Retain other required backend
arguments. Use a private writable copy for downloads and cache generation.

```sh
export TAFFISH_DOCKER_RUN_ARGS="-v /srv/eggnog:/db:ro"
export TAFFISH_PODMAN_RUN_ARGS="-v /srv/eggnog:/db:ro"
export TAFFISH_APPTAINER_RUN_ARGS="--bind /srv/eggnog:/db:ro"
```

For a shared installation, obtain permission for the users and data involved,
keep versions separate, and let one maintainer validate the read-only copy.
An individual user can follow the same approach under a private path. Some
indexes and temporary files need writable space. Supply prepared indexes or
use a private writable data copy when required.

#### Keep taxid caches separate

`emapper.py --no_annotation_cache` bypasses `eggnog.db.annotcache` only.
The mapper still looks for a taxid cache. In a writable database directory
it uses `eggnog.db.taxids.bin` next to the database. With a read-only
directory it uses `eggnog_taxids_*.bin` in Python's temporary directory.
That filename depends on the database path **inside the container**. Two
different folders mounted at `/db` can therefore select the same file if
they share temporary storage.

The mapper checks the file length without verifying the cache contents
against the database. In an amd64 Apptainer SIF test, a deliberately wrong
file of the expected length changed all six reference rows. Both the native
command and the wrapper exited 0 with six rows and 22 columns, even with
`--no_annotation_cache`. A fresh, empty private directory restored the
reference results. Reusing the correct cache with the same database also
matched. Preserve originals when replacing or rebuilding a database. Use a
verified, matching read-only data set and a fresh private temporary directory
with enough space for each database. Check values against trusted results
before accepting output.

Apptainer can share the host's `/tmp` by default. Check its actual location
and free space. On the test host, adding `--containall` left only 64 MiB
in the isolated `/tmp`. The self-test ran out of space. Keeping that
isolation and adding an empty private disk directory with `--workdir`
restored all four checks. Supply these Apptainer options through
`TAFFISH_APPTAINER_RUN_ARGS`, retaining the required binds. Capacity varies
by host and workload.

#### Small installation check

```sh
taf-eggnog-mapper --selftest --data_dir selftest --cpu 1
```

For this command only, `selftest/` is the extracted **bundle root** containing
`data/`, `fixtures/` and `golden/`. Obtain the trusted
[3.0.1 self-test archive](https://data.cgmlab.org/eggnog-mapper/emapper-3.0/selftest/eggnog-mapper-selftest-3.0.1.tar.gz)
and check it before extraction. The observed SHA-256 was
`ac68613af8717b7e0ebef871f0b6a3f5d19d73d6a6912d3aaf8cc9a59fe66da2`.
If a local root is absent or lacks one of these directories, upstream can
download and extract a temporary bundle without checking this digest.
Server rate limits and offline operation can prevent setup. Use the complete
local root for repeatable offline checks. Expect four input classes,
`SELF-TEST PASSED` and exit 0. The test does not validate a production DB.

</details>

## Quick Start

Provide a verified 3.0.1 test bundle extracted to `selftest/` with `data/`, `fixtures/` and `golden/` inside it. Allow ample temporary space. Incomplete inputs can trigger an unverified download.

```sh
taf-eggnog-mapper-v3.0.1-r1 --selftest --data_dir selftest --cpu 1
```

Look for `SELF-TEST PASSED` in the terminal and confirm an exit status of 0.

## Usage

### Commands

```sh
taf-eggnog-mapper --help
taf-eggnog-mapper --version
taf-eggnog-mapper --compile --version
taf-eggnog-mapper -- --help
taf-eggnog-mapper -- --version
taf-eggnog-mapper emapper.py --help
taf-eggnog-mapper download_eggnog_data.py --help
taf-eggnog-mapper eggnog-build-annotcache --help
```

The first two commands show TAFFISH information. `--compile` prints a shell
preview without running the command. Use `--` before wrapper-reserved native
options. Option-leading arguments normally go to `emapper.py`, while the first
plain word selects a command in the image. Arguments reach a generated shell
and some programs build shell commands internally. Use trusted, simple paths
and names without whitespace or shell metacharacters.

The native banner reports `emapper-3.0.1`. It can show an unknown DB even with
`--data_dir` because version handling runs first. It also mentions a legacy
novel-families DB version. Neither field validates a data installation.

<details>
<summary>Usage and outputs</summary>

For a protein FASTA in the project folder and verified external data, use
a new, private, writable results directory and fresh prefixes. The following
commands illustrate a full run and a separate two-step run. If you already
have a saved seed table, protect the files beside it as described below.

```sh
mkdir results
taf-eggnog-mapper -m diamond -i proteins.faa --itype proteins --data_dir data -o sample --output_dir results --cpu 1
taf-eggnog-mapper -m diamond -i proteins.faa --itype proteins --data_dir data -o split --output_dir results --no_annot --cpu 1
taf-eggnog-mapper -m no_search --annotate_hits_table results/split.emapper.seed_orthologs --data_dir data -o split --output_dir results --cpu 1
```

The main table is `results/sample.emapper.annotations`. Check the exit code,
header, 22 columns, expected query coverage and actual values before use.
The initial `.emapper.seed_orthologs` table uses integer v7 seed IDs. The
final table can report names instead. Archive matching hits, seed and sorted
seed files together. Diagnostics and temporary directories can remain on
failure. `--scratch_dir` requires working space and does not protect old
outputs. Use backups and fresh prefixes.

#### Protect files beside a saved seed table

In the second step, `--annotate_hits_table P` reads a saved table at path
`P`. Annotation or `--report_orthologs` uses a sorted copy. With
`--no_annot` and no ortholog report, the mapper skips this sort. When it
sorts, it creates or truncates `P.sorted.tmp` beside the input and renames
it to `P.sorted`, replacing any existing file. Both old files can be lost
even without `--override`. Changing `--output_dir` or `-o` leaves both
paths unchanged. Sorting can fail if the input directory is read-only.

`--resume` can reuse `P.sorted` if its modification time matches or exceeds
that of `P`, without checking its contents. In a test with an incomplete
sorted file the mapper exited 0 and returned only one of six expected rows.
Preserve the originals and their neighboring files. Copy **only the verified
table** into an empty, private, writable directory. Point
`--annotate_hits_table` at that copy and rerun without `--resume` in a new
output directory with a fresh prefix. Check expected query coverage and
compare each row's values with a trusted reference.

#### Capabilities

| Capability | Conditions and observed behavior |
| --- | --- |
| Default DIAMOND and `-m no_search` | The direct and two-step calls matched the small release reference tables. Supply matching v7 data for both steps. |
| `-m mmseqs` | Supply the optional MMseqs2 files or a compatible `--mmseqs_db`. Both native architectures ran small index and output checks. |
| CDS, genome and metagenome input | `--itype` selects the input class. Genome and metagenome default to Prodigal. Very short genomes can fail below 20 kb. The upstream genome self-test uses `--genepred search`. Check the plain `.emapper.genepred.fasta` and `.emapper.genepred.gff` in gene-prediction modes. |
| Reports and formats | `--report_orthologs` requests `.emapper.orthologs` and `--excel` requests `.emapper.annotations.xlsx`. Gzip and bzip2 inputs, XLSX structure and ortholog counts were checked. `--report_dropped` can write a `.emapper.dropped` log. |
| Annotation cache | A compatible `eggnog.db.annotcache` can be used automatically. Read the log and compare with `--no_annotation_cache`. A stale schema fell back to normal processing in the small test. Check the separate taxid cache as described above. |
| Cache builder | `eggnog-build-annotcache build-tsv --help` and `build-sidecar --help` describe the two sources. Supply matching inputs and an explicit, empty, private `--tmp` on the output filesystem. The default `/tmp` can cause a cross-device rename failure. A colliding temporary basename can be deleted. `--force` replaces the destination. Check the SQLite metadata and row count, and preserve the source. |
| Commands in the image | `diamond version`, `mmseqs version`, `prodigal -v`, `hmmsearch -h` and `hmmscan -h` are available through command mode. Prepend `taf-eggnog-mapper`. |

#### Native limitations and recovery

* `--override` removes outputs before a later error can be detected. `--resume`
  can remove `.emapper.annotations.xlsx` and `.emapper.no_annotations.fasta`
  even if the hits file is missing. It can reuse stale hits or sorted records.
  Back up first. Resume only an unchanged job on a copy. Use a fresh directory
  after any failed or changed run.
* With annotated rows, `--decorate_gff yes` and `--pfam_realign realign` or
  `denovo` failed in upstream 3.0.1 with `too many values to unpack (expected 10)`.
  Decoration exited 1 with different files depending on the input. The
  metagenome test left one annotation row. The protein test left all six
  matching 22-column rows but no data rows in `.emapper.decorated.gff`.
  Both Pfam runs left headers without data, before use of a full external
  Pfam collection. Check the exit status and contents of each requested
  file. Discard failed runs even if the main table looks complete.
  Omit those options and rerun with a new prefix in a fresh directory.
  Use the plain GFF and annotation table separately. Default Pfam columns
  and optional realignment are different operations.
* v3 removes `hmm_mapper.py`, `-m hmmer`, `-m cache`, `-m novel_fams`,
  `--dbmem`, legacy GO evidence filters and downloader switches including
  `-H` and `-F`. Use 2.1.15-r1 for those workflows. Review v3 taxonomic
  scope names using `--list_taxa --data_dir data`. Check the current
  [change log](https://github.com/eggnogdb/eggnog-mapper/blob/v3.0.1/CHANGELOG.md)
  before reusing earlier command lines.
* `create_dbs.py` still targets eggNOG 5. Even with `-s`, DIAMOND replaced
  the matching `.dmnd` and deleted the existing `.faa`. With `-m mmseqs`,
  the helper built a database and deleted the existing `.faa`. By default,
  indexing also deleted the entire matching `.mmseqs.tmp` directory,
  including files from a previous job. Adding `-x` preserved that directory
  in the test but still built the database and deleted the `.faa`. Avoid
  this helper for v7 data. Use only disposable copies in an isolated folder.
* The legacy `hmm_server.py` test did not produce its ready file within
  bounded checks. `hmm_worker.py` called localhost and reported readiness
  without a master, even with another host specified. Avoid these helpers for
  v3 searches. The package does not manage or expose a network service.

</details>

### TAFFISH help

```sh
taf-eggnog-mapper-v3.0.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/eggnog-mapper/3.0.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Production inputs include protein FASTA and external eggNOG 7 data. The output prefix identifies separate `.emapper.seed_orthologs` and `.emapper.annotations` files. Keep these in a persistent mounted directory, with private temporary space for each database.

## Technical Details

Release: [v3.0.1-r1](https://github.com/taffish/eggnog-mapper/tree/v3.0.1-r1) · [Package manifest](https://github.com/taffish/eggnog-mapper/blob/ee499f0e8c78d716606491f5cb187a78727630d8/taffish.toml) · Image: `ghcr.io/taffish/eggnog-mapper:3.0.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH tool `taf-eggnog-mapper` packages [eggNOG-mapper 3.0.1](https://github.com/eggnogdb/eggnog-mapper/tree/v3.0.1)
for command-line functional annotation through orthology assignment. The package
version is `3.0.1-r1`. Its default program is `emapper.py`. The container image
is `ghcr.io/taffish/eggnog-mapper:3.0.1-r1`.

**Upgrading from 2.1.15-r1** requires a separate eggNOG 7 data directory
and new outputs. Keep the previous package and its eggNOG 5.0.2 data together
to reproduce older work. Never resume a v2 run with v3.

</details>

<details>
<summary>Installation notes and alternatives</summary>

With TAFFISH and a configured container backend, install this version from the public index.

```sh
taf update
taf install eggnog-mapper 3.0.1-r1
```

To test a local checkout, use `taf install --from .` in the package root.
Make the corresponding image available to your chosen backend first. A local
source installation does not publish an image or install reference data.

</details>

<details>
<summary>Platforms and verification scope</summary>

Native Linux container tests covered Docker and rootless Podman on amd64 and
arm64, plus a read-only Apptainer SIF on amd64. Select one backend per command.

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-eggnog-mapper -- --version
TAFFISH_CONTAINER_BACKEND=podman taf-eggnog-mapper -- --version
TAFFISH_CONTAINER_BACKEND=apptainer taf-eggnog-mapper -- --version
```

The offline image checks cover executable discovery, versions, a native
extension round trip, a download simulation and a small DIAMOND search with
a source test record. Additional runtime checks used the separate upstream
test bundle. Full reference downloads, production datasets, every taxonomic
scope and scientific suitability are outside this software check.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: AGPL-3.0-only.

### Sources, notices and citation

* [Source archive](https://github.com/eggnogdb/eggnog-mapper/archive/refs/tags/v3.0.1.tar.gz)
  at `c0f688118f9be8884f894816942242e61eaa5703`. The source, dependencies and
  checksums used in the image are specified in `docker/Dockerfile`.
* TAFFISH packaging is Apache-2.0. Following the previous package,
  `upstream.license` records `AGPL-3.0-only` from the repository's
  `LICENSE.txt`. Upstream `setup.cfg` and installed metadata say GPLv3.
  The mapper and legacy server scripts and `eggnogmapper/common.py` retain
  GPLv2 wording. `eggnogmapper/utils.py` carries the ETE GPLv3-or-later notice.
  These statements remain different. See `/usr/local/share/licenses/eggnog-mapper`,
  `/usr/local/share/doc/eggnog-mapper` and the installed sources.
* [DIAMOND 2.1.24](https://github.com/bbuchfink/diamond/tree/v2.1.24) includes
  its GPLv3 text and bundled notices under `/opt/diamond/share/licenses`.
  Its trademark notice is in `/opt/diamond/share/doc`.
  [HMMER 3.4 and Easel](https://eddylab.org/software/hmmer/) retain their
  notices under `/opt/hmmer/share/doc/hmmer`. See `/usr/share/doc/*/copyright`
  for Debian components, including MMseqs2, Prodigal and Python dependencies.
  Review upstream conditions, source obligations and attribution before redistribution.
* The v5 data notice in `common.py` concerns v5. Verify v7 and each optional
  resource's terms separately. Database access, redistribution and shared use
  require appropriate permissions.
* Cite [Cantalapiedra et al., 2021](https://doi.org/10.1093/molbev/msab293)
  and [Hernández-Plaza et al., 2026](https://doi.org/10.1093/nar/gkaf1249)
  as requested by this tag, along with the tools actually used.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
