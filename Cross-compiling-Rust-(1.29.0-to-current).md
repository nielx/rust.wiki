# Cross-compiling Rust for Haiku

The best (and maybe only) way to compile Rust for Haiku is to cross-compile. This page documents the way to prepare a cross-compilation environment, so that this can be repeated by other users. 

## Setting up the cross-compilation environment

* The basis for cross-compiling Rust is running Haiku R1 Beta 1.
* These instructions are based on jessicah's work on dockerizing Haiku builds. [See this post](https://jessicah.github.io/building-rust)

### Get the source

Start in a work dir, which we will call WORKDIR here (for me it is /mnt/d/Haiku/)

`
git clone https://git.haiku-os.org/haiku
cd haiku
git checkout r1beta1
cd ..
git clone https://git.haiku-os.org/buildtools
cd .. #back in the work dir`

### Build the cross-compiler for x86
`mkdir build-r1beta1-x86 && cd build-r1beta1-x86
`
