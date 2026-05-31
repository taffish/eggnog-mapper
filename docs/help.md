taf-eggnog-mapper 2.1.15-r1

TAFFISH tool app for eggNOG-mapper 2.1.15. The default upstream command is
emapper.py.

Important database note:
  Production eggNOG databases are not bundled in this image. Create a
  persistent host directory, download or provide the database there, and pass
  it with --data_dir on every annotation run.

  eggNOG-mapper 2.1.15 is a v2 release and expects eggNOG DB 5.0.2. It is not
  compatible with the development v3 / eggNOG v7 database line.

Usage:
  taf-eggnog-mapper --help
  taf-eggnog-mapper --version
  taf-eggnog-mapper -- --help
  taf-eggnog-mapper -- --version
  taf-eggnog-mapper [emapper.py options...]
  taf-eggnog-mapper helper-command [helper options...]

Wrapper options:
  --help       Show this TAFFISH help text.
  --version    Show the TAFFISH package version.
  --compile    Print generated shell instead of running it.
  --           Pass following option-leading arguments to emapper.py.

Default upstream command:
  emapper.py

Common helper commands:
  download_eggnog_data.py
  create_dbs.py
  hmm_mapper.py
  hmm_server.py
  hmm_worker.py
  diamond
  hmmsearch
  hmmscan
  mmseqs
  prodigal

Show upstream help and versions:
  taf-eggnog-mapper -- --help
  taf-eggnog-mapper -- --version
  taf-eggnog-mapper emapper.py --version
  taf-eggnog-mapper download_eggnog_data.py --help
  taf-eggnog-mapper hmm_mapper.py --help

Prepare a persistent database directory:
  mkdir -p eggnog-data
  taf-eggnog-mapper download_eggnog_data.py --data_dir "$PWD/eggnog-data"

Non-interactive download:
  taf-eggnog-mapper download_eggnog_data.py --data_dir "$PWD/eggnog-data" -y

Download planning without network transfer:
  taf-eggnog-mapper download_eggnog_data.py --data_dir "$PWD/eggnog-data" -s -y

Protein annotation with DIAMOND:
  taf-eggnog-mapper \
    -m diamond \
    -i proteins.fa \
    --itype proteins \
    --data_dir "$PWD/eggnog-data" \
    -o sample \
    --output_dir results \
    --cpu 8

Two-step search first, annotate later:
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

Genome annotation with Prodigal gene prediction:
  taf-eggnog-mapper \
    -m diamond \
    -i contigs.fa \
    --itype genome \
    --genepred prodigal \
    --data_dir "$PWD/eggnog-data" \
    -o genome_sample \
    --output_dir results \
    --cpu 8

MMseqs2 search mode:
  taf-eggnog-mapper \
    -m mmseqs \
    -i proteins.fa \
    --itype proteins \
    --data_dir "$PWD/eggnog-data" \
    -o sample_mmseqs \
    --output_dir results \
    --cpu 8

Standalone HMM mapper:
  taf-eggnog-mapper hmm_mapper.py \
    -i proteins.fa \
    -d "$PWD/eggnog-data/hmmer/bact/bact.hmm" \
    -o sample_hmm \
    --output_dir results

Command mode:
  The first non-option argument is treated as a command inside the same app
  environment. Use that form for helper scripts and search backend commands.
  For option-leading arguments to the default emapper.py command, use --.

Packaged runtime:
  eggNOG-mapper Python scripts, Debian DIAMOND, source-built HMMER/Easel,
  Debian MMseqs2, Debian Prodigal, Biopython, psutil, XlsxWriter, wget, curl,
  gzip, tar, awk, sed, grep, bash.

Output files:
  <prefix>.emapper.seed_orthologs
  <prefix>.emapper.annotations
  <prefix>.emapper.orthologs, when ortholog reporting is enabled
  <prefix>.emapper.pfam, when Pfam annotation is enabled
  <prefix>.emapper.genepred.fasta and <prefix>.emapper.genepred.gff, in
    gene-prediction modes
  optional decorated GFF output, when requested

Platform:
  Native linux/amd64 and linux/arm64 container builds are declared. Runtime
  backends use native commands rather than upstream package-local prebuilt x86
  binaries.

Boundaries:
  This is a tool app, not a TAFFISH flow. It does not perform workflow-level
  read QC, assembly, database provenance management, or downstream reporting.

  Production eggNOG databases, Pfam databases, HMMER taxonomic databases,
  MMseqs2 databases, novel-families databases, reference proteomes, and project
  annotation bundles are not included. Runtime database downloads need network
  access and a writable persistent --data_dir.

  A small upstream fixture is kept under /opt/eggnog-mapper/test-fixtures for
  build and smoke validation only. It is not a production eggNOG database.

Smoke coverage:
  Smoke checks version/help output, database-download simulation, native helper
  commands, a real DIAMOND-backed annotation run with the small fixture, and
  hmm_mapper.py with a small custom HMM fixture. It does not download full
  eggNOG databases or validate every taxonomic scope.

License and citation:
  TAFFISH packaging files are Apache-2.0. Upstream eggNOG-mapper is recorded as
  AGPL-3.0-only based on repository LICENSE.txt; setup.cfg metadata says GPLv3.
  Cite Cantalapiedra et al. 2021, doi 10.1093/molbev/msab293, PMID 34597405;
  and Huerta-Cepas et al. 2019, doi 10.1093/nar/gky1085, PMID 30418610. Also
  cite DIAMOND, HMMER, MMseqs2, or Prodigal when those backends are used.
