[[/images/fmIDE.png|fmIDE Logo]]

A FileMaker Integrated Development Environment

# Welcome to the fmIDE wiki!


This is where fmIDE will be documented.

- [fmIDE: 'What is it?'](#fmide-what-is-it)
- [fmIDE: 'What's it for?'](#fmide-whats-it-for)
- [fmIDE: 'Who's it for?'](#fmide-whos-it-for)
- [fmIDE README](https://github.com/fmIDE/fmIDE#readme)
- [Installation](#fmide-installation-and-setup)
- [fmIDE 'Name that thing' API](fmIDE-'Name-that-thing'-API)
- [fmIDE Actions](fmIDE-Actions)

# fmIDE: 'What is it?'

**fmIDE is…**

- an extension of the FileMaker development environment (Script Workspace, Layout Workspace and all the various editing dialogs), which allows you to jump straight to a thing you name.
- a tool to integrate your FileMaker database more closely with your FileMaker development tools.
- a FileMaker script module.
- a one-script API between your FileMaker database, the FileMaker development environment and external FileMaker tools & documentation.

# fmIDE: 'What's it for?'

- fmIDE runs fmIDE-actions to help automate your daily workflows through the development process and boost your productivity.
- fmIDE integrates with your analysis tools to make finding the right element in your database as simple as a click or a key-press!
- fmIDE builds on top of FileMaker development steps (Open Manage…, etc.) **and the MBS Plugin** developer extras to provide a richer development environment.

# fmIDE: 'Who's it for?'

- fmIDE is built by FileMaker Developers for FileMaker Developers


# fmIDE Installation and Setup

1. Download the fmIDE demo file
2. Copy the fmIDE Module script folder
3. Paste it into each of your FileMaker files
4. Setup Security
   - Grant [Full Access] users permission to run fmpurls:
     - Go to File > Manage > Manage Security
     - Press [Advanced Settings…]
     - Navigate to the [Extended Privileges] panel
     - Double click the fmurlscript entry
     - Select [X] On for the [Full Access] Privilege Set
   - Note: In fm19.5.2 or greater, due to the heightened security measures, you will also have to allow fmpurls from that source, when the first fmpurl is received from an external tool/page.
5. Customise fmIDE to your database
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

# fmIDE Actions

fmIDE runs fmIDE-actions

[TO DO]

See the [fmIDE Action Script Reference](fmIDE Action Script Reference)