FROM debian:12-slim AS hmmer_builder

ARG HMMER_VERSION=3.4
ARG HMMER_SOURCE_SHA256=ca70d94fd0cf271bd7063423aabb116d42de533117343a9b27a65c17ff06fbf3

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          build-essential \
          ca-certificates \
          curl; then \
        break; \
      fi; \
      if [ "$attempt" = 5 ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/hmmer

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "http://eddylab.org/software/hmmer/hmmer-${HMMER_VERSION}.tar.gz" \
      -o hmmer.tar.gz; \
    echo "${HMMER_SOURCE_SHA256}  hmmer.tar.gz" | sha256sum -c -; \
    tar -xzf hmmer.tar.gz; \
    cd "hmmer-${HMMER_VERSION}"; \
    ./configure --prefix=/opt/hmmer; \
    make -j"$(nproc)"; \
    make install; \
    make -C easel install; \
    mkdir -p /opt/hmmer/share/doc/hmmer; \
    cp -a README.md INSTALL LICENSE RELEASE-3.4.md Userguide.pdf tutorial /opt/hmmer/share/doc/hmmer/; \
    cp -a easel/README.md /opt/hmmer/share/doc/hmmer/EASEL-README.md; \
    cp -a easel/LICENSE /opt/hmmer/share/doc/hmmer/EASEL-LICENSE; \
    /opt/hmmer/bin/hmmsearch -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/hmmscan -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/esl-reformat -h 2>&1 | grep -F "Usage:" >/dev/null

FROM debian:12-slim

ARG EGGNOG_MAPPER_VERSION=2.1.15
ARG EGGNOG_MAPPER_TAG=v2.1.15
ARG EGGNOG_MAPPER_SHA256=e2fa4402c15cfdcb85d9055450b974a100a2f74697a2c5b739a287c5182fa23b

LABEL maintainer="taffish@163.com"

ENV DEBIAN_FRONTEND=noninteractive
ENV EGGNOG_MAPPER_HOME=/opt/eggnog-mapper
ENV EGGNOG_MAPPER_VENV=/opt/eggnog-mapper/venv
ENV PATH=/opt/eggnog-mapper/venv/bin:/opt/hmmer/bin:/usr/local/bin:/usr/bin:/bin

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          bash \
          ca-certificates \
          coreutils \
          curl \
          diamond-aligner \
          gawk \
          grep \
          gzip \
          mmseqs2 \
          prodigal \
          python3 \
          python3-biopython \
          python3-pip \
          python3-psutil \
          python3-setuptools \
          python3-venv \
          python3-wheel \
          python3-xlsxwriter \
          sed \
          tar \
          wget \
          xz-utils; then \
        break; \
      fi; \
      if [ "$attempt" = 5 ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=hmmer_builder /opt/hmmer /opt/hmmer

WORKDIR /tmp/build

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "https://github.com/eggnogdb/eggnog-mapper/archive/refs/tags/${EGGNOG_MAPPER_TAG}.tar.gz" \
      -o eggnog-mapper.tar.gz; \
    echo "${EGGNOG_MAPPER_SHA256}  eggnog-mapper.tar.gz" | sha256sum -c -; \
    mkdir source; \
    tar -xzf eggnog-mapper.tar.gz -C source --strip-components=1; \
    python3 -m venv --system-site-packages "${EGGNOG_MAPPER_VENV}"; \
    "${EGGNOG_MAPPER_VENV}/bin/pip" install --no-cache-dir --no-deps ./source; \
    site_packages="$("${EGGNOG_MAPPER_VENV}/bin/python" -c 'import site; print(site.getsitepackages()[0])')"; \
    rm -rf "${site_packages}/eggnogmapper/bin"; \
    mkdir -p "${site_packages}/eggnogmapper/bin"; \
    for cmd in diamond mmseqs prodigal hmmsearch hmmscan hmmstat hmmpgmd phmmer hmmfetch hmmpress esl-reformat; do \
      ln -s "$(command -v "${cmd}")" "${site_packages}/eggnogmapper/bin/${cmd}"; \
    done; \
    install -d \
      "${EGGNOG_MAPPER_HOME}/test-fixtures" \
      /usr/local/share/doc/eggnog-mapper \
      /usr/local/share/licenses/eggnog-mapper; \
    cp source/README.md source/MANIFEST.in source/requirements.txt source/setup.cfg /usr/local/share/doc/eggnog-mapper/; \
    cp source/LICENSE.txt /usr/local/share/licenses/eggnog-mapper/LICENSE.txt; \
    cp source/tests/fixtures/eggnog.db "${EGGNOG_MAPPER_HOME}/test-fixtures/"; \
    cp source/tests/fixtures/eggnog.taxa.db "${EGGNOG_MAPPER_HOME}/test-fixtures/"; \
    cp source/tests/fixtures/eggnog.taxa.db.traverse.pkl "${EGGNOG_MAPPER_HOME}/test-fixtures/"; \
    cp source/tests/fixtures/test_queries.fa "${EGGNOG_MAPPER_HOME}/test-fixtures/"; \
    cp source/tests/fixtures/test_output.emapper.seed_orthologs "${EGGNOG_MAPPER_HOME}/test-fixtures/"; \
    mkdir -p "${EGGNOG_MAPPER_HOME}/test-fixtures/hmmer_custom_dbs"; \
    cp source/tests/fixtures/hmmer_custom_dbs/bact.hmm* "${EGGNOG_MAPPER_HOME}/test-fixtures/hmmer_custom_dbs/"; \
    rm -rf /tmp/build

RUN set -eux; \
    command -v emapper.py; \
    command -v download_eggnog_data.py; \
    command -v hmm_mapper.py; \
    emapper.py --version 2>&1 | grep -F "${EGGNOG_MAPPER_VERSION}" >/dev/null; \
    emapper.py --help | grep -F "usage:" >/dev/null; \
    download_eggnog_data.py --help | grep -F -- "--data_dir" >/dev/null; \
    hmm_mapper.py --help | grep -F "usage:" >/dev/null; \
    diamond --version | grep -F "diamond version" >/dev/null; \
    mmseqs version >/dev/null; \
    hmmsearch -h | grep -F "HMMER" >/dev/null; \
    hmmscan -h | grep -F "HMMER" >/dev/null; \
    prodigal -v 2>&1 | grep -F "Prodigal" >/dev/null

RUN set -eux; \
    mkdir -p /tmp/eggnog-download-plan; \
    download_eggnog_data.py --data_dir /tmp/eggnog-download-plan -s -y > /tmp/eggnog-download-plan.log 2>&1; \
    grep -F "eggnog.db.gz" /tmp/eggnog-download-plan.log >/dev/null; \
    test ! -e /tmp/eggnog-download-plan/eggnog.db; \
    rm -rf /tmp/eggnog-download-plan /tmp/eggnog-download-plan.log

RUN set -eux; \
    mkdir -p /tmp/eggnog-check; \
    diamond makedb --in "${EGGNOG_MAPPER_HOME}/test-fixtures/test_queries.fa" -d /tmp/eggnog-check/testdb --threads 1 >/tmp/eggnog-check/makedb.log 2>&1; \
    test -s /tmp/eggnog-check/testdb.dmnd; \
    emapper.py -m diamond \
      -i "${EGGNOG_MAPPER_HOME}/test-fixtures/test_queries.fa" \
      --dmnd_db /tmp/eggnog-check/testdb.dmnd \
      --data_dir "${EGGNOG_MAPPER_HOME}/test-fixtures" \
      --output_dir /tmp/eggnog-check \
      -o test \
      --cpu 1 \
      --override \
      >/tmp/eggnog-check/emapper.log 2>&1; \
    test -s /tmp/eggnog-check/test.emapper.seed_orthologs; \
    test -s /tmp/eggnog-check/test.emapper.annotations; \
    grep -F "COG0012" /tmp/eggnog-check/test.emapper.annotations >/dev/null; \
    grep -F "GO:0003674" /tmp/eggnog-check/test.emapper.annotations >/dev/null; \
    rm -rf /tmp/eggnog-check

RUN set -eux; \
    mkdir -p /tmp/eggnog-hmm-check; \
    hmm_mapper.py \
      -i "${EGGNOG_MAPPER_HOME}/test-fixtures/test_queries.fa" \
      -d "${EGGNOG_MAPPER_HOME}/test-fixtures/hmmer_custom_dbs/bact.hmm" \
      --output_dir /tmp/eggnog-hmm-check \
      -o test \
      >/tmp/eggnog-hmm-check/hmm_mapper.log 2>&1; \
    test -s /tmp/eggnog-hmm-check/test.emapper.hmm_hits; \
    grep -F "COG0012" /tmp/eggnog-hmm-check/test.emapper.hmm_hits >/dev/null; \
    rm -rf /tmp/eggnog-hmm-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=eggnog-mapper
