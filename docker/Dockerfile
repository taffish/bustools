ARG BUSTOOLS_VERSION=0.45.1

FROM debian:12-slim AS builder

ENV DEBIAN_FRONTEND=noninteractive
ARG BUSTOOLS_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            cmake \
            curl \
            g++ \
            make \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/bustools

RUN curl -fsSL "https://github.com/BUStools/bustools/archive/refs/tags/v${BUSTOOLS_VERSION}.tar.gz" \
      -o bustools.tar.gz \
 && tar -xzf bustools.tar.gz --strip-components=1 \
 && cmake -S . -B build \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/opt/bustools \
 && cmake --build build --parallel "$(nproc)" \
 && cmake --install build \
 && /opt/bustools/bin/bustools version | grep -F "bustools, version ${BUSTOOLS_VERSION}" >/dev/null \
 && { /opt/bustools/bin/bustools 2>&1 || true; } | grep -F "bustools ${BUSTOOLS_VERSION}" >/dev/null

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive
ARG BUSTOOLS_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            libstdc++6 \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/bustools/bin/bustools /usr/local/bin/bustools

RUN bustools version | grep -F "bustools, version ${BUSTOOLS_VERSION}" >/dev/null \
 && { bustools 2>&1 || true; } | grep -F "bustools ${BUSTOOLS_VERSION}" >/dev/null \
 && bustools sort 2>&1 | grep -F "Usage: bustools sort" >/dev/null \
 && bustools count 2>&1 | grep -F "Usage: bustools count" >/dev/null \
 && bustools text 2>&1 | grep -F "Usage: bustools text" >/dev/null \
 && bustools fromtext 2>&1 | grep -F "Usage: bustools fromtext" >/dev/null \
 && bustools compress 2>&1 | grep -F "Usage: bustools compress" >/dev/null \
 && bustools decompress 2>&1 | grep -F "Usage: bustools {inflate | decompress}" >/dev/null

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=bustools
