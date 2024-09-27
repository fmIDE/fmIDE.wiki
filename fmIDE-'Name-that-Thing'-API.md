![fmIDE Name that Thing API](images/fmide-name-that-thing-a-p-i-256.png)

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

- as `$var=value` parameters:
  - `$script_name="Hello World";$script_step_number=3`
- as JSON parameters:
  - `{"script_name":"Hello World", "script_step_number":3}`
- or in an fmp url by defining variables directly:
  - `&$script_name=Hello%20World&$script_step_number=3`

Note that *all* parameter names are in `lower_snake_case` for simplicity!

Check the [[full list of supported - and planned - parameters|fmIDE-'Name-that-Thing'-API-Parameters]] to discover more.

# Default Actions

When you name a thing, fmIDE triggers the default [[fmIDE Action|fmIDE-Actions]] (or actions) for that thing, for example:

| Thing | Default Action |
|-------|----------------|
| layout _name | Go to Layout |
| script_name  | Go to Script |
| custom_function_name  | Go to Custom Function |

fmIDE has a complete action interpreter built in, the Name that Thing converts the names to one or more actions and then interprets those actions.

See [[fmIDE Action Scripts]] for more.

# Name that thing via $var parameter

Tell fmIDE what you want it to show you by passing it a $var=value string:

`$script_name="Hello"` → Goes to the `Hello` script

`$layout_name="Examples List"` → Goes to the `Examples List` layout

`$value_list_name="1"` → Goes to the `1` value list (We all have a '1' value list, right?)

Note:

- This option is first available in version 20240927 @mrwatson-de 0.39:
- Separate multiple variables with `;`, like in a Let statement.

# Name that thing via JSON parameter

Tell fmIDE what you want it to show you by passing it a JSON parameter naming that thing:

`{"script_name":"Hello"}` → Goes to the `Hello` script

`{"layout_name":"Examples List"}` → Goes to the `Examples List` layout

`{"value_list_name":"1"}` → Goes to the `1` value list (We all have a '1' value list, right?)

# Name that thing via fmp url variables

If you are calling fmIDE via fmp url you can define the *variables* directly instead of passing a script parameter:

For example, if your file is called `fmguru`:

`fmp://$/fmguru?script=fmIDE&$script_name=Hello` → Goes to the `Hello` script

`fmp://$/fmguru?script=fmIDE&$layout_name=Examples%20List` → Goes to the `Examples List` layout

`fmp://$/fmguru?script=fmIDE&$value_list_name=Examples` → Goes to the `Examples` value list

Remember that the values in urls must be correctly encoded, so you'll need to use the GetAsURLEncoded function:

```
"fmp://$/fmguru?script=fmIDE&$layout_name=" & GetAsURLEncoded($layout_name)
```

Note the difference between running a script and opening a script for editing:

`fmp://$/fmguru?script==Hello"}` → *Runs* the `Hello` script

`fmp://$/fmguru?script=fmIDE&$script_name=Hello"}` → *Goes to* the `Hello` script
