To install Outspline in [Arch Linux](https://www.archlinux.org/) you must
download it from the [AUR](https://aur.archlinux.org/) and build it; you can
either use an [AUR helper](#aur-helper) or follow the
[manual procedure](#manual-build).

The AUR pages for the various components are:

* [outspline](https://aur.archlinux.org/packages/outspline)
* [outspline-extra](https://aur.archlinux.org/packages/outspline-extra)
* [outspline-experimental](https://aur.archlinux.org/packages/outspline-experimental)
* [outspline-development](https://aur.archlinux.org/packages/outspline-development)

It is also recommended to install the
[optional dependencies](#optional-dependencies) from the official repositories
to add some useful features.

### AUR helper

You can make use of an
[AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers) to automate the
installation procedure. For example, using *yaourt*, simply run:

    $ yaourt outspline

Similarly, to install an additional component:

    $ yaourt outspline-extra

### Manual build

To build and install Outspline manually, first change directory to a safe
workspace:

    $ cd ~/Desktop

Then download the required package from the AUR:

    $ curl -LO https://aur.archlinux.org/packages/ou/outspline/outspline.tar.gz

Now extract the package and access its contents:

    $ tar xzf outspline.tar.gz
    $ cd outspline

Finally build and install the application:

    $ makepkg -si

To install additional components, the procedure is of course the same:

    $ curl -LO https://aur.archlinux.org/packages/ou/outspline-extra/outspline-extra.tar.gz
    $ tar xzf outspline-extra.tar.gz
    $ cd outspline-extra
    $ makepkg -si

See [Arch User Repository](https://wiki.archlinux.org/index.php/Arch_User_Repository)
for more information.

### Optional dependencies

These dependencies are present in Arch's official repositories, and thus will
not need to be built, but just downloaded and installed with *pacman*.

To prevent opening multiple instances with the same configuration file you will
need [python2-dbus](https://www.archlinux.org/packages/python2-dbus/) and
[dbus-glib](https://www.archlinux.org/packages/dbus-glib/).

To receive desktop notifications for alarms (trhough the *notify* plugin), you
will need [libnotify](https://www.archlinux.org/packages/libnotify/) and
[python2-gobject](https://www.archlinux.org/packages/python2-gobject/).

To install all these dependencies, simply run:

    $ sudo pacman -S python2-dbus dbus-glib libnotify python2-gobject
