### I can't install Outspline

You might have run into
[issue #373](https://github.com/kynikos/outspline/issues/373) or
[issue #377](https://github.com/kynikos/outspline/issues/377),
see there for details, or ask for further assistance.

### Outspline does not start!

Open a terminal and try to run Outspline with:

    $ outspline -l test.log -L33

And see if any output errors can help you fix the problem

If this does not help, try to use a default configuration file with:

    $ outspline -l test.log -L33 -c test.conf

If in this case Outspline starts, the problem is in your normal configuration
file.

If you cannot fix your problem please ask for help in the forum or the mailing
list (see [[Contacts]] for the links), and be prepared to attach the following
details:

* your configuration file
* your log file
* any error shown in the terminal
* the output of the `outspline --about` command
