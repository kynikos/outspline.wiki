See [[Keyboard shortcuts]] for more generic shortcuts and to understand the
difference between [global](#global-shortcuts) and
[contextual](#contextual-shortcuts) shortcuts.

Note that some key combinations cannot be used because of upstream limitations.
See also [#349](/kynikos/outspline/issues/349).

### Generic navigation

The contextual shortcuts below are always available and configurable in the
`[Interfaces.wxgui.ContextualShortcuts]` section of the configuration file.

Action | Global shortcut | Contextual shortcut | Global option | Contextual option
-------|-----------------|---------------------|---------------|------------------
Go up                | `Up`    | `k`       |                | `up`
Go down              | `Down`  | `j`       |                | `down`
Go left              | `Left`  | `h`       |                | `left`
Go right             | `Right` | `l`       |                | `right`
Focus the database   |         | `,`       |                | `focus_database`
Focus the right notebook |     | `.`       |                | `focus_rightnb`
Focus the logs       |         | `'`       |                | `focus_logs`

### Databases

The contextual shortcuts below are available when the left notebook is focused,
and can be configured in the
`[Interfaces.wxgui.ContextualShortcuts.LeftNotebook]` section of the
configuration file.

Action | Global shortcut | Contextual shortcut | Global option | Contextual option
-------|-----------------|---------------------|---------------|------------------
Cycle through the databases | | `Ctrl+l`       |              | `cycle`
Cycle through the databases (reverse) | | `Ctrl+h` |          | `cycle_reverse`
Focus first database |   | `Ctrl+Shift+h`      |              | `focus_first`
Focus last database  |   | `Ctrl+Shift+l`      |              | `focus_last`
Show the logs |          | `Shift+'`           |              | `show_logs`
Save the selected database | | `s`             |              | `save`
Save all the databases | | `Shift+s`           |              | `save_all`
Close the selected database | | `w`            |              | `close`
Close all the databases | | `Shift+w`          |              | `close_all`

***WORK IN PROGRESS...***

### Contextual shortcuts

##### [Interfaces.wxgui.ContextualShortcuts.LeftNotebook.Database]

These shortcuts are available when the database tree in the left notebook is
focused.

    expand = l
    collapse = h
    select = a
    unselect = Shift+a
    undo = u
    redo = r
    create_sibling = i
    create_child = Shift+i
    move_up = m
    move_down = n
    move_to_parent = p
    edit = e
    delete = d

##### [Interfaces.wxgui.ContextualShortcuts.LeftNotebook.Logs]

These shortcuts are available when the logs in the left notebook are focused.

    cycle = Ctrl+j
    cycle_reverse = Ctrl+k

##### [Interfaces.wxgui.ContextualShortcuts.LeftNotebook.Logs.History]

These shortcuts are available when the history log in the left notebook is
focused.

    undo = u
    redo = r

##### [Interfaces.wxgui.ContextualShortcuts.RightNotebook]

These shortcuts are available when the right notebook is focused.

    cycle = Ctrl+l
    cycle_reverse = Ctrl+h
    focus_first = Ctrl+Shift+h
    focus_last = Ctrl+Shift+l
    close = w

##### [Interfaces.wxgui.ContextualShortcuts.RightNotebook.Editor]

These shortcuts are available when an item editor in the right notebook is
focused.

    apply = a
    find = f
    focus_text = t

##### [Plugins.wxcopypaste.ContextualShortcuts]

These shortcuts are available when the database tree in the left notebook is
focused.

    cut = x
    copy = c
    paste_siblings = v
    paste_children = Shift+v

##### [Plugins.wxdbsearch.ContextualShortcuts]

These shortcuts are available when a search tab in the right notebook is
focused.

    search = s
    find = f
    edit = e

##### [Plugins.wxscheduler.ContextualShortcuts]

These shortcuts are available when the scheduler plugin in an item editor in
the right notebook is focused.

    focus = r
    toggle = Shift+r

##### [Plugins.wxalarmslog.ContextualShortcuts]

These shortcuts are available when the alarms log in the left notebook is
focused.

    find = f

##### [Plugins.wxtasklist.ContextualShortcuts]

These shortcuts are available when the schedule tab in the right notebook is
focused.

    prev_page = Shift+h
    next_page = Shift+l
    apply = a
    set = Shift+a
    reset = r
    autoscroll = u
    toggle_autoscroll = Shift+u
    find = f
    edit = e
    snooze = s
    snooze_all = Shift+s
    dismiss = d
    dismiss_all = Shift+d
    toggle_navigator = n
    toggle_gaps = g
    toggle_overlappings = o

##### [Plugins.wxlinks.ContextualShortcuts]

These shortcuts are available when the links manager plugin in an item editor
in the right notebook is focused.

    focus = n
    toggle = Shift+n



### Global shortcuts

##### [Interfaces.wxgui.GlobalShortcuts.File]

These are the shortcuts for the File main menu.

    new_database = Ctrl+Shift+n
    open_database = Ctrl+o
    save_database = Ctrl+s
    save_all_databases = Ctrl+Shift+s
    properties =
    close_database = Ctrl+Shift+w
    close_all_databases =
    exit = Ctrl+q

##### [Interfaces.wxgui.GlobalShortcuts.Database]

These are the shortcuts for the Database main menu.

    undo = Ctrl+Shift+z
    redo = Ctrl+Shift+y
    create_item = Ctrl+i
    create_child = Ctrl+Shift+i
    move_up = Ctrl+Shift+u
    move_down = Ctrl+Shift+d
    move_to_parent = Ctrl+Shift+p
    edit = Ctrl+e
    delete = Ctrl+Delete

##### [Interfaces.wxgui.GlobalShortcuts.Edit]

These are the shortcuts for the Editor main menu.

    select_all = Ctrl+a
    cut = Ctrl+x
    copy = Ctrl+c
    paste = Ctrl+v
    find = Ctrl+Shift+f
    apply = Ctrl+Enter
    apply_all = Ctrl+Shift+Enter

##### [Interfaces.wxgui.GlobalShortcuts.View.Databases]

These are the shortcuts for the View > Databases main menu.

    cycle = F3
    cycle_reverse = F2
    focus = Ctrl+F2
    focus_1 = Ctrl+1
    focus_2 = Ctrl+2
    focus_3 = Ctrl+3
    focus_4 = Ctrl+4
    focus_5 =
    focus_6 =
    focus_7 =
    focus_8 =
    focus_9 =
    focus_last = Ctrl+5

##### [Interfaces.wxgui.GlobalShortcuts.View.Logs]

These are the shortcuts for the View > Logs main menu.

    show = Ctrl+F9
    cycle = F9
    cycle_reverse = F8
    focus = Ctrl+F8

##### [Interfaces.wxgui.GlobalShortcuts.View.Logs.Items]

These are the shortcuts for the View > Logs > Items main menu.

    select =

##### [Interfaces.wxgui.GlobalShortcuts.View.RightNotebook]

These are the shortcuts for the View > Right notebook main menu.

    cycle = F5
    cycle_reverse = F4
    focus = Ctrl+F4
    focus_1 = Ctrl+6
    focus_2 = Ctrl+7
    focus_3 = Ctrl+8
    focus_4 = Ctrl+9
    focus_5 =
    focus_6 =
    focus_7 =
    focus_8 =
    focus_9 =
    focus_last = Ctrl+0
    close = Ctrl+w

##### [Interfaces.wxgui.GlobalShortcuts.View.Editors]

These are the shortcuts for the View > Editor main menu.

    focus_text_area = F6

##### [Plugins.wxcopypaste.GlobalShortcuts]

These are the shortcuts for the Database main menu.

    cut = Ctrl+Shift+x
    copy = Ctrl+Shift+c
    paste = Ctrl+Shift+v
    paste_children = Ctrl+Shift+b

##### [Plugins.wxtrayicon.GlobalShortcuts]

These are the shortcuts for the File main menu.

    minimize = Ctrl+Shift+q

##### [Plugins.wxtexthistory.GlobalShortcuts]

These are shortcuts for the Editor main menu.

    undo = Ctrl+z
    redo = Ctrl+y

##### [Plugins.wxscheduler.GlobalShortcuts]

These are the shortcuts for the View > Editor > Scheduler main menu.

    focus =
    toggle = Ctrl+@

##### [Plugins.wxdbsearch.GlobalShortcuts]

These are the shortcuts for the Search main menu.

    new_search = Ctrl+f
    start_search =
    find_item =
    edit_item =

##### [Plugins.wxtasklist.GlobalShortcuts]

These are the shortcuts for the Schedule main menu.

    scroll_to_ongoing = Ctrl+;

##### [Plugins.wxtasklist.GlobalShortcuts.Items]

These are more shortcuts for the Schedule main menu.

    find_selected = Ctrl+'
    edit_selected =
    snooze_selected = Ctrl+[
    snooze_all = Ctrl+{
    dismiss_selected = Ctrl+]
    dismiss_all = Ctrl+}

##### [Plugins.wxtasklist.GlobalShortcuts.Navigator]

These are the shortcuts for the Schedule > Navigator main menu.

    previous = Ctrl+,
    next = Ctrl+.
    apply =
    set =
    reset = Ctrl+r

##### [Plugins.wxtasklist.GlobalShortcuts.View]

These are the shortcuts for the View > Schedule main menu.

    show = Ctrl+F11
    focus =
    show_navigator = F11
    toggle_gaps = Ctrl+<
    toggle_overlappings = Ctrl+>

##### [Plugins.wxalarmslog.GlobalShortcuts]

These are the shortcuts for the View > Logs > Alarms main menu.

    select =
    find =

##### [Plugins.wxalarms.GlobalShortcuts]

This is the shortcut for the View main menu.

    show = Ctrl+^

##### [Plugins.wxlinks.GlobalShortcuts]

These are the shortcuts for the View > Editor > Links manager main menu.

    focus =
    toggle = Ctrl+~
