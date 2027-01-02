# BWA

BWA maps DNA sequencing reads to a reference genome and reports the alignments in SAM format.

BWA is developed by the [BWA project](http://bio-bwa.sourceforge.net/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `bwa` · `0.7.19-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/bwa/0.7.19-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/bwa) and [GHCR](https://github.com/taffish/bwa/pkgs/container/bwa).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**BWA 0.7.19** supplies the `bwa` aligner and two Perl scripts. Put the program name after the TAFFISH launcher.

- `bwa` handles reference indexing and alignment through subcommands such as `index`, `mem` and `aln`.
- `qualfa2fq.pl` combines sequence and quality data into FASTQ. `xa2multi.pl` expands alternative hits in SAM files.

The image omits bwakit and its ALT processing tools.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install bwa 0.7.19-r1
```

## Quick Start

Start with `reference.fa` in a writable directory. Keep any existing index files separate.

```sh
taf-bwa-v0.7.19-r1 bwa index reference.fa
```

Look beside `reference.fa` for the new BWA FM-index files. This step does not align reads.

## Usage

Show TAFFISH app help:

```sh
taf-bwa --help
```

Show the upstream BWA command summary and version:

```sh
taf-bwa
```

Inspect common upstream subcommand help:

```sh
taf-bwa bwa index
taf-bwa bwa mem
taf-bwa bwa aln
taf-bwa bwa samse
taf-bwa bwa sampe
taf-bwa bwa bwasw
taf-bwa bwa fastmap
```

Build an FM-index for a reference genome:

```sh
taf-bwa bwa index reference.fa
```

Align single-end reads with BWA-MEM:

```sh
taf-bwa bwa mem reference.fa reads.fq > aligned.sam
```

Align paired-end reads with BWA-MEM:

```sh
taf-bwa bwa mem reference.fa reads_R1.fq reads_R2.fq > paired.sam
```

Use the older BWA-backtrack workflow for short Illumina reads:

```sh
taf-bwa bwa aln reference.fa reads.fq > reads.sai
taf-bwa bwa samse reference.fa reads.sai reads.fq > aligned.sam
```

For paired-end BWA-backtrack:

```sh
taf-bwa bwa aln reference.fa reads_R1.fq > reads_R1.sai
taf-bwa bwa aln reference.fa reads_R2.fq > reads_R2.sai
taf-bwa bwa sampe reference.fa reads_R1.sai reads_R2.sai reads_R1.fq reads_R2.fq > paired.sam
```

BWA can read gzip-compressed FASTQ inputs through zlib:

```sh
taf-bwa bwa mem reference.fa reads.fq.gz > aligned.sam
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. For standard BWA usage, name the upstream `bwa`
binary first:

```sh
taf-bwa bwa mem -t 8 reference.fa reads_R1.fq reads_R2.fq > paired.sam
taf-bwa bwa mem -R '@RG\tID:sample1\tSM:sample1' reference.fa reads.fq > aligned.sam
```

### TAFFISH help

```sh
taf-bwa-v0.7.19-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/bwa/0.7.19-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

BWA uses a reference FASTA and its FM-index for alignment. The single-end and paired-end examples read FASTQ, including gzip-compressed reads, and send SAM alignments to standard output.

## Technical Details

Release: [v0.7.19-r1](https://github.com/taffish/bwa/tree/v0.7.19-r1) · [Package manifest](https://github.com/taffish/bwa/blob/9346cf403c1aa3a6b4070243eaaf765690835479/taffish.toml) · Image: `ghcr.io/taffish/bwa:0.7.19-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [BWA](https://github.com/lh3/bwa), the classic
Burrows-Wheeler Aligner for mapping DNA sequencing reads to large reference
genomes.

This repository packages upstream BWA 0.7.19 as a TAFFISH tool app. It builds
the official `v0.7.19` source release in a Debian 12 container image and
exposes the upstream `bwa` executable through the versioned `taf-bwa` command.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install bwa
```

Install the exact release:

```sh
taf install bwa 0.7.19-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: bwa
command: taf-bwa
version: 0.7.19-r1
kind: tool
image: ghcr.io/taffish/bwa:0.7.19-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the upstream `v0.7.19` source archive from GitHub,
builds BWA with GCC and zlib development headers, and installs the resulting
binary into `/usr/local/bin`.

The image includes:

```text
bwa
```

The image also includes two lightweight helper scripts from the upstream source
tree, but they are not part of the primary TAFFISH interface:

```text
qualfa2fq.pl
xa2multi.pl
```

Runtime dependencies are intentionally small:

```text
gzip
perl-base
zlib1g
```

The upstream man page file is installed at:

```text
/usr/local/share/man/man1/bwa.1
```

This app intentionally does not bundle `bwakit`, `bwa-postalt.js`, `samtools`,
`k8`, `seqtk`, `samblaster`, HLA resources, or full human-reference workflow
data. BWA itself can read gzip-compressed FASTQ input through zlib, and normal
shell pipelines such as `taf-bwa bwa mem ... | gzip -3 > aligned.sam.gz` use
the host-side pipeline. More complex GRCh38+ALT post-processing and BAM/CRAM
workflows should be handled by dedicated TAFFISH tools or flows.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The TAFFISH metadata declares a Docker smoke check:

```text
exist: bwa
exist: qualfa2fq.pl, xa2multi.pl
test:  bwa reports upstream version 0.7.19
test:  core subcommand help paths are available
test:  BWA-MEM can index a tiny FASTA and align a tiny FASTQ read
test:  BWA-backtrack can run aln followed by samse on the same tiny data
test:  qualfa2fq.pl and xa2multi.pl run on tiny inputs
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the BWA executable, reports the pinned upstream version, includes
the expected command surface, and can run a minimal local alignment workflow.

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
taf compile -- bwa mem reference.fa reads.fq
taf publish --release --dry-run
docker build -t ghcr.io/taffish/bwa:0.7.19-r1 -f docker/Dockerfile .
docker build --platform linux/amd64 -t ghcr.io/taffish/bwa:0.7.19-r1-amd64-test -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/bwa:0.7.19-r1 bwa
docker run --rm ghcr.io/taffish/bwa:0.7.19-r1 bwa mem
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0.

### Upstream

- Project: BWA
- Homepage: <http://bio-bwa.sourceforge.net/>
- Manual: <http://bio-bwa.sourceforge.net/bwa.shtml>
- Source: <https://github.com/lh3/bwa>
- Releases: <https://github.com/lh3/bwa/releases>
- Release: <https://github.com/lh3/bwa/releases/tag/v0.7.19>
- Upstream license: GPL-3.0
- Primary citation: Li and Durbin 2009, doi:10.1093/bioinformatics/btp324,
  PMID:19451168
- BWA-SW citation: Li and Durbin 2010, doi:10.1093/bioinformatics/btp698,
  PMID:20080505
- BWA-MEM citation: Li 2013, arXiv:1303.3997

### Packaging and third-party terms

The repository wrapper files are licensed under Apache-2.0. Upstream BWA is
distributed under the GPL-3.0 license, and third-party runtime components are
distributed under their own upstream licenses.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
