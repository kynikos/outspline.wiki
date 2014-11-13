Note that some keyboard shortcuts cannot be used because of upstream limitations. See also [#349](https://github.com/kynikos/outspline/issues/349).

    [Log]
    log_level_stdout = 1
    log_level_file = 0
    log_file = ~/.config/outspline/outspline.log

    [Save]
    default_extension = osl

    [History]
    default_soft_limit = 60
    time_limit = 15
    hard_limit = 120

    [Extensions.copypaste]
    enabled = on

    [Extensions.development]
    enabled = on

    [Extensions.links]
    enabled = on
    sync_text = yes

    [Extensions.organism]
    enabled = on

    [Extensions.organism_alarms]
    enabled = on
    default_log_soft_limit = 20
    log_time_limit = 15
    log_hard_limit = 120
    old_alarms_threshold = 100

    [Extensions.organism_basicrules]
    enabled = on

    [Extensions.organism_timer]
    enabled = on
    old_alarms_delay = 250

    [Interfaces.wxgui]
    enabled = on
    initial_geometry = 900x700
    maximized = no
    tree_sash_position = 3.00334448161
    tree_auto_sash_gravity = yes
    logs_sash_position = 6.0
    logs_auto_sash_gravity = no
    remember_geometry = yes
    autohide_menubar = no
    remember_session = yes
    show_logs = yes
    max_editor_tab_length = 20
    text_process_tab = no
    text_min_upd_time = 2
    max_exceptions = 1
    plugin_focus_color = system
    extended_shortcuts = off

    [Interfaces.wxgui.History]
    debug = no
    color_done = #FF7E00
    color_undone = none
    color_saved = #0F52BA

    [Interfaces.wxgui.TreeIcons]
    symbol = +
    color = #0F52BA

    [Interfaces.wxgui.Shortcuts.File]
    new_database = Ctrl+Shift+n
    open_database = Ctrl+o
    save_database = Ctrl+s
    save_all_databases = Ctrl+Shift+s
    properties =
    close_database = Ctrl+Shift+w
    close_all_databases =
    exit = Ctrl+q

    [Interfaces.wxgui.Shortcuts.Database]
    undo = Ctrl+Shift+z
    redo = Ctrl+Shift+y
    create_item = Ctrl+i
    create_child = Ctrl+Shift+i
    move_up = Ctrl+Shift+u
    move_down = Ctrl+Shift+d
    move_to_parent = Ctrl+Shift+p
    edit = Ctrl+e
    delete = Ctrl+Delete

    [Interfaces.wxgui.Shortcuts.Edit]
    select_all = Ctrl+a
    cut = Ctrl+x
    copy = Ctrl+c
    paste = Ctrl+v
    find = Ctrl+Shift+f
    apply = Ctrl+Enter
    apply_all = Ctrl+Shift+Enter

    [Interfaces.wxgui.Shortcuts.View.Databases]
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

    [Interfaces.wxgui.Shortcuts.View.Logs]
    show = Ctrl+F9
    cycle = F9
    cycle_reverse = F8
    focus = Ctrl+F8

    [Interfaces.wxgui.Shortcuts.View.Logs.Items]
    select =

    [Interfaces.wxgui.Shortcuts.View.RightNotebook]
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

    [Interfaces.wxgui.Shortcuts.View.Editors]
    focus_text_area = F6

    [Interfaces.wxgui.ExtendedShortcuts]
    up = k
    down = j
    left = h
    right = l
    focus_database = ,
    focus_rightnb = .
    focus_logs = '

    [Interfaces.wxgui.ExtendedShortcuts.LeftNotebook]
    cycle = Ctrl+l
    cycle_reverse = Ctrl+h
    focus_first = Ctrl+Shift+h
    focus_last = Ctrl+Shift+l
    show_logs = Shift+'
    save = s
    save_all = Shift+s
    close = w
    close_all = Shift+w

    [Interfaces.wxgui.ExtendedShortcuts.LeftNotebook.Database]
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

    [Interfaces.wxgui.ExtendedShortcuts.LeftNotebook.Logs]
    cycle = Ctrl+j
    cycle_reverse = Ctrl+k

    [Interfaces.wxgui.ExtendedShortcuts.LeftNotebook.Logs.History]
    undo = u
    redo = r

    [Interfaces.wxgui.ExtendedShortcuts.RightNotebook]
    cycle = Ctrl+l
    cycle_reverse = Ctrl+h
    focus_first = Ctrl+Shift+h
    focus_last = Ctrl+Shift+l
    close = w

    [Interfaces.wxgui.ExtendedShortcuts.RightNotebook.Editor]
    apply = a
    find = f
    focus_text = t

    [Plugins.notify]
    enabled = on

    [Plugins.wxalarms]
    enabled = on
    initial_geometry = 400x140
    limit = 100

    [Plugins.wxalarms.Shortcuts]
    show = Ctrl+^

    [Plugins.wxalarmslog]
    enabled = on

    [Plugins.wxalarmslog.Shortcuts]
    select =
    find =

    [Plugins.wxalarmslog.ExtendedShortcuts]
    find = f

    [Plugins.wxcopypaste]
    enabled = on

    [Plugins.wxcopypaste.Shortcuts]
    cut = Ctrl+Shift+x
    copy = Ctrl+Shift+c
    paste = Ctrl+Shift+v
    paste_children = Ctrl+Shift+b

    [Plugins.wxcopypaste.ExtendedShortcuts]
    cut = x
    copy = c
    paste_siblings = v
    paste_children = Shift+v

    [Plugins.wxdbsearch]
    enabled = on

    [Plugins.wxdbsearch.Shortcuts]
    new_search = Ctrl+f
    start_search =
    find_item =
    edit_item =

    [Plugins.wxdbsearch.ExtendedShortcuts]
    search = s
    find = f
    edit = e

    [Plugins.wxdevelopment]
    enabled = on
    simulator_delay = 1000

    [Plugins.wxdevelopment.TestFiles]
    db0 = ~/outspline_test_1.osl
    db1 = ~/outspline_test_2.osl
    db2 = ~/outspline_test_3.osl

    [Plugins.wxlinks]
    enabled = on

    [Plugins.wxlinks.TreeIcons]
    symbol = ~
    color_valid = #FF7E00
    color_broken = #ED1C24
    color_target = #0F52BA
    color_valid_and_target = #FF7E00
    color_broken_and_target = #ED1C24

    [Plugins.wxlinks.Shortcuts]
    focus =
    toggle = Ctrl+~

    [Plugins.wxlinks.ExtendedShortcuts]
    focus = n
    toggle = Shift+n

    [Plugins.wxoldalarms]
    enabled = on

    [Plugins.wxscheduler]
    enabled = on

    [Plugins.wxscheduler.TreeIcons]
    symbol = @
    color = #0F52BA

    [Plugins.wxscheduler.Shortcuts]
    focus =
    toggle = Ctrl+@

    [Plugins.wxscheduler.ExtendedShortcuts]
    focus = r
    toggle = Shift+r

    [Plugins.wxscheduler_basicrules]
    enabled = on

    [Plugins.wxtasklist]
    enabled = on
    debug_mode = off
    refresh_delay = 25
    maximum_items = 300
    first_weekday = 0
    show_navigator = yes
    navigator_buttons = previous,next,reset,set,apply
    active_alarms = auto
    show_gaps = no
    show_overlappings = no
    autoscroll = on
    autoscroll_padding = 0
    snooze_times = 5 60 1440

    [Plugins.wxtasklist.ColumnWidths]
    database = 100
    heading = 300
    start = 160
    duration = 100
    end = 160
    state = 80
    alarm = 160

    [Plugins.wxtasklist.Formats]
    database = short
    start = %H:%M %a %d %b %Y
    duration = expanded
    end = start
    alarm = start

    [Plugins.wxtasklist.Colors]
    past = auto
    ongoing = #0F52BA
    future = system
    active = #FF7E00
    gap = #228B22
    overlapping = #ED1C24

    [Plugins.wxtasklist.DefaultFilter]
    mode = relative
    low = -5
    high = 1439
    type = to
    unit = minutes

    [Plugins.wxtasklist.Shortcuts]
    scroll_to_ongoing = Ctrl+;

    [Plugins.wxtasklist.Shortcuts.Items]
    find_selected = Ctrl+'
    edit_selected =
    snooze_selected = Ctrl+[
    snooze_all = Ctrl+{
    dismiss_selected = Ctrl+]
    dismiss_all = Ctrl+}

    [Plugins.wxtasklist.Shortcuts.Navigator]
    previous = Ctrl+,
    next = Ctrl+.
    apply =
    set =
    reset = Ctrl+r

    [Plugins.wxtasklist.Shortcuts.View]
    show = Ctrl+F11
    focus =
    show_navigator = F11
    toggle_gaps = Ctrl+<
    toggle_overlappings = Ctrl+>

    [Plugins.wxtasklist.ExtendedShortcuts]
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

    [Plugins.wxtexthistory]
    enabled = on
    max_undos = 1000
    min_update_interval = 3

    [Plugins.wxtexthistory.Shortcuts]
    undo = Ctrl+z
    redo = Ctrl+y

    [Plugins.wxtrayicon]
    enabled = on

    [Plugins.wxtrayicon.Shortcuts]
    minimize = Ctrl+Shift+q

    [Interfaces.wxgui.SessionFiles]
    db0 = /home/dario/Desktop/new_database.osl
