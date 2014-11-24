By default, the configuration file is located in
`~/.config/outspline/outspline.conf`. A different file can be used by launching
Outspline with the `-c` flag; see [[Usage]] for details. The file will be
created with the default values the first time that Outspline is run.

See [[Configuration: Tips]] for some recommended tweaks.

### Core

See [[Configuration: Core]].

### Addons

All addons are enabled by default, but you can use the `enabled` option to
disable some; note that disabling an addon that is required by another that is
left enabled will result in Outspline refusing to start and raising a
dependency error.

Note that the configuration of [[keyboard shortcuts]] is treated separately in
[[Table of keyboard shortcuts]]

#### Extensions

See [[Configuration: Extensions]].

#### Interfaces

See [[Configuration: Interfaces]].

#### Plugins

See [[Configuration: Plugins]].
