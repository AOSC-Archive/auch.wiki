Virtual Root Filesystem (`virtrootfs`) is a filesystem driver, possibility FUSE driver (at least for our first release), mounted on `/usr` and `/opt`.

`Virtrootfs` allow different applications to see only minimal necessary files in `/usr` and `/opt`.

For example, when someone starts the application "gnome-chess", the application will probably only see `/usr/lib/libgtk-3.so.0`, but not `/usr/lib/libQt5Gui.so.5`, even if the latter is installed.

By doing this, we are solving two problems:

- An application depends on a library at a specific version, which is exclusive to the same library at another version

- An application depends on a patched library, but the patch breaks other applications

We can even allow the user to install packages of other architectures along with the native architecture, without breaking the system, allowing more pleasurable cross-compiling experience.

## Package storage

When a package is installed with `auch`, the actual files are extracted into `/var/auch/packages/<package name>`. An index will be generated there to speed up file lookup process.

When a certain program requests any file in `/usr` or `/opt`, `virtrootfs` will check the index file and provide the corresponding file to the program.

That is to say, the filesystem is unique to every program, `virtrootfs` provides files according to their package dependency information.

## What can a package see?

By default, a package can only see its own files, files from its dependency packages, and files from its dependency's dependencies.

In addition, the package can see files "exported" from other packages. That is to say, the package `nginx` should export the file `/usr/lib/systemd/system/nginx.service` to the package `systemd`, allowing `systemd` to manage this service. More complicated scenarios will be discussed at [[auch|Anthon-Uniform-Configuration-Helper-(auch)#dependencies-and-exports]].

## Storage and index format

// TODO
