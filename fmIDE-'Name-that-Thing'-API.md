![fmIDE Name that Thing API](images/fmIDE_NameThatThingApi_128.png)

Just 'name that thing', and fmIDE will do its very best to show it to you!

# Naming things

The fmIDE 'Name that Thing' API accepts parameters like

- `script_name` : `Hello World`
- `script_step_number` : `3`
- `table_name` : `Example`
- `field_name` : `Description`
- `custom_function_name` : `_Format_Text`

The syntax you use depends on how you call the `fmIDE` API script / pass the parameters.

You can pass parameters…

- as JSON parameters
  - `{"script_name": "Hello World"}`
- or - in an fmp url - by simply defining variables
  - `&$script_name=Hello%20World`

Check the [full list of supported - and planned - parameters](fmIDE-'Name-that-Thing-API'-Parameters) to discover more.

# Name that thing via JSON parameter

Tell fmIDE what you want it to show you by passing it a JSON parameter naming that thing:

`{"script_name":"Hello"}` → Goes to the `Hello` script

`{"layout_name":"Examples List"}` → Goes to the `Examples List` layout

`{"value_list_name":"1"}` → Goes to the `1` value list (We all have a '1' value list, right?)

Note:
- *All* parameter names are in `lower_snake_case` for simplicity..

# Name that thing via fmp url

If you are calling fmIDE via fmp url, it is even easier! Just define a *variable* instead of passing a script parameter.

For example, if your file is called `fmguru`:

`fmp://$/fmguru?script=fmIDE&$script_name=Hello"}` → Goes to the `Hello` script

`fmp://$/fmguru?script=fmIDE&$layout_name=Examples%20List` → Goes to the `Examples List` layout

`fmp://$/fmguru?script=fmIDE&$value_list_name=Examples` → Goes to the `Examples` value list

Remember that the values in urls must be correctly encoded, so you'll need to use the GetAsURLEncoded function:

```
"fmp://$/fmguru?script=fmIDE&$layout_name=" & GetAsURLEncoded($layout_name)
```

Note the difference between running a script and opening a script for editing:

`fmp://$/fmguru?script==Hello"}` → *Runs* the `Hello` script

`fmp://$/fmguru?script=fmIDE&$script_name=Hello"}` → *Goes to* the `Hello` script


## One URL to bind them

As in the Lord of the Rings the one ring existed to rule all rings, there shall be one URL to bind all FileMaker IDEs:

Here is a template to illustrate the URL:

```
{{$fmp}}://{{$server_address}}/{{%$target_file_name%}}?script=fmIDE
&$account_name={{%$account_name%}}
&$base_table_name={{%$base_table_name%}}
&$custom_function_name={{%$custom_function_name%}}
&$custom_menu_item_name={{%$custom_menu_item_name%}}
&$custom_menu_name={{%$custom_menu_name%}}
&$custom_menu_set_name={{%$custom_menu_set_name%}}
&$extended_privilege_name={{%$extended_privilege_name%}}
&$external_data_source_name={{%$external_data_source_name%}}
&$field_name={{%$field_name%}}
&$field_id={{%$field_id%}}
&$file_name={{%$file_name%}}
&$layout_name={{%$layout_name%}}
&$object_name={{%$object_name%}}
&$privilege_set_name={{%$privilege_set_name%}}
&$script_name={{%$script_name%}}
&$script_name_stub={{%$script_name_stub%}}
&$script_step_name={{%$script_step_name%}}
&$table_name={{%$table_name%}}
&$theme_name={{%$theme_name%}}
&$t_o_name={{%$t_o_name%}}
&$value_list_name={{%$value_list_name%}}
&$window_name={{%$window_name%}}
```

If a FileMaker tool or database can feed this URL with variables, it can integrate with any fmIDE-powered database!