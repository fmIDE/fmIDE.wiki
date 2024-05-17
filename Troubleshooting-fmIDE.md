This page helps you when you are in trouble with fmIDE…

…or at least I hope one day it will! 🚧 page VERY under construction 🚧

# Topics

- Install troubles
  - «todo»
- Runtime troubles: Dealing with errors, while using fmIDE
  - [Error 802 - Unable to open file - when going to a thing](#user-content-error-802---unable-to-open-file---when-going-to-a-thing)
  - [Error XXX - Permission - when going to a thing](#)


# Install troubles

«todo»

# Runtime troubles

## Error 802 - Unable to open file - when going to a thing

When trying to go to a thing in a file you may see error 802.

<img width="1084" alt="image" src="https://github.com/fmIDE/fmIDE/assets/1243002/6235c022-d8c2-4891-8a6e-8507b063e0a1">


Maybe…

- the file could not be found because it is not open
  - if the fmpurl starts with `fmp##://$/…` fmIDE is looking for an *open* file ($ = open file)
- the file could not be found because it is not on the server
  - if the fmpurl starts with `fmp##://«server_address»/…` fmIDE is looking for a file on that server



## Error ### - Not allowed… - when going to a thing



You need to allow the [Full Access] account to accept fmp urls from fmIDE.

To do this you need to grant the `[Full Access]` account of the target file the `` privilege.

1. In the target file open the security settings dialog using File > Manage > Security… 

![image](https://github.com/fmIDE/fmIDE/assets/1243002/40352722-78a2-45c2-8a41-afd694ffa454)

![image](https://github.com/fmIDE/fmIDE/assets/1243002/0e9be693-ecca-4d79-ba1f-88ce0e80dbde)
 
## More

«todo»

