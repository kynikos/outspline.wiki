This installation procedure is mostly useful for testing or development.

First make sure the [[dependencies]] are satisfied. Additionally, you will need [git](http://git-scm.com/).

Start by creating a workspace directory and changing into it:

    $ mkdir outspline-test
    $ cd outspline-test

Now clone the needed external libraries:

    $ git clone https://github.com/kynikos/lib.py.configfile.git
    $ git clone https://github.com/kynikos/lib.py.plural.git
    $ git clone https://github.com/kynikos/lib.py.text-history.git
    $ git clone https://github.com/kynikos/lib.py.wxclasses.git

Then clone the main repository:

    $ git clone https://github.com/kynikos/outspline.git

Optionally clone the wiki repository:

    $ git clone https://github.com/kynikos/outspline.wiki.git

You should now be able to run Outspline with:

    $ PYTHONPATH="$PYTHONPATH:$PWD/src:" python2 ./src/scripts/outspline

You can normally use the command options, for example:

    $ PYTHONPATH="$PYTHONPATH:$PWD/src:" python2 ./src/scripts/outspline -c ./test.conf

See [[Usage]] for further instructions.
