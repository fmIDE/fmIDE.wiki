Just 'name that thing', and fmIDE will do its best to show it to you!

## Name that thing via JSON parameter

Tell fmIDE what you want it to show you by passing it a JSON parameter naming that thing:

`{"script_name":"Hello"}` → Goes to the `Hello` script

`{"layout_name":"Examples List"}` → Goes to the `Examples List` layout

`{"value_list_name":"1"}` → Goes to the `1` value list (We all have a '1' value list, right?)

Note:
- *All* parameter names are in `lower_snake_case` for simplicity..

## Name that thing via fmp url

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



