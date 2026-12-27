taf-eggnog-mapper 3.0.1-r1
Run eggNOG-mapper 3.0.1 (emapper.py) with eggNOG 7 data for release 3.0.
Keep v5 projects on 2.1.15-r1 in separate directories.

Usage:
  taf-eggnog-mapper --help
  taf-eggnog-mapper --version
  taf-eggnog-mapper --compile --version
  taf-eggnog-mapper -- --help
  taf-eggnog-mapper -- --version
  taf-eggnog-mapper emapper.py --help
The first two commands show wrapper information. --compile previews the shell.
Use -- to pass native --help or --version. A plain first word selects a
command. Use simple paths without spaces or shell syntax. The native version
banner can report an unknown database before processing --data_dir and still
mentions novel families. Verify data and supported modes separately.

Databases
  No production data are bundled. Use an empty persistent working subfolder.
  Preview offline, then run the second helper only for a large download.
  mkdir data
  taf-eggnog-mapper download_eggnog_data.py --data_dir data -s -y --no-verify
  taf-eggnog-mapper download_eggnog_data.py --data_dir data -y
  Even -s can contact data.cgmlab.org for a manifest and retry when busy.
  Reserve --no-verify for simulation. Missing manifests allow unverified
  downloads. -f can replace files and retries can skip partial or stale files.
  Verify origin, release, sizes, hashes and permissions independently.
  Allow about 45 GB for core files plus 17 GB for eggnog.db.annotcache
  (--skip-annotcache omits it) and extra temporary space. -M adds MMseqs2,
  -P adds Pfam. Check eggnog.db, eggnog_proteins.dmnd, eggnog.taxa.db,
  eggnog.taxa.db.traverse.pkl and go-basic.obo. Use only trusted files.

  Pass --data_dir each time to override EGGNOG_DATA_DIR in the container.
  For --data_dir /db, export one read-only bind below with verified data.
  export TAFFISH_DOCKER_RUN_ARGS="-v /srv/eggnog:/db:ro"
  export TAFFISH_PODMAN_RUN_ARGS="-v /srv/eggnog:/db:ro"
  export TAFFISH_APPTAINER_RUN_ARGS="--bind /srv/eggnog:/db:ro"
  --no_annotation_cache skips only eggnog.db.annotcache. In a writable DB
  directory the mapper uses eggnog.db.taxids.bin. For a read-only directory
  it uses eggnog_taxids_*.bin in Python's temp directory, keyed by the DB
  path inside the container. A wrong file passed its length check and
  changed all six test rows despite exit 0 and 22 columns. Back up originals.
  Use verified read-only data and fresh private temp space per DB. Check
  values against trusted results. Only reuse a verified cache for that DB.
  Apptainer can share host /tmp. Check space. On the test host, --containall
  gave a 64 MiB /tmp, too small for --selftest. Adding a private disk
  --workdir with enough space restored all four checks. Capacity varies.

Examples:
  taf-eggnog-mapper --selftest --data_dir selftest --cpu 1
  Use a trusted extracted self-test root containing data/, fixtures/ and
  golden/. An incomplete root can trigger an unverified download. A busy or
  offline server can prevent setup. Look for SELF-TEST PASSED and exit 0.

  For protein FASTA and verified resources use a fresh prefix.
  taf-eggnog-mapper -i proteins.faa --data_dir data -o sample --cpu 1
  Check sample.emapper.seed_orthologs and sample.emapper.annotations.
  Verify exit 0 and data rows in the 22-column table. --excel requests XLSX.
  For a separate two-step run, start in a fresh folder with --no_annot, then run
  taf-eggnog-mapper -m no_search --annotate_hits_table sample.emapper.seed_orthologs --data_dir data -o sample --cpu 1
  With --annotate_hits_table P, annotation or --report_orthologs uses a sorted
  copy. --no_annot without a report skips this sort. Sorting truncates
  P.sorted.tmp then replaces P.sorted beside P even without --override. A new
  output folder or prefix protects neither. A read-only folder can block sorting.
  --resume can reuse P.sorted if its timestamp matches or exceeds P's. A stale
  file gave 1 of 6 rows at exit 0. Save originals. Copy only verified P to an empty
  private writable folder. Use fresh outputs without --resume. Check coverage and values.

  -m mmseqs needs MMseqs2 data. Genome and metagenome modes default to
  Prodigal. Short genome fixtures can fail below 20 kb. --decorate_gff yes
  can exit 1 with a partial table or a full table and no decorated GFF data
  depending on input. During annotation, --pfam_realign realign or denovo
  can leave only headers. Check exit status and file contents. Discard failures.
  Rerun in a new folder without these options. Keep the plain GFF and table.
  Back up first. --override can erase outputs before a later failure.
  --resume can delete the XLSX and no_annotations.fasta even without hits
  and can reuse stale files. Resume only the same unchanged job on a copy.

Helpers
  taf-eggnog-mapper eggnog-build-annotcache --help
  Set private --tmp on the output filesystem. A matching .tmp can be deleted.
  Renames across filesystems can fail. Keep sources and check SQLite counts.
  Use 2.1.15-r1 for hmm_mapper.py, -m hmmer, -m cache, -m novel_fams
  and the old downloader flags -F and -H.
  Use v5 create_dbs.py only on isolated disposable copies. Even with -s,
  DIAMOND can replace .dmnd and delete .faa. The -s -m mmseqs test built a DB,
  deleted an existing .faa and erased the matching .mmseqs.tmp tree by
  default. Adding -x kept the tree but still built the DB and deleted .faa.
  Legacy hmm_server.py may never signal readiness. hmm_worker.py may report
  ready without a master and uses localhost. Avoid these for v3 searches.
  Other commands include diamond, mmseqs, prodigal, hmmsearch and hmmscan.

Backends
  TAFFISH_CONTAINER_BACKEND=docker taf-eggnog-mapper -- --version
  TAFFISH_CONTAINER_BACKEND=podman taf-eggnog-mapper -- --version
  TAFFISH_CONTAINER_BACKEND=apptainer taf-eggnog-mapper -- --version

Cite Cantalapiedra et al. (2021), Hernández-Plaza et al. (2026) and tools used.
The package records upstream LICENSE.txt (AGPLv3). Upstream metadata and
scripts also carry GPLv3 and GPLv2 labels. Check database terms separately.
