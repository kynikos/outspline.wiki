### Core options

##### [Log]

`log_level_stdout = 1`: TODO

`log_level_file = 0`: TODO

`log_file = ~/.config/outspline/outspline.log`: TODO

##### [Save]

`default_extension = osl`: TODO

##### [History]

`default_soft_limit = 60`: TODO

`time_limit = 15`: TODO

`hard_limit = 120`: TODO

### Addons

All addons are enabled by default, but you can use the `enabled` option to disable some; note that disabling an addon that is required by another that is left enabled will result in Outspline refusing to start and raising a dependency error.

#### Extensions

See [[Configuration: Extensions]].

#### Interfaces

See [[Configuration: Interfaces]].

##### Keyboard shortcuts

The *wxgui* interface supports two groups of keyboard shortcuts, which are documented separately:

* [[global shortcuts|Configuration: Global shortcuts]] correspond to actions in the main menu, and are always available.
* [[contextual shortcuts|Configuration: Contextual shortcuts]] are available only if certain parts of the interface have focus, and allow using easier shortcuts as alternatives to the global ones. Note that contextual shortcuts are disabled by default.

Note that some key combinations cannot be used because of upstream limitations. See also [#349](https://github.com/kynikos/outspline/issues/349).

#### Plugins

See [[Configuration: Plugins]].
