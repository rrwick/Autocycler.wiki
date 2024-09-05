## Software requirements

Autocycler runs on macOS and Linux. It is coded in [Rust](https://www.rust-lang.org/), so you'll need to install Rust if you want to build Autocycler from source. However, many users can simply download pre-built binaries for their OS and will therefore not need Rust installed (see [[Installation]] for more detail).

Autocycler itself is a standalone tool which does not rely on other software to run. However, you will need to use long-read assemblers to generate Autocycler's input assemblies. Which you use is up to you, but some of my favourites are: [Canu](https://github.com/marbl/canu), [Flye](https://github.com/fenderglass/Flye), [Miniasm+Minipolish](https://github.com/rrwick/Minipolish), [NECAT](https://github.com/xiaochuanle/NECAT), [NextDenovo](https://github.com/Nextomics/NextDenovo)+[NextPolish](https://github.com/Nextomics/NextPolish) and [Raven](https://github.com/lbcb-sci/raven). See the [[Generating assemblies]] page for more information.



## Installing from pre-built binaries

Autocycler compiles to a single executable binary (called `autocycler`), which makes installation easy!

Each [release of Autocycler](https://github.com/rrwick/Autocycler/releases) contains a pre-built binary for common operating systems (e.g. macOS, Ubuntu and CentOS). If you use one of these OSs, you can download the appropriate binary for your system and put the `autocycler` file in a directory that's in your `PATH` variable, e.g. `/usr/local/bin/` or `~/.local/bin/`.

Alternatively, you don't need to install Autocycler at all. Instead, you can just run it from wherever the `autocycler` executable happens to be, like this: `/some/path/to/autocycler --help`.




## Installing from source

There are a few reasons why the pre-built binaries may not be ideal:
* you're using incompatible hardware or an unusual OS
* you want a version of Autocycler that doesn't correspond to a release (e.g. the latest commit)
* you want to modify the source code

If any of these apply to you, then you'll have to build Autocycler from source. [Install Rust](https://www.rust-lang.org/tools/install) if you don't already have it. Then clone and build Autocycler like this:
```
git clone https://github.com/rrwick/Autocycler.git
cd Autocycler
cargo build --release
```

You'll find the freshly built executable in `target/release/autocycler`, which you can then move to an appropriate location that's in your `PATH` variable.




## Installing helper scripts

The Autocycler repo contains a [`scripts`](https://github.com/rrwick/Autocycler/tree/main/scripts) directory with some Python and Bash scripts to help with genome assembly. See the [[Generating assemblies]] page for more information.

If you plan on using these often, you can install them by copying them to a directory that's in your `PATH` variable, e.g. `/usr/local/bin/` or `~/.local/bin/`.




## Conda environment for long-read assemblers

The `scripts` directory also contains a conda environment file for installing some commonly-used long-read assemblers.
```bash
conda env create --file environment.yml --name long-read-assemblers
cp canu_trim.py $(conda info --base)/envs/long-read-assemblers/bin
```