FROM debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c AS build_deps

ARG HMMER_VERSION=3.4
ARG HMMER_SOURCE_SHA256=ca70d94fd0cf271bd7063423aabb116d42de533117343a9b27a65c17ff06fbf3

# Both apt steps use signed Bookworm repositories. Package revisions can change.
# On a mirror failure retry, then check the recorded package inventory before reuse.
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

FROM build_deps AS hmmer_builder
WORKDIR /tmp/build/hmmer

# Same HMMER 3.4 source over HTTPS. Check the archive digest before any relocation.
RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "https://eddylab.org/software/hmmer/hmmer-${HMMER_VERSION}.tar.gz" \
      -o hmmer.tar.gz; \
    echo "${HMMER_SOURCE_SHA256}  hmmer.tar.gz" | sha256sum -c -; \
    tar -xzf hmmer.tar.gz; \
    cd "hmmer-${HMMER_VERSION}"; \
    ./configure --prefix=/opt/hmmer; \
    make -j2; \
    make install; \
    make -C easel install; \
    mkdir -p /opt/hmmer/share/doc/hmmer; \
    cp -a README.md INSTALL LICENSE RELEASE-3.4.md Userguide.pdf tutorial /opt/hmmer/share/doc/hmmer/; \
    cp -a easel/README.md /opt/hmmer/share/doc/hmmer/EASEL-README.md; \
    cp -a easel/LICENSE /opt/hmmer/share/doc/hmmer/EASEL-LICENSE; \
    /opt/hmmer/bin/hmmsearch -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/hmmscan -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/esl-reformat -h 2>&1 | grep -F "Usage:" >/dev/null

# Bookworm's DIAMOND 2.1.3 crashes on this release's default search even
# on the one-record regression. Use upstream apptainer/build.sh's 2.1.24
# on both architectures. Tag 23d27d1bd2104b2475a229341f42a825587dbfc2.
# Reject changed archive bytes, including if the upstream tag moves.
FROM build_deps AS diamond_builder
WORKDIR /tmp/diamond
RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends cmake zlib1g-dev libsqlite3-dev; \
    rm -rf /var/lib/apt/lists/*
ARG DIAMOND_VERSION=2.1.24
ARG DIAMOND_SHA256=4879c27a8fc96d84793c3239a314cc3ff78f3b26ee6a3f228cddab6338bc0990
RUN set -eux; \
    curl -fsSL --retry 5 --retry-all-errors \
        "https://github.com/bbuchfink/diamond/archive/refs/tags/v${DIAMOND_VERSION}.tar.gz" -o source.tar.gz; \
    echo "${DIAMOND_SHA256}  source.tar.gz" | sha256sum -c -; \
    mkdir source; tar -xzf source.tar.gz --strip-components=1 -C source; \
    cmake -S source -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/diamond; \
    cmake --build build --parallel 4; cmake --install build --strip; \
    install -d /opt/diamond/share/doc /opt/diamond/share/licenses; \
    cp source/README.md source/CITATION.cff source/TRADEMARKS source/src/ChangeLog /opt/diamond/share/doc/; \
    cp source/LICENSE /opt/diamond/share/licenses/; \
    cp -R source/src/lib /opt/diamond/share/licenses/vendored-source-notices; \
    /opt/diamond/bin/diamond version | grep -Fx "diamond version ${DIAMOND_VERSION}"

FROM build_deps AS mapper_builder
WORKDIR /tmp/build
RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        python3-dev python3-pip python3-setuptools python3-venv python3-wheel; \
    rm -rf /var/lib/apt/lists/*; \
    python3 -m venv --system-site-packages --without-pip /opt/eggnog-mapper/venv

# pyproject.toml requires Cython >=3. Pin the native CPython 3.11 PyPI wheels.
# On a URL change, retrieve matching bytes from PyPI or stop for review.
ARG TARGETARCH
ENV PATH=/opt/eggnog-mapper/venv/bin:$PATH
RUN set -eux; \
    case "$TARGETARCH" in \
        amd64) url='https://files.pythonhosted.org/packages/3b/ed/1a1e93703edf37ee822c03013246d2b4c05a8ea689105051205150dadf07/cython-3.1.6-cp311-cp311-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl'; \
               digest='f32366c198ac663a540ff4fa6ed55801d113183616c51100f4cc533568d2c4cf' ;; \
        arm64) url='https://files.pythonhosted.org/packages/cb/45/81897d8802666d10086639b0f70702d2f9d03bb5358b012bb109b08b4dd1/cython-3.1.6-cp311-cp311-manylinux2014_aarch64.manylinux_2_17_aarch64.manylinux_2_28_aarch64.whl'; \
               digest='1cfeb04d43464f5ff8398b499ba46c6eef22093da0e74b25f972576e768880e7' ;; \
        *) exit 1 ;; \
    esac; \
    wheel="${url##*/}"; \
    curl -fsSL --retry 5 --retry-all-errors "$url" -o "$wheel"; \
    echo "$digest  $wheel" | sha256sum -c -; \
    python -m pip install --no-cache-dir --no-index --no-deps --target /tmp/cython "$wheel"

# v3.0.1 at c0f688118f9be8884f894816942242e61eaa5703. Never bypass a tag hash failure.
ARG EGGNOG_MAPPER_TAG=v3.0.1
ARG EGGNOG_MAPPER_SHA256=e3e80ab64d787a8ac474d974b6fe5e83fb189dc7c70e9e261c09659beffee504
RUN set -eux; \
    curl --http1.1 -fsSL --retry 5 --retry-all-errors \
        "https://github.com/eggnogdb/eggnog-mapper/archive/refs/tags/${EGGNOG_MAPPER_TAG}.tar.gz" \
        -o mapper.tar.gz; \
    echo "${EGGNOG_MAPPER_SHA256}  mapper.tar.gz" | sha256sum -c -; \
    mkdir source; \
    tar -xzf mapper.tar.gz -C source --strip-components=1; \
    PYTHONPATH=/tmp/cython python -m pip install --no-cache-dir --no-index --no-deps \
        --no-build-isolation ./source; \
    docs=/usr/local/share/doc/eggnog-mapper; \
    licenses=/usr/local/share/licenses/eggnog-mapper; \
    fixtures=/opt/eggnog-mapper/test-fixtures; \
    install -d "$docs" "$licenses" "$fixtures"; \
    cp source/README.md source/USAGE.md source/CHANGELOG.md source/MANIFEST.in \
        source/requirements.txt source/pyproject.toml source/setup.* "$docs/"; \
    cp source/LICENSE.txt "$licenses/"; \
    cp source/eggnogmapper/annotator/*.pyx "$docs/"; \
    awk '/^>/{if (++n > 1) exit} {print}' source/tests/fixtures/test_queries_v7.fa > "$fixtures/query.fa"; \
    python -c 'import site, os; os.makedirs(os.path.join(site.getsitepackages()[0], "data"), exist_ok=True)'

FROM debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c

LABEL maintainer="taffish@163.com"

ENV DEBIAN_FRONTEND=noninteractive
ENV EGGNOG_MAPPER_HOME=/opt/eggnog-mapper
ENV EGGNOG_MAPPER_VENV=/opt/eggnog-mapper/venv
ENV PATH=/opt/eggnog-mapper/venv/bin:/opt/diamond/bin:/opt/hmmer/bin:/usr/local/bin:/usr/bin:/bin

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          bash \
          ca-certificates \
          coreutils \
          curl \
          libsqlite3-0 libstdc++6 zlib1g \
          gawk \
          grep \
          gzip \
          mmseqs2 \
          prodigal \
          python3 \
          python3-biopython \
          python3-psutil \
          python3-setuptools \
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

COPY --from=diamond_builder /opt/diamond /opt/diamond
COPY --from=hmmer_builder /opt/hmmer /opt/hmmer
COPY --from=mapper_builder /opt/eggnog-mapper /opt/eggnog-mapper
COPY --from=mapper_builder /usr/local/share/doc/eggnog-mapper /usr/local/share/doc/eggnog-mapper
COPY --from=mapper_builder /usr/local/share/licenses/eggnog-mapper /usr/local/share/licenses/eggnog-mapper

# Only an empty default data directory and a one-record source test fixture.
# The v7 reference data and the separate self-test download remain external.
ENV PYTHONDONTWRITEBYTECODE=1
RUN set -eux; \
    for cmd in emapper.py download_eggnog_data.py create_dbs.py hmm_server.py hmm_worker.py \
        eggnog-build-annotcache diamond mmseqs prodigal hmmsearch hmmscan hmmpress hmmpgmd esl-reformat; do \
        command -v "$cmd"; \
    done; \
    python -c 'from eggnogmapper.annotator import _codec, _collect_inner; from eggnogmapper.common import get_version; assert get_version() == "emapper-3.0.1"; assert _codec.decode_intlist(_codec.encode_intlist([1, 300])) == [1, 300]'; \
    emapper.py --help >/dev/null; \
    eggnog-build-annotcache --help >/dev/null; \
    scratch=$(mktemp -d); \
    download_eggnog_data.py -s -y --no-verify --data_dir "$scratch" > "$scratch/plan"; \
    grep -F 'simulate mode' "$scratch/plan"; \
    q="$EGGNOG_MAPPER_HOME/test-fixtures/query.fa"; \
    diamond makedb --in "$q" -d "$scratch/tiny" --threads 1; \
    emapper.py -i "$q" --data_dir "$scratch" --dmnd_db "$scratch/tiny.dmnd" --no_annot \
        --output_dir "$scratch" -o tiny --cpu 1; \
    test -s "$scratch/tiny.emapper.seed_orthologs"; \
    rm -rf "$scratch"

WORKDIR /root
ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=eggnog-mapper
