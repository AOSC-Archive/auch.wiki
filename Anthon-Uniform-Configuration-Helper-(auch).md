Anthon Uniform Configuration Helper (`auch`) is a command line application with functionalities including:

- Querying, installing, upgrading, and removing AOSC packages

- Configuring [[virtrootfs|Virtual Root Filesystem (virtrootfs)]]

- Starting a virtroot environment

- Setting flavor preferences

## Package naming conventions

Packages are named in the following format:

    pkgname~flavor:version[architecture].auch.tar.xz

The example below shows the package `python3-tensorflow`, of `cuda` flavor (configured with CUDA acceleration feature), version 0.7-1, for a host architecture of "x86_64":

    python3-tensorflow~cuda:0.7-1[x86_64].auch.tar.xz

## Architectures

AOSC allows installing packages for architectures that can not be executed directly. This makes cross compiling easier than ever before.

The host's CPU architecture is written as a string, such as `armv7l`, `armv7hl`, `aarch64`, `i686`, `mips`, `mips64`, `x86_64`, etc.

If a package has a tuning for a specific hardware model or a instruction subset, append machine types to the architecture definitions (or sub-architectures in some cases): `avx512`, `neon`, etc.

The default operating system is Linux. For OSes other than Linux, write the OS name afterwards: `cygwin`, `freebsd`, `mingw-w64`, `win32`, etc.

If a certain package is platform-independent, such as database files or programs written in portable scripting language, the architecture is written as `any`.

## Flavors and preferences

Flavors means the programs built with different configurations, enabling or disabling certain features. For example, `python-tensorflow` can be configured with or without CUDA acceleration feature; `vim` can be configured with or without X11 support.

Different `flavor` names will be given to these variations, allowing user to install one or more variations of a certain package and switch between with preference management. If the package is built with default configuration, the `flavor` portion will be omitted.

## Versions

Usually, versions are written in numeric format of `a.b.c.d-rel`. The last part, `rel` denotes how many times the package was rebuilt with the same source code and the same flavor. This happens when a depending library changes the ABI, requiring the application to rebuild.

For packages that has never released a version number, the version is written as `vcs-date:rel`, where `vcs` may be a string： `git`, `svn`, `cvs`, etc.

Package versions are compared in order of `a`, `b`, `c`, `d`, `rel`; empty == omitted < number < non-number string.

Some application does not follow their version numbers in this rule, making `auch`'s comparison algorithm confused. For example, a certain software [*] may be released in this series: 3.1, 95, 2000, XP, Vista, 7, 8, 8.1, 10. The version can be written as `epoch:marketing-rel`, where `epoch` is another version number comparable by the algorithm, `marking` is the original marking version.

Then we can write the version number as: `3.1:3.1-1`, `4.0:95-1`, `5.0:2000-1`, `5.1:XP-1`, `6.0:Vista-1`, `6.1:7-1`, `6.2:8-1`, `6.3:8.1-1`, `10.0:10-1`.

To compare versions, `epoch` is compared first. If it does not have a `epoch`, the `epoch` is considered as empty.

[*] _This is only an example, AOSC will not provide such a software._

## Examples of package names

    ffmpeg:0.10[x86_64].auch.tar.xz
    ffmpeg:1:3.0-1[x86_64].auch.tar.xz
    ffmpeg:1:3.0-1[x86_64-avx512].auch.tar.xz
    ffmpeg:1:3.0-1[aarch64].auch.tar.xz
    ffmpeg~lgpl:1:3.0-1[x86_64].auch.tar.xz
    python3-tensorflow:0.7-1[x86_64].auch.tar.xz
    python3-tensorflow~cuda:0.7-1[x86_64].auch.tar.xz
    python3-tornado:4.3-1[any].auch.tar.xz
    python3-tornado:git-20151107-1[any].auch.tar.xz
    qt:4.0-1[x86_64-win32].auch.tar.xz
    qt:5.0-1[x86_64-win32].auch.tar.xz
    vim:7.4-1[x86_64].auch.tar.xz
    vim~nox:7.4-1[x86_64].auch.tar.xz

## Package name matching and preferences

When the user types `auch install`, or when a package requires another package, a package name is specified. The package name may not be in full `pkgname~flavor:version[architecture]` format. A matching procedure must be used.

The package name can be specified in any of the following format, called "package qualifier":

    pkgname
    pkgname~flavor
    pkgname~flavor:version
    pkgname~flavor:version[architecture]
    pkgname:version
    pkgname:version[architecture]
    pkgname[architecture]

Note 1: `Flavor` can be empty (a bare `~` notation), denoting the "default" flavor, which is different from omitting the `flavor` portion.

Note 2: Globbing characters (`*`, `?`) can be used in `pkgname`, `flavor`, and `architecture`

Note 3: `Version` has the any of the following format:

- `latest`: the latest installed or uninstalled version.
- `v1`: use a stepped matching algorithm, e.g. `2` will match the latest installed version named `2.x`, or uninstalled if not found.
- `=v1`: exact version match.
- `<v1`: the latest installed version older than `v1`, or uninstalled if not found.
- `<=v1`: the latest installed version older than or exactly equal to `v1`, or uninstalled if not found.
- `>v2`: the latest installed version, newer than `v2`, or `latest`, if not found.
- `>=v2`: the latest installed version , newer than or exactly equal to `v2`, or `latest`, if not found.
- `v1<v2`: the latest version `x` matching `v1<x && x<v2`, or uninstalled if not found.
- `v1<=v2`: the latest version `x` matching `v1<x && x<=v2`, or uninstalled if not found.
- `v2>=v1`: the latest version `x` matching `v1<=x && x<v2`, or uninstalled if not found.
- `v1..v2`: the latest version `x` matching `v1<=x && x<=v2`, or uninstalled if not found.

An editable preference file is stored in `/etc/auch/pref.conf`. Each line contains a package qualifier. `Auch` compares each line with the given package qualifier. The first package qualifier， matching every portion of the given package qualifier, but provides more portions than the given one, will be used to restart the match procedure.

After `/etc/auch/pref.conf` was scanned to the last line, unknown portions will be filled with the following rules:

1. Matching algorithm tries installed packages first, then uninstalled, for each match, `architecture` goes first, then `version`, then `flavor`.

2. `Architecture` is set to `ARCHS` parameters in `/etc/auch/auch.conf`.

3. `Version` is set to the latest version, first installed then uninstalled.

4. `Flavor` is set to empty, then the first flavor in dictionary order.

## Package metadata

Every package contains a file `.PKGINFO` containing package metadata. This file is recommended to be compressed in the package first, so that the metadata can be extracted quickly.

`.PKGINFO` is a plain text file with UTF-8 encoding, without BOM, with LF line endings.

See [[Package metadata (.PKGINFO)]] for more information.

## Dependencies and exports

[[Virtrootfs|Virtual-Root-Filesystem-(virtrootfs)#what-can-a-package-see]] restricts a program's filesystem. A package can depend on other packages, and a package can export some files to other packages.

The package `nginx` should export the file `/usr/lib/systemd/system/nginx.service` to the package `systemd`, allowing `systemd` to manage this service. The package `vim` should export `/usr/bin/vim` to the package `bash` as well.

But it brings a problem: there are too many shells other than "bash" to list completely in `.PKGINFO`. The problem is solved by introducing metapackages.

## Metapackage `.apps` and its friends

In the previous section, a problem emerges that shells comes in with variety. Applications could not export to so many shells.

Here comes the metapackage named `.apps`. It has a filename as `_apps:1.0-1[any].auch.tar.xz` and contains no files. `Vim` can export `/usr/bin/vim` to `.apps`. Then `bash` depends on `.apps`. Nearly all applications exports their `/usr/bin/*` to `.apps`, and nearly all shells (CLI: `zsh` or GUI: `gnome-shell`) depends on `.apps`.

Apart from `.apps`, we have its friends. They are:

- `.services`: Service configuration files, such as `/usr/lib/systemd/system/nginx.service`.

- `.docs`: Manuals, documentations, licenses, such as `/usr/share/man/man1/man.1.gz`.

- `.fonts`: GUI fonts, such as `/usr/share/fonts/source-han-sans/soure-han-sans.ttc`.

Note: Metapackages have a name starting with a dot (`.`), making it hidden from normal package listings. But their filenames start with an underline (`_`), which prevents silly repository mirror sites from forgetting to sync these files.

## Installation scripts

A package can set "hooks" and "triggers". "Triggers" can be `installing`, `installed`, `uninstalling`, `uninstalled`, `prefchanged` (preference changed), or an arbitrary string (named triggers). "Hooks" are commands to execute when the condition of a trigger happens.

Hooks can be redirected to another named trigger. For example, the package `man-db` has a trigger named `update-man-db`. The package `vim` may choose to redirect the `installed` trigger to `update-man-db`, so that each time a new version of `vim` is installed, the manual database is updated.

Multiple packages can have identical named triggers, all of them are fired. A hook may be redirected to for multiple times, `auch` tries to prevent repeatedly executing a certain hook.

## Virtroot environment

The user can start a program inside an environment with given packages imported.

For example, if the user has `vim:7.3` and `vim:7.4` installed, `vim:7.4` preferred, and decided to use `vim:7.3` temporarily. That user may type:

    auch env vim:7.3 -- vim

That will start program `vim` inside a `vim:7.3` environment.

The new environment can be on top of the current environment the user is using, by setting `-a` (append) flag. This is useful while developing software. For example:

    auch env -a autoconf automake openssl:1.0 -- bash
    ./configure && make

The `-- bash` portion may be omitted, then the default shell (usually `bash`) will be used.

On implementing this feature, `auch env` resolves the package qualifiers provided by the user, and output a list of full package names into a temporary file under `/var/run/auch/env/`. Then the environment variable `AUCH_ENV` will be set to the name of that file. `Virtrootfs` provides the corresponding files according to the environment variable `AUCH_ENV` of each process.
