##### [Plugins.wxcopypaste]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxtrayicon]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxtexthistory]

`enabled = on`: Enable/disable the plugin.

`max_undos = 1000`: The maximum number of text action to be saved for the undo engine of an item text editor.

`min_update_interval = 3`: The interval in seconds at which the undo engine checks for changes in the text.

##### [Plugins.wxdbsearch]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxscheduler]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxscheduler.TreeIcons]

`symbol = @`: The symbol to be used at the left of items in the database tree to show that they have scheduled events set. If leaving the value blank, the icon will be disabled.

`color = #0F52BA`: The color to be used for the `symbol` icon described above. It must be a string in the `#000000` format.

##### [Plugins.wxscheduler_basicrules]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxalarmslog]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.notify]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxoldalarms]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxtasklist]

`enabled = on`: Enable/disable the plugin.

`debug_mode = off`: If set to `on`, the application will not be protected against exceptions that could happen during the computation of tasks.

`refresh_delay = 25`: The miminum interval in milliseconds at which the list will be refreshed. You should not need to change this value; setting it too high or too low will degrade the performance.

`maximum_items = 300`: The maximum number of results to show in the list, beyond which a warning will be shown.

`first_weekday = 0`: The conventional first day of the week, from `0` Monday to `6` Sunday.

`show_navigator = yes`: Whether to show the navigator. This value is updated upon application exit with the current status.

`navigator_buttons = previous,next,reset,set,apply`: A comma-separated string representing the buttons to show in the navigator, and their order. The search range filters will always be displayed after them.

`active_alarms = auto`: If set to `in_range`, only the active alarms in the search range will be shown in the list. If set to `all`, all the active alarms will always be shown regardless of the search range. If set to `auto`, the list will behave as `in_range` when the search range does not include the current time, and as `all` when the search range does include the current time.

`show_gaps = no`: TODO

`show_overlappings = no`: TODO

`autoscroll = on`: TODO

`autoscroll_padding = 0`: TODO

`snooze_times = 5 60 1440`: TODO

##### [Plugins.wxtasklist.ColumnWidths]

`database = 100`: TODO

`heading = 300`: TODO

`start = 160`: TODO

`duration = 100`: TODO

`end = 160`: TODO

`state = 80`: TODO

`alarm = 160`: TODO

##### [Plugins.wxtasklist.Formats]

`database = short`: TODO

`start = %H:%M %a %d %b %Y`: TODO

`duration = expanded`: TODO

`end = start`: TODO

`alarm = start`: TODO

##### [Plugins.wxtasklist.Colors]

`past = auto`: TODO

`ongoing = #0F52BA`: TODO

`future = system`: TODO

`active = #FF7E00`: TODO

`gap = #228B22`: TODO

`overlapping = #ED1C24`: TODO

##### [Plugins.wxtasklist.DefaultFilter]

`mode = relative`: TODO

`low = -5`: TODO

`high = 1439`: TODO

`type = to`: TODO

`unit = minutes`: TODO

##### [Plugins.wxalarms]

`enabled = on`: Enable/disable the plugin.

`initial_geometry = 400x140`: The initial geometry of the alarms window.

`limit = 100`: The maximum number of alarms to display, above which a warning will be shown.

##### [Plugins.wxlinks]

`enabled = on`: Enable/disable the plugin.

##### [Plugins.wxlinks.TreeIcons]

`symbol = ~`: TODO

`color_valid = #FF7E00`: TODO

`color_broken = #ED1C24`: TODO

`color_target = #0F52BA`: TODO

`color_valid_and_target = #FF7E00`: TODO

`color_broken_and_target = #ED1C24`: TODO

##### [Plugins.wxdevelopment]

`enabled = on`: Enable/disable the plugin.

`simulator_delay = 1000`: TODO

##### [Plugins.wxdevelopment.TestFiles]

TODO

    db0 = ~/outspline_test_1.osl
    db1 = ~/outspline_test_2.osl
    db2 = ~/outspline_test_3.osl
