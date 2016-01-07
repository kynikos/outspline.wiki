The following dependencies must be satisfied in order to run Outspline:

* [Python](https://www.python.org/) 2.7 or greater, but **less than 3.0**
* [wxPython](http://www.wxpython.org/) 3.0.0.0 or greater

Optionally, installing the following libraries will enable some features:

* To prevent opening multiple instances with the same configuration file:
  * [Python 2 bindings for DBUS](http://www.freedesktop.org/wiki/Software/DBusBindings)
    (python2-dbus)
  * [GLib bindings for DBUS](http://www.freedesktop.org/wiki/Software/DBusBindings)
    (dbus-glib)

* For desktop notifications (*notify* plugin):
  * [libnotify](http://library.gnome.org/devel/notification-spec/)
  * [Python 2 bindings for GObject](https://live.gnome.org/PyGObject)
    (python2-gobject)
  
  You will also need a notification server: desktop environments such as GNOME
  or KDE already have their own, but more customized installations may require
  installing a server manually.
