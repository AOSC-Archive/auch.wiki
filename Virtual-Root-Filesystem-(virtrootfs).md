Virtual Root Filesystem is a filesystem driver (possibly implemented with FUSE or VFS), mounted on `/usr` and `/opt`.

Different applications will only see minimal necessary files in `/usr` and `/opt`.

For example, when someone starts the application "gnome-chess", the application will probably only see `/usr/lib/gtk-3.so`, but not `/usr/libQt5Gui.so`, even if the latter is installed.

By doing this, we are solving two problems:

- An application depends on a library at a specific version, which is exclusive to the same library at another version

- An application depends on a patched library, but the patch breaks other applications

We can even allow the user to install packages of other architectures directly into the default path, without disturbing normal system usage, to make cross-compiling more pleasurable.