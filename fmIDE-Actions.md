![fmIDE Actions](images/fmide-actions-256.png)

fmIDE processes fmIDE Actions - singly or as an [fmIDE Action Script](fmIDE-Action-Scripts).

fmIDE Actions are similar to script steps - and in some cases identical - but some actions go beyond what script steps can do.

Action names are quite flexible, any of the following name styles can be used.

- Go to Layout (Natural title case - preferred)
- Go to Layout (Title Case)
- go_to_layout (lower_snake_case)
- GoToLayout (UpperCamelCase)

Parameter names, on the other, hand must be in lower_snake_case

- layout_name (lower_snake_case)

## About this documentation

Should this documentation not be up to date, see the code in the fmIDE script itself
- [fmp://$/fmIDE?script=fmIDE&$script_name=fmIDE](fmp://$/fmIDE?script=fmIDE&$script_name=fmIDE)


# Structured Action List

- [Control Actions](#control-actions)
- [Navigation Actions](#navigation-actions)
- [Field Actions](#field-actions)
- [Record Actions](#record-actions)
- [Found Set Actions](#found-set-actions)
- [Windows Actions](#windows-actions)
- [Open / Manage Actions](#open--manage-actions)
- [Script Workspace Actions](#script-workspace-actions)
- [Metadata Actions](#metadata-actions)
- [Clipboard Actions](#clipboard-actions)
- [Miscellaneous Actions](#miscellaneous-actions)
- [fmIDE Actions](#fmide-actions)

## Control Actions

- [#](#-comment)
- [Perform Script](#perform-script)
- [Halt Script](#halt-script)
- [Pause](#pause)
- [If](#if)
- [Else If](#else-if)
- [Else](#else)
- [End If](#end-if)
- [Loop](#loop)
- [Exit Loop If](#exit-loop-if)
- [End Loop](#end-loop)
- [Set](#set)
- [Set Variable](#set-variable)

## Navigation Actions

- [Close Popover](#close-popover)
- [Go to Base Layout](#go-to-base-layout)
- [Go to Layout](#go-to-layout)
- [Go to Layout Field](#go-to-layout-field)
- [Go to Original Layout](#go-to-original-layout)
- [Go to Object](#go-to-object)
- [Go to Table Occurrence](#go-to-table-occurrence)
- [Enter Browse Mode](#enter-browse-mode)
- [Enter Layout Mode](#enter-layout-mode)
- [Enter Find Mode](#enter-layout-mode)
- [Enter Preview Mode](#enter-preview-mode)

## Field Actions

- [Set Field](#set-field)
- [Insert from URL](#insert-from-url)

## Record Actions

- [Go to Record/Request/Page](#go-to-recordrequestpage)
- [New Record/Request](#new-recordrequest)

## Found Set Actions

- [Show All Records](#show-all-records)
- [Perform Find](#perform-find)
- [Constrain Found Set](#constrain-found-set)
- [Extend Found Set](#extend-found-set)

## Windows Actions

## Open / Manage Actions

- [Open File Options](#open-file-options)
- [Open Manage Containers](#open-manage-containers)
- [Open Manage Custom Functions](#open-manage-custom-functions)
- [Open Manage Custom Menus](#open-manage-custom-menus)
- [Open Manage Database](#open-manage-database)
- [Open Manage Data Sources](#open-manage-external-data-sources)
- [Open Manage External Data Sources](#open-manage-external-data-sources)
- [Open Manage Layouts](#open-manage-layouts)
- [Open Manage Scripts](#open-manage-scripts)
- [Open Manage Security](#open-manage-security)
- [Open Manage Themes](#open-manage-themes)
- [Open Manage Value Lists](#open-manage-value-lists)
- [Open Preferences](#open-preferences)
- [Open Script Workspace](#open-script-workspace)
- [Open Upload To Host](#open-upload-to-host)

## Script Workspace Actions

- [Open Script Workspace](#open-script-workspace)
- [Open Manage Scripts](#open-manage-scripts)
- [Go to Script](#go-to-script)
- [Go to Script Step](#go-to-s)
- [Select Script Steps](#select-script-steps)


## Metadata Actions

- // [Save A Copy As Xml](#save-a-copy-as-xml) // security in discussion
- [Get Field Names](#get-field-names)

## Clipboard Actions

- [Convert Clipboard](#convert-clipboard)
- [Paste](#paste)
- [Paste in Current Layout](#paste-in-current-layout)

## Miscellaneous Actions

- [Show Custom Dialog](#show-custom-dialog)

## fmIDE Actions

- [Get Resource](#get-resource)
- [Get Version](#get-version)
- [Show Version](#show-version)
- [Store Keyboard Buffer](#store-keyboard-buffer)

---
# Actions A-Z

## \# (comment)

`# (comment)`

Comments are ignored, but allow you to document your action scripts.

## Beep

`Beep ( times )`

Beeps one or more times.

## Close Popover

`Close Popover`

Performs the equivalent script step.

## Constrain Found Set

`Constrain Found Set ( [query] )`

Performs the equivalent script step.

See description under [`Perform Find`](#perform-find)

## Convert Clipboard

`Convert Clipboard ( [to] )`

Converts the clipboard between FileMaker objects and (fmxmlsnippet) text.

## Else

`Else`

Performs the equivalent script step.

## Else If

`Else If ( value )`

Performs the equivalent script step.

## End If

`End If`

Performs the equivalent script step.

## End Loop

`End Loop`

Performs the equivalent script step.

## Enter Browse Mode

`Enter Browse Mode ( pause )`

Performs the equivalent script step.

## Enter Find Mode

`Enter Find Mode ( pause )`

Performs the equivalent script step.

## Enter Layout Mode

`Enter Layout Mode`

Enters layout mode by emitting a COMMAND+L.

Requires MBS Plugin.

## Enter Preview Mode

`Enter Preview Mode ( pause )`

Performs the equivalent script step.

## Execute FileMaker Data API

`Execute FileMaker Data API ( FIXME )`

Performs the equivalent script step.

## Exit Loop If

`Exit Loop ( value )`

Performs the equivalent script step.

## Exit Script

`Exit Script ( data, error )`

Performs the equivalent script step.

Warning: What data structures are returned is not yet defined!

## Extend Found Set

`Extend Found Set ( [query] )`

Performs the equivalent script step.

See description under [`Perform Find`](#perform-find)

## Find Script Step

`Find Script Step ( script_step_search_text, script_step_search_value )`

Searches the script steps for the given search term.

Note: You may have to press CMD + F then Enter to trigger the search in the script workspace.

## Get Field Names

`Get Field Names ( table_name, base_table_name )`

Returns field names from the given table

## Get Resource

`Get Resource ( resource_name )`

Returns a resource.

## Get Version

`GetVersion`

Returns the version number of fmIDE.

## Go to Account

`Go to Account ( account_name )`

Opens the Manage Security dialog, 

## Go to Base Layout

`Go to Base Layout ( base_table_name, table_name )`

Goes to the layout for the given table.

If present the fmIDE Callback Script [`fmIDE.GetBaseLayoutName ( base_table_name, table_name )`](https://github.com/fmIDE/fmIDE/wiki/Base-Tables,-Tables-and-Table-Occurrences-in-fmIDE#fmide-callback-script-fmidegetbaselayoutname) is called, and returns the `base_layout_name` of the corresponding `Base Layout`.

If no callback script is present, then the layout with the same name as the `Table`/`Base Table` is used.


## Go to Base Table

`Go to Base Table ( base_table_name, table_name )`

Opens the `Database Management` dialog in the context of the `Base Table` and remembers the base-table name.

This is achieved by

1. Passing the table details to the [`Go to Base Layout ( base_table_name, table_name )`](#go-to-base-layout) action to go to the corresponding `Base Layout`
2. Performing an [`Open Manage Database`](#) action.

## Go to Custom Function

`Go to Custom Function ( custom_function_name )`

Opens the `Manage Custom Functions` dialog, and remembers the name.

## Go to Custom Menu

`Go to Custom Menu ( custom_menu_name )`

Opens the `Manage Custom Menus` dialog, and remembers the name / goes to (tries to go to) the named custom menu.

## Go to Custom Menu Item

`Go to Custom Menu Item ( custom_menu_name, custom_menu_item_name )`

Opens the `Manage Custom Menus dialog`, and remembers the name / goes to (tries to go to) the named custom menu item.

## Go to Custom Menu Set

`Go to Custom Menu Set ( custom_menu_set_name )`

Opens the `Manage Custom Menus` dialog, and remembers the name / goes to (tries to go to) the named custom menu set.

## Go to Extended Privilege

`Go to Extended Privilege ( extended_privilege_name )`

Opens the Manage Security dialog, and remembers the name / goes to (tries to go to) the named extended privilege.

## Go to External Data Source

`Go to External Data Source ( external_data_source_name )`

Opens the Manage Custom Menus dialog, and remembers the name / goes to (tries to go to) the named custom menu set.

## Go to Layout

`Go to Layout ( by, layout_name, layout_number, layout_id )`

Performs the equivalent script step.

## Go to Layout Field

`Go to Layout Field ( layout_field_name, layout_name )`

Goes to the named layout field on the current/specified layout.

## Go to Next Field

`Go to Next Field`

Performs the equivalent script step.

## Go to Object

`Go to Object ( object_name )`

Performs the equivalent script step.

## Go to Original Layout

`Go to Original Layout`

Performs the equivalent script step.

## Go to Original Window

`Go to Original Window`

Goes to the original window that was active at the start of the action script.

## Go to Previous Field

`Go to Previous Field`

Performs the equivalent script step.

## Go to Privilege Set

`Go to Privilege Set ( privilege_set_name ) `

Opens the `Manage Security` dialog, and remembers the name.

## Go to Record/Request/Page

`Go to Record/Request/Page ( record, exit_after_last )`

Performs the equivalent script step.

## Go to Script

`Go to Script ( script_name, script_name_stub, script_step_number, script_step_number_to )`

Opens the script in the script workspace, and selects line(s).

## Go to Script Step

`Go to Script Step ( script_step_number, script_step_number_to, script_name, script_name_stub )`

Selects line(s) in the current/specified script in the script workspace.

## Go to Table

`Go to Table ( table_name )`

Opens the `Manage Database` dialog, and remembers the name.

## Go to Table Occurrence

`Go to Table Occurrence ( t_o_name )`

Opens the `Manage Database` dialog, and remembers the name.

## Go to Theme

`Go to Theme ( theme_name )`

Performs an `Open Manage Themes` step and remembers the name.

## Go to Value List

`Go to Value List ( value_list_name )`

Performs an `Open Manage Value Lists` step and remembers the name.

## Halt Script

`Halt Script`

Performs the equivalent script step.

## Hello

`Hello`

Shows a 'Hello' dialog. Good for testing.

## If

`If ( value )`

Performs the equivalent script step.

## Insert from URL

`Insert from URL ( select, with_dialog, target, url, curl_options, do_not_automatically_encode_url )`

Performs the equivalent script step.

## Loop

`Loop`

Performs the equivalent script step.

## New Record/Request

`New Record/Request`

also

`New Record`
`New Request`

Performs the equivalent script step.

## Open File Options

`Open File Options`

Performs the equivalent script step.

## Open Manage Containers

`Open Manage Containers`

Performs the equivalent script step.

## Open Manage Custom Functions

`Open Manage Custom Functions`

Opens the custom functions dialog.

Note:

- Since there is no script step for custom functions, this action is implemented using MBS menu-clicking.
- Since the menu item is grayed out - even during a script pause! - this action uses a **Hiatus**
  - A Hiatus (or Script continuation) is where fmIDE magically halts the script for a moment, before continuing exactly where it left off. [**More todo**]

## Open Manage Custom Menus

`Open Manage Custom Menus`

Opens the Custom Menus dialog.

Note:

- Since there is no script step for custom menus, this action is implemented using MBS menu-clicking.
- Since the menu item is grayed out - even during a script pause! - this action uses a **Hiatus**
  - A Hiatus (or Script continuation) is where fmIDE magically halts the script for a moment, before continuing exactly where it left off. [**More todo**]

## Open Manage Database

`Open Manage Database`

Performs the equivalent script step.

## Open Manage External Data Sources

`Open Manage External Data Sources`

Performs the equivalent script step.

## Open Manage Layouts

`Open Manage Layouts`

Performs the equivalent script step.

## Open Manage Scripts

`Open Manage Scripts`

Performs the equivalent script step.

## Open Manage Security

`Open Manage Security`

Performs the equivalent script step.

## Open Manage Themes

`Open Manage Themes`

Performs the equivalent script step.

## Open Manage Value Lists

`Open Manage Value Lists`

Performs the equivalent script step.

## Open Preferences

`Open Preferences`

Performs the equivalent script step.

## Open Script Workspace

`Open Script Workspace`

Performs the equivalent script step.

## Open Upload To Host

`Open Upload To Host`

Performs the equivalent script step.

## Open Url

`Open Url ( url ) `

Performs the equivalent script step.

## Paste

`Paste ( [xml] )`

Performs a paste.

## Paste In Current Layout

`Paste In Current Layout`

Enters layout mode and pastes.

## Pause

`Pause ( indefinitely, seconds, hiatus )`

Similar to the Pause/Resume Script step, but extends the functionality by introducing an option [hiatus](fmide-Hiatus) (= a small interruption of the process.)

If `hiatus` is false or not present

- Performs the equivalent script step.

otherwise, if `hiatus` is true

- Performs a [hiatus](fmide-Hiatus), which causes the script to halt and restart after the given number of `seconds`.

Note:
- A hiatus is necessary to free up the GUI for automated GUI interactions
- A method of continuing from an indefinate hiatus has not yet been implemented and thus an indefinate hiatus is not currently supported


## Perform Find

`Perform Find ( [query] )`

Performs the equivalent script step.

`Perform Find`, `Constrain Found Set`, and `Extend Found Set` all use the following query structure to define their search criteria.

The operator can be any of FileMaker's search operators.

Here is an example of the JSON structure:

```
[0].GoToLayout.layout_name="Example"
[1].action_name="Perform Find"
[1].query.request[0].criteria[0].field_name=GetFieldName ( Example::Script )
[1].query.request[0].criteria[0].value="Go to"
[1].query.request[1].criteria[0].field_name=GetFieldName ( Example::Script )
[1].query.request[1].criteria[0].operator="=="
[1].query.request[1].criteria[0].value="layout_name → Go to Layout"
[1].query.request[1].omit=True
```

## Perform Script

`Perform Script ( script_name, script_parameter )`

Performs the equivalent script step.

## Press

`Press ( key, command_key ) `

Presses the key using MBS plugin.

- `key`: Presses the given key.
- `command_key`: Holds command down and presses the given key.

 **[IN DEVELOPMENT]**

## Refresh Window

`Refresh Window`

Performs the equivalent script step.

## Save A Copy As Xml

// `Save A Copy As Xml ( file_path )` // security in discussion

Performs the equivalent script step.

## Select Script Steps

`Select Script Steps ( script_step_range, script_step_number, script_step_number_to )`

Selects the given script steps.

`script_step_range`  = `«from»` `«sep»` `«to»` // For «sep» use two dots `..`, three dots `...`, ellipsis `…` or return `¶`

## Select Window

`Select Window`

Performs the equivalent script step.

## Set

`Set ( target, value )`

Performs a Set Variable or a Set Field, depending on the type of `target`.

`target` and `value` are evaluated to get the final value.

Note: Script variables do not survive a hiatus.



JSON only: `Set.${$}«variable-name»`

In JSON you can use the target variable name as key. 

JSON only: `Set.«table»::«field»`

In JSON you can use the target table::field name as key. 

## Set Field

`Set Field ( target, value )`

Performs the equivalent script step (by name).

`target` and `value` are evaluated to get the final value.

## Set Variable

`Set Variable ( target, value )`

Performs the equivalent script step.

`target` and `value` are evaluated to get the final value.

Note: Script variables do not survive a hiatus.

## Show All Records

`Show All Records`

Performs the equivalent script step.

## Show Custom Dialog

`Show Custom Dialog ( message, buttons_list )`

Performs the equivalent script step.

## Show Version

`ShowVersion`

Shows the version number of fmIDE, then returns it.

## Store Keyboard Buffer

`Store Keyboard Buffer ( keys FIXME )`

Places the specified text into the keyboard buffer.

The fmIDE keyboard buffer is a file in your documents folder, that an external macro app can read and regurgitate.
