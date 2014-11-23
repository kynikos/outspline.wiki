See [[Keyboard shortcuts]] for a generic introduction.

Note that some key combinations cannot be used because of upstream limitations.
See also [#349](/kynikos/outspline/issues/349).

##### [Interfaces.wxgui.ContextualShortcuts]

These shortcuts are always available.

    up = k
    down = j
    left = h
    right = l
    focus_database = ,
    focus_rightnb = .
    focus_logs = '

##### [Interfaces.wxgui.ContextualShortcuts.LeftNotebook]

These shortcuts are available when the left notebook is focused.

    cycle = Ctrl+l
    cycle_reverse = Ctrl+h
    focus_first = Ctrl+Shift+h
    focus_last = Ctrl+Shift+l
    show_logs = Shift+'
    save = s
    save_all = Shift+s
    close = w
    close_all = Shift+w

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
