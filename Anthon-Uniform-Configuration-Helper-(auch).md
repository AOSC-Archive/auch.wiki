Anthon Uniform Configuration Helper (`auch`) is a command line application with functionalities including:

- Querying, installing, upgrading, and removing AOSC packages

- Configuring [[virtrootfs|Virtual Root Filesystem (virtrootfs)]]

- Starting a virtroot environment

- Setting flavor preferences

## Package naming conventions

Packages are named in the following format:

    pkgname~flavor:version[architecture:target].pkg.tar.xz

The example below shows the package `python3-tensorflow`, of `cuda` flavor (configured with CUDA acceleration feature), version 0.7-1, for a host architecture of "x86_64":

    python3-tensorflow~cuda:0.7-1[x86_64].pkg.tar.xz

The example below shows the package `gcc`, of `gcj` flavor (configured with Java support enabled), version 5.3.0-2, for a host architecture of "x86_64" and a target architecture of "armv7hl":

    gcc~gcj:5.3.0-2[x86_64:armv7hl].pkg.tar.xz

## Architectures and Targets

AOSC allows installing packages for architectures that can not be executed directly. This makes cross compiling easier than ever before.

The host's CPU architecture is written as a string, such as `armv7l`, `armv7hl`, `aarch64`, `i686`, `mips`, `mips64`, `x86_64`, etc.

If a package has a tuning for a specific hardware model or a instruction subset, append machine types to the architecture definitions (or sub-architectures in some cases): `avx512`, `neon`, etc.

The default operating system is Linux. For OSes other than Linux, write the OS name afterwards: `cygwin`, `freebsd`, `mingw-w64`, `win32`, etc.

If a certain package is platform-independent, such as database files or programs written in portable scripting language, the architecture is written as `any`.

The "target" part above is used for cross-compiling compilers. It follows the same format as "architecture". Most packages do not need this part, except toolchains. When this part is omitted, the default value is same as "architecture".

## Flavors and preferences

Flavors means the programs built with different configurations, enabling or disabling certain features. For example, `python-tensorflow` can be configured with or without CUDA acceleration feature; `vim` can be configured with or without X11 support.

Different `flavor` names will be given to these variations, allowing user to install one or more variations of a certain package and switch between with preference management. If the package is built with default configuration, the `flavor` portion will be omitted.

## Versions

Usually, versions are written in numeric format of `a.b.c.d-rel`. The last part, `rel` denotes how many times the package was rebuilt with the same source code and the same flavor. This happens when a depending library changes the ABI, requiring the application to rebuild.

For packages that has never released a version number, the version is written as `vcs-date:rel`, where `vcs` may be a string： `git`, `svn`, `cvs`, etc.

Package versions are compared in order of `a`, `b`, `c`, `d`, `rel`; empty == omitted < number < non-number string.

Some application does not follow their version numbers in this rule, making `auch`'s comparison algorithm confused. For example, a certain software [*] may be released in this series: 3.1, 95, 2000, XP, Vista, 7, 8, 8.1, 10. The version can be written as `epoch:marketing-rel`, where `epoch` is another version number comparable by the algorithm, `marking` is the original marking version.

Then we can write the version number as: `3.1:3.1-1`, `4.0:95-1`, `5.0:2000-1`, `5.1:XP-1`, `6.0:Vista-1`, `6.1:7-1`, `6.2:8-1`, `6.3:8.1-1`, `10.0:10-1`.

[*] _This is only an example, AOSC will not provide such a software._

## Examples of package names

    ffmpeg:3.0-1[x86_64].pkg.tar.xz
    ffmpeg:3.0-1[x86_64-avx512].pkg.tar.xz
    ffmpeg:3.0-1[aarch64].pkg.tar.xz
    ffmpeg~lgpl:3.0-1[x86_64].pkg.tar.xz
    python3-tensorflow:0.7-1[x86_64].pkg.tar.xz
    python3-tensorflow~cuda:0.7-1[x86_64].pkg.tar.xz
    python3-tornado:4.3-1[any].pkg.tar.xz
    python3-tornado:git-20151107-1[any].pkg.tar.xz
    qt:4.0-1[x86_64-win32].pkg.tar.xz
    qt:5.0-1[x86_64-win32].pkg.tar.xz
    vim:7.4-1[x86_64].pkg.tar.xz
    vim~nox:7.4-1[x86_64].pkg.tar.xz

## Package metadata

## Metapackage `.apps` and their friends

## Virtroot environment