taf-bwa 0.7.19-r1

TAFFISH wrapper for BWA, the Burrows-Wheeler Aligner for mapping DNA sequence
reads to large reference genomes.

Usage:
  taf-bwa [TAF-APP-OPTION]
  taf-bwa
  taf-bwa [BWA-CMD] [BWA-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-bwa
  taf-bwa bwa index
  taf-bwa bwa mem
  taf-bwa bwa aln
  taf-bwa bwa samse
  taf-bwa bwa sampe
  taf-bwa bwa bwasw
  taf-bwa bwa fastmap

Recommended examples:
  taf-bwa bwa index reference.fa
  taf-bwa bwa mem reference.fa reads.fq > aligned.sam
  taf-bwa bwa mem reference.fa reads_R1.fq reads_R2.fq > paired.sam
  taf-bwa bwa mem -t 8 reference.fa reads_R1.fq reads_R2.fq > paired.sam
  taf-bwa bwa mem -R '@RG\tID:sample1\tSM:sample1' reference.fa reads.fq > aligned.sam
  taf-bwa bwa aln reference.fa reads.fq > reads.sai
  taf-bwa bwa samse reference.fa reads.sai reads.fq > aligned.sam
  taf-bwa bwa bwasw reference.fa long_reads.fq > aligned.sam

Common BWA commands:
  index        Build the FM-index for a reference FASTA
  mem          Align reads with BWA-MEM, recommended for most reads over ~70 bp
  aln          Generate BWA-backtrack SAI alignments for short reads
  samse        Convert single-end BWA-backtrack SAI output to SAM
  sampe        Convert paired-end BWA-backtrack SAI output to SAM
  bwasw        Align longer reads with BWA-SW
  fastmap      Find super-maximal exact matches
  pemerge      Merge overlapping paired-end reads
  shm          Manage BWA indices in shared memory

Internal and low-level commands:
  fa2pac, pac2bwt, pac2bwtgen, bwtupdate, bwt2sa

Notes:
  - This command runs BWA inside the TAFFISH container image.
  - BWA first needs `taf-bwa bwa index reference.fa` before most alignment
    commands can use the reference.
  - BWA-MEM is usually the recommended BWA algorithm for Illumina, 454, and
    IonTorrent reads longer than roughly 70 bp, and for assembly contigs.
  - BWA-backtrack uses `aln` followed by `samse` or `sampe` and remains useful
    for older short-read workflows.
  - BWA can read gzip-compressed FASTQ input through zlib.
  - This focused image does not include bwakit, bwa-postalt.js, samtools, k8,
    seqtk, samblaster, HLA resources, or full human-reference workflow data.
  - qualfa2fq.pl and xa2multi.pl are present as optional upstream helper
    scripts, but the primary interface is the upstream bwa command.
  - GRCh38+ALT and BAM/CRAM post-processing should be handled by dedicated
    tools or TAFFISH flows.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image packages upstream BWA 0.7.19 from source in a Debian 12 runtime
    image.

Container:
  image: ghcr.io/taffish/bwa:0.7.19-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: BWA
  homepage: http://bio-bwa.sourceforge.net/
  manual:   http://bio-bwa.sourceforge.net/bwa.shtml
  source:   https://github.com/lh3/bwa
  release:  https://github.com/lh3/bwa/releases/tag/v0.7.19
