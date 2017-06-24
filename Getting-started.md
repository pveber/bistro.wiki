# Getting started

This page describes how to install `bistro`, write a small pipeline and execute it.

## Install

`bistro` can be used under Linux and MacOSX (never tried with Windows). It can easily be installed using `opam`, the OCaml package manager. You can install `opam` following [these instructions](https://opam.ocaml.org/doc/Install.html). Typically, under Debian/Ubuntu just
```sh
apt update && apt install opam
```
(as root or using `sudo`). Once this is done, initialize a fresh `opam` repository and install `bistro`:
```sh
opam init --comp=4.04.2
opam install bistro
```
