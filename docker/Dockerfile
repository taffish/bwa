ARG BWA_VERSION=0.7.19

FROM debian:12-slim AS builder

ENV DEBIAN_FRONTEND=noninteractive
ARG BWA_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            gcc \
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

WORKDIR /tmp/build/bwa

RUN curl -fsSL "https://github.com/lh3/bwa/archive/refs/tags/v${BWA_VERSION}.tar.gz" \
      -o bwa.tar.gz \
 && tar -xzf bwa.tar.gz --strip-components=1 \
 && make -j"$(nproc)" \
 && mkdir -p /opt/bwa/bin /opt/bwa/share/man/man1 \
 && install -m 0755 bwa /opt/bwa/bin/bwa \
 && install -m 0755 qualfa2fq.pl /opt/bwa/bin/qualfa2fq.pl \
 && install -m 0755 xa2multi.pl /opt/bwa/bin/xa2multi.pl \
 && cp bwa.1 /opt/bwa/share/man/man1/bwa.1 \
 && { /opt/bwa/bin/bwa 2>&1 || true; } | grep -F "Version: ${BWA_VERSION}" >/dev/null \
 && { /opt/bwa/bin/bwa mem 2>&1 || true; } | grep -F "Usage: bwa mem" >/dev/null \
 && test -x /opt/bwa/bin/qualfa2fq.pl \
 && test -x /opt/bwa/bin/xa2multi.pl

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive
ARG BWA_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            gzip \
            perl-base \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/bwa/bin/bwa /usr/local/bin/bwa
COPY --from=builder /opt/bwa/bin/qualfa2fq.pl /usr/local/bin/qualfa2fq.pl
COPY --from=builder /opt/bwa/bin/xa2multi.pl /usr/local/bin/xa2multi.pl
COPY --from=builder /opt/bwa/share/man/man1/bwa.1 /usr/local/share/man/man1/bwa.1

RUN { bwa 2>&1 || true; } | grep -F "Version: ${BWA_VERSION}" >/dev/null \
 && { bwa index 2>&1 || true; } | grep -F "bwa index" >/dev/null \
 && { bwa mem 2>&1 || true; } | grep -F "Usage: bwa mem" >/dev/null \
 && { bwa aln 2>&1 || true; } | grep -F "bwa aln" >/dev/null \
 && { bwa samse 2>&1 || true; } | grep -F "Usage: bwa samse" >/dev/null \
 && { bwa sampe 2>&1 || true; } | grep -F "bwa sampe" >/dev/null \
 && { bwa bwasw 2>&1 || true; } | grep -F "bwa bwasw" >/dev/null \
 && { bwa fastmap 2>&1 || true; } | grep -F "bwa fastmap" >/dev/null \
 && { bwa pemerge 2>&1 || true; } | grep -F "bwa pemerge" >/dev/null \
 && { bwa shm 2>&1 || true; } | grep -F "bwa shm" >/dev/null \
 && command -v qualfa2fq.pl >/dev/null \
 && command -v xa2multi.pl >/dev/null

RUN set -eux; \
    mkdir -p /tmp/bwa-test; \
    cd /tmp/bwa-test; \
    printf ">chr1\nACGTACGTACGTACGTACGTACGTACGTACGT\n" > ref.fa; \
    printf "@r1\nACGTACGTACGT\n+\nFFFFFFFFFFFF\n" > reads.fq; \
    bwa index ref.fa >/dev/null 2>&1; \
    bwa mem ref.fa reads.fq 2>/dev/null | grep -F "SN:chr1" >/dev/null; \
    bwa aln ref.fa reads.fq > reads.sai 2>/dev/null; \
    bwa samse ref.fa reads.sai reads.fq 2>/dev/null | grep -F "SN:chr1" >/dev/null; \
    printf ">r1\nACGT\n" > reads.fa; \
    printf ">r1\n40 40 40 40\n" > reads.qual; \
    qualfa2fq.pl reads.fa reads.qual | grep -F "@r1" >/dev/null; \
    printf "r1\t0\tchr1\t1\t60\t4M\t=\t1\t0\tACGT\tFFFF\tXA:Z:chr2,+2,4M,0;\n" \
      | xa2multi.pl | grep -F "NM:i:0" >/dev/null; \
    cd /; \
    rm -rf /tmp/bwa-test

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=bwa
