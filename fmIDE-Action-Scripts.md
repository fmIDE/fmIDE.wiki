fmIDE processes [fmIDE Actions](fmIDE-Actions).

An fmIDE Action Script is simply a list of fmIDE Actions. 

There are several ways to pass [fmIDE Actions](fmIDE-Actions) to fmIDE.

- trigger an action by just passing a thing name (see [fmIDE 'Name that Thing' API](fmIDE-'Name-that-Thing'-API)
- **New in fmIDE 0.42** pass an [fmJAML](https://github.com/fmIDE/fmJAML) array text 
- pass a single fmIDE `action` as JSON
- pass a JSON array of actions
- pass a JSON array of action parameters
- pass a JSON `actions` Parameter containing an array of actions

# An Action Array

Here is a simple Hello World action script

```
JSONSetElement( "[]"
; ["[0].Show Custom Dialog.message" ; "\"Hello World\""; JSONString]
)
```

Here is a Hello World action script with a $name parameter

```
JSONSetElement( "[]"
; ["[0].Set.$name" ; Quote ( "World" ; JSONString]
; ["[1].Show Custom Dialog.message" ; "\"Hello \" & $name"; JSONString]
)
```

Here is a slightly more complicated script to calculate 10 factorial:

```
JSONSetElement( "[]"
; ["[0].Set.$r" ; 1 ; JSONNumber]
; ["[1].Set.$i" ; 1 ; JSONNumber]
; ["[2].Set.$n" ; 10 ; JSONNumber]
; ["[3].Loop" ; "" ; JSONNull]
; ["[4].    Exit Loop If.value" ; "$i>$n" ; JSONString]
; ["[5].    Set.$r" ; "$r*$i" ; JSONString]
; ["[6].    Set.$i" ; "$i+1" ; JSONString]
; ["[7].End Loop" ; "" ; JSONNull]
; ["[8].Show Custom Dialog.message" ; "$n & \"! = \" & $r"; JSONString]
)
```

Note that you can add indentation!

(Page 🚧 under construction 🚧 )