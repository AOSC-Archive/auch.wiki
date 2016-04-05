Anthon Uniform Configuration Helper (`auch`) is a command line application with functionalities including:

- Querying, installing, upgrading, and removing AOSC packages

- Configuring [[virtrootfs|Virtual Root Filesystem (virtrootfs)]]

- Starting a virtroot environment

- Setting flavor preferences

## Package naming conventions

Packages are named in the following format:

    pkgname~flavor:version[architecture]

Where only "flavor" portion is optionally specified. The example below shows the package `python3-tensorflow`, of `cuda` flavor (with CUDA support), version `0.7`, and built for `x86_64`:

    python3-tensorflow~cuda:0.7[x86_64]

When providing the "default", or "official" variant of the package `python3-tensorflow`, of same version and target architecture, it can be presented as below:

    python3-tensorflow:0.7[x86_64]

## Architectures

AOSC allows installing packages for architectures that can not be executed directly. This makes cross compiling easier than ever before.

The host's CPU architecture is written as a string, such as `armv7l`, `armv7hl`, `aarch64`, `i686`, `mips`, `mips64`, `x86_64`.

If a package has a tuning for a specific hardware model, append machine types to the architecture definitions (or sub-architectures in some cases): `avx512`, `neon`.

The default operating system is Linux. For OSes other than Linux, write the OS name afterwards: `cygwin`, `freebsd`, `mingw-w64`, `win32`.

## Flavors and preferences

Flavors means the programs compiled with different configurations.

## Package metadata

## Metapackage `__apps__` and their friends

## Virtroot environment
