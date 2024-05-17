This page helps you when you are in trouble with fmIDE… or at least I hope one day it will! 🚧 page VERY under construction 🚧


# 🚼 Troubles Getting Started

Teetheing troubles?

## Where are the docs?

fmIDE documentation can be found in the [fmIDE Wiki]

## How can I learn how to use fmIDE

- Read the docs
- In the fmIDE file there are a bunch of example scripts
- Look at some apps that use fmIDE
  - The [script used in Cross Check]( (https://github.com/fmIDE/Script-fmIDE-Go-to-Thing-from-CrossCheck/blob/main/Script-fmIDE-Go-to-Thing-from-CrossCheck.txt) to jump to a thing using fmIDE.
    - The first part (including a large If/Else If/Else If… block) sets the necessary variables describing the record where you are in the app
    - The end part constructs the fmp URL from these variables and opens it
- Contact MrWatson!

# ⬇️ Install troubles

Let's get this thing going…

## Where do I get the latest fmIDE?

Download the latest release of fmIDE from [fmIDE repo's releases page](https://github.com/fmIDE/fmIDE/releases/latest)

## How do I Install fmIDE?

Follow the [fmIDE Installation Guide]

# ⌨️ Programming troubles

## How can I construct an fmIDE URL to jump to a thing in FileMaker?

See the [fmIDE 'Name-that-Thing' API](https://github.com/fmIDE/fmIDE/wiki/fmIDE-'Name-that-Thing'-API) Page

# 🏃‍♀️ Runtime troubles

If you have problems whilst using fmIDE we (nerds) call that runtime troubles

## Unable to open file when going to a thing / Error 802

When trying to go to a thing in a file you may see error 802:

<img width="1084" alt="image" src="https://github.com/fmIDE/fmIDE/assets/1243002/6235c022-d8c2-4891-8a6e-8507b063e0a1">


Maybe the file could not be found because…

- **the file is not open in FileMaker**
  - If the fmpurl starts with `fmp##://$/…` fmIDE is looking for an *open* file ($ = open file)
    - Open the file first
- **the file is not open on the server**
  - If the fmpurl starts with `fmp##://«server_address»/…` fmIDE is looking for a file on that server
    - Check that the file is hosted and open and that the name matches
- **the wrong instance of FileMaker is being targeted**
  - The operating system does not always target the right instance of FileMaker
  - The number in the protocol, e.g. the 20 in fmp20, indicates which version of FileMaker is being targeted
  - If the version number in the fmp## protocol is the wrong version number…
    - either change the fmp protocol used in the source app generating the url
    - or install the nececary version of FileMaker
  - If you have multiple instances (copies) of the target version of FileMaker on your machine, then the fmpurl may be opening in the wrong instance. To solve this you can…
    1. Try changing which instance of FileMaker you use for programming to the one that gets targeted
    2. Remove all extra instances of FileMaker so that you only have one instance of FileMaker on your machine
    3. Reinstall FileMaker, which MAY cause the new version to be the default target instance.



## Not allowed… when going to a thing / Error ###



You need to allow the [Full Access] account to accept fmp urls from fmIDE.

To do this you need to grant the `[Full Access]` account of the target file the `` privilege.

1. In the target file open the security settings dialog using File > Manage > Security… 

![image](https://github.com/fmIDE/fmIDE/assets/1243002/40352722-78a2-45c2-8a41-afd694ffa454)

![image](https://github.com/fmIDE/fmIDE/assets/1243002/0e9be693-ecca-4d79-ba1f-88ce0e80dbde)


[fmIDE Wiki]:https://github.com/fmIDE/fmIDE/wiki
[fmIDE Installation Guide]:https://github.com/fmIDE/fmIDE/wiki/About-fmIDE-Installation-and-Setup