This page describes how to install `bistro`, write a small pipeline and execute it.

## Installation

`bistro` can be used under Linux and MacOSX (never tried with Windows). It can easily be installed using `opam`, the OCaml package manager. You can install `opam` following [these instructions](https://opam.ocaml.org/doc/Install.html). Typically, under Debian/Ubuntu just
```sh
apt update && apt install opam
```
(as root or using `sudo`). Once this is done, initialize a fresh `opam` repository and install `bistro`:
```sh
opam init --comp=4.04.2
```
Take good care to follow the instructions given by `opam` after this command ends. Now you're ready to install `bistro`, and `utop` which is a nice interactive interpreter for OCaml:
```sh
opam install bistro utop
```
If you're new to OCaml, you might want to install `ocaml-top`, which is a simple editor supporting syntax highlighting, automatic indentation and incremental compilation for OCaml:
```sh
opam install ocaml-top
```
You can also find similar support for other general-purpose editors like `emacs`, `vi` or `atom`.
  
## A simple example

Using your favorite editor, create a file named `pipeline.ml` and paste the following program:
```ocaml
#require "bistro.bioinfo bistro.utils"

open Bistro.Std
open Bistro_bioinfo.Std

let sample = Sra.fetch_srr "SRR217304"                         (* Fetch a sample from the SRA database *)
let sample_fq = Sra_toolkit.fastq_dump sample                  (* Convert it to FASTQ format *)
let genome = Ucsc_gb.genome_sequence `sacCer2                  (* Fetch a reference genome *)
let bowtie2_index = Bowtie2.bowtie2_build genome               (* Build a Bowtie2 index from it *)
let sample_sam =                                               (* Map the reads on the reference genome *)
  Bowtie2.bowtie2 bowtie2_index (`single_end [ sample_fq ])
let sample_bam =                                               (* Convert SAM file to BAM format *)
  Samtools.(indexed_bam_of_sam sample_sam / indexed_bam_to_bam)
let sample_peaks = Macs2.callpeak sample_bam                   (* Call peaks on mapped reads *)

let repo = Bistro_repo.[
  [ "peaks" ] %> sample_peaks 
]

(** Actually run the pipeline *)
let () = Bistro_repo.build ~outdir:"res" repo
```