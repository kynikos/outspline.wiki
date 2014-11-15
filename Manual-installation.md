This installation procedure is mostly useful to create packages for operating systems that do not provide a pre-packaged version yet.

### Core application

First make sure the [[dependencies]] are satisfied.

Change directory to a safe workspace:

    $ cd ~/Desktop

Now download the main Outspline component. For example, for the 0.8.0 version:

    $ curl -LO http://downloads.sourceforge.net/project/kynikos/outspline/outspline-0.8.0.tar.bz2

Extract the archive and change into the extracted directory:

    $ tar xjf outspline-0.8.0.tar.bz2
    $ cd outspline-0.8.0

Now run the `setup.py` script with root privileges:

    $ sudo python2 setup.py install --optimize=1

Refer to the [Python documentation](https://docs.python.org/2/install/index.html) for more options.

The icon cache may have to be refreshed:

    $ sudo gtk-update-icon-cache -q -t -f /usr/share/icons/hicolor

Outspline should now be ready to be run: see [[Usage]] for further instructions.

### Additional components

When installing additional components, the procedure is similar as for the core component. For example, for outspline-extra 0.8.0:

    $ curl -LO http://downloads.sourceforge.net/project/kynikos/outspline/outspline-extra-0.8.0.tar.bz2
    $ tar xjf outspline-extra-0.8.0.tar.bz2
    $ cd outspline-extra-0.8.0

***UNTESTED***

At this stage, only build the package:

    $ sudo python2 setup.py build --optimize=1

Some files may have to be deleted:

    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/extensions/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/plugins/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/components/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/info/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/info/extensions/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/info/plugins/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/conf/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/conf/extensions/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/conf/plugins/__init__.py{,c,o}
    $ rm $pkgdir/usr/lib/python2.7/site-packages/outspline/dbdeps/__init__.py{,c,o}

Now you can install the package:

    $ sudo python2 setup.py install --optimize=1
