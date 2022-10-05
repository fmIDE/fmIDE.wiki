[[/images/fmIDE.png|fmIDE Logo]]

[A FileMaker Integrated Development Environment]


fmIDE is a FileMaker module to make integration of your FileMaker database into your development processes and analysis tools easier and tighter!



# Welcome to the fmIDE wiki!


This is where fmIDE will be documented.

- [fmIDE README](https://github.com/fmIDE/fmIDE#readme)
- [Introducing fmIDE](#introducing-fmIDE)
- [Installing fmIDE](#installing-fmide)
- [fmIDE 'Name that Thing' API](fmIDE-'Name-that-Thing'-API)
  - [parameters](fmIDE-'Name-that-Thing'-API-Parameters)
  - [fmp urls](fmIDE-'Name-that-Thing'-API-fmp-urls)
- [fmIDE Thingamajig URIs - and the magical URIcorn 🦄](fmIDE-Thingamajig-URIs---and-the-magical-URIcorn-🦄)
- [fmIDE Actions](fmIDE-Actions)
- Internals
  - [fmIDE Naming Conventions](https://github.com/fmIDE/fmIDE/wiki/fmIDE-Naming-Conventions)
- Bonus Material
  - [fmIDE Cheatsheet](https://github.com/fmIDE/fmIDE/wiki/fmIDE-Cheatsheet) // tips how to get on in the FileMaker GUI
 
# Introducing fmIDE

- [What is it?](#what-is-it)
- [What's it for?](#whats-it-for)
- [Who's it for?](#whos-it-for)

## What is it?

**fmIDE is…**

- a FileMaker script module.
- a one-script API between your FileMaker database, the FileMaker development environment and external FileMaker tools & documentation.
- an extension of the FileMaker development environment (Script Workspace, Layout Workspace and all the various editing dialogs), which allows you to jump straight to a thing you name.
- a tool to integrate your FileMaker database more closely with your documentation and FileMaker development tools.

## What's it for?

- fmIDE deep links into your FileMaker databases.
- fmIDE integrates with your analysis tools to make finding the right element in your database as simple as a click or a key-press!
- fmIDE automates your daily development workflows and boosts your productivity by running script-like fmIDE-actions.
- fmIDE builds on top of FileMaker development steps (Open Manage…, etc.) **and on the MBS Plugin** developer extras to provide a richer development environment and experience.

## Who's it for?

- fmIDE is for FileMaker Developers who develop FileMaker Databases
- fmIDE is built by FileMaker Developers for FileMaker Developers


# Installing fmIDE

1. Download
   - Download and open the fmIDE file in FileMaker
2. Copy
   - Open the Script Workspace
   - Copy the `fmIDE Module` folder (or just the `fmIDE` script, if you want a minimal footprint) 
3. Prime, Paste & Permit
   - If your database's P.T.O.-names, base-table-names and base-layout-names differ from each other
     - You'll need to prime the database by [customising the fmIDE Interface Callback Scripts](#customising-fmide)
   - In each database file of your solution…
     1. Paste the code into the Script Workspace
     2. Grant [FullAccess] users permission to run scripts via fmp urls
       - Open `Security > Advanced > Extended Privileges` 
       - choose the `fmurlscript` extended privilege
       - check the [FullAccess] privilige set
       - Select [X] On for the [Full Access] Privilege Set
   - Note: In fm19.5.2 or greater, due to the heightened security measures, you will also have to allow fmpurls from that source, when the first fmpurl is received from an external tool/page.
4. 

# Saying Hello to fmIDE

Once you have the fmIDE file open in FileMaker, try opening these urls:

[Run the `Hello` script](fmp://$/fmIDE?script=Hello) in the fmIDE demo file (to test fmp-url permissions):

    fmp://$/fmIDE?script=Hello

[Edit the `Hello` script](fmp://$/fmIDE?script=fmIDE&$script_name=Hello) using the `fmIDE 'name that thing' API`:

    fmp://$/fmIDE?script=fmIDE&$script_name=Hello


Note: fmp-urls are sadly not supported in GitHub
- For now, to follow the fmp url please copy+paste the urls to your browser's address line.
- Maybe later, we can get a project started to create a Chrome extension to add links to fmp urls?


# Customising fmIDE

5. Customise fmIDE to your database
   - Do this step, 
     - if your base tables are named differently to their PTO (layout table), or
     - if your 
   - Copy & Paste the fmIDE Callback API script folder to your first file
   - Edit the scripts, so they return the data for your DB
   - Copy & Paste the customised fmIDE Callback API script folder to each file

# Calling fmIDE

You can call the fmIDE script

- by fmp-url (recommended)
- by name
- directly

Here are some exmaple fmpurls.

Maybe you have already seen fmpurls to run scripts?

  - [RUN the script "Find Rabbits" in "FileA"](fmp19://$/FileA?script=Find%20Rabbits)
    - fmp19://$/FileA?script=Find%20Rabbits
  - [RUN the script "Open URL" in "FileA"](fmp19://$/FileA?script=Open%20URL)
    - fmp19://$/FileA?script=Open%20URL

With fmIDE you can EDIT scripts
  - [EDIT the script "Find Rabbits" in "FileA"](fmp19://$/FileA?script=fmIDE&$script_name=Find%20Rabbits)
    - fmp19://$/FileA?script=fmIDE&$script_name=Find%20Rabbits
  - [EDIT the script "Open URL" in "FileA"](fmp19://$/FileA?script=fmIDE&$script_name=Open%20URL&$script_step_number=3)
    - fmp19://$/FileA?script=fmIDE&$script_name=Open%20URL&$script_step_number=3

