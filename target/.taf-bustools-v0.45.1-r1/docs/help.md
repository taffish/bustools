taf-bustools 0.45.1-r1

TAFFISH wrapper for bustools, a command line toolkit for manipulating BUS files
from single-cell RNA-seq workflows.

Usage:
  taf-bustools [TAF-APP-OPTION]
  taf-bustools
  taf-bustools [BUSTOOLS-CMD] [BUSTOOLS-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-bustools
  taf-bustools version
  taf-bustools cite
  taf-bustools sort
  taf-bustools correct
  taf-bustools count
  taf-bustools inspect
  taf-bustools text
  taf-bustools fromtext

Recommended examples:
  taf-bustools inspect output.bus
  taf-bustools correct -w whitelist.txt -o corrected.bus output.bus
  taf-bustools sort -t 8 -o sorted.bus corrected.bus
  taf-bustools count -o counts -g t2g.txt -e matrix.ec -t transcripts.txt --genecounts sorted.bus
  taf-bustools text -p output.bus
  taf-bustools fromtext -o output.bus input.txt
  taf-bustools compress -o sorted.busz sorted.bus
  taf-bustools decompress -o sorted.bus sorted.busz

Common bustools commands:
  sort          Sort a BUS file
  correct       Error-correct barcodes against an on-list
  count         Generate count matrices
  inspect       Summarize a BUS file
  allowlist     Generate a barcode on-list
  capture       Capture selected BUS records
  text          Convert binary BUS to tab-delimited text
  fromtext      Convert tab-delimited text to binary BUS
  extract       Extract FASTQ reads represented by BUS records
  umicorrect    Correct UMIs
  compress      Compress sorted BUS files to BUSZ
  decompress    Decompress BUSZ files to BUS
  version       Print upstream version
  cite          Print upstream citation

Additional upstream commands and aliases:
  project, linker, collapse, clusterhist, predict, merge, mash
  dump, whitelist, onlist, inflate

Notes:
  - This command runs bustools inside the TAFFISH container image.
  - bustools operates on BUS files and companion metadata such as matrix.ec,
    transcripts.txt, t2g.txt, and barcode on-list files.
  - This image intentionally does not include kallisto or kb-python. Those
    tools generate BUS files and automate broader FASTQ-to-count workflows.
  - A typical manual workflow after kallisto bus is inspect, correct, sort,
    then count.
  - Many count-oriented workflows require sorted and barcode-corrected BUS
    files. Follow upstream command requirements for each subcommand.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image packages upstream bustools 0.45.1 from source in a Debian 12
    runtime image.

Container:
  image: ghcr.io/taffish/bustools:0.45.1-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: bustools
  homepage: https://www.kallistobus.tools/
  manual:   https://kallisto.readthedocs.io/en/latest/manuals/bustools.html
  source:   https://github.com/BUStools/bustools
  release:  https://github.com/BUStools/bustools/releases/tag/v0.45.1
