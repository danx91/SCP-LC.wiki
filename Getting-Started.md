# Introduction
This is SCP: Lost Control wiki and it's designed to help developers with editing this gamemode. This wiki does not containt all functions and hooks, it is more like a guide that will help developers understand how to do things in this gamemode.

# Getting Started
Short guide how to start editing this addon
## Sorce code
First of all you have to have source code of this gamemode - download it from GitHub or decompile workshop addon. Create new directory in `addons` folder and then put there source code of gamemode (e.g. `steamapps/common/GarrysMod/garrysmod/addons/scplc/gamemodes`). 
## Editor
Use your favorite editor, but I highly suggest you to use editor that support workspaces (like `sublime text` or `VS Code`) because it helps a lot. If you want (for some unknown reasons) to stick with `Notepad++`, you can do it, but it'll make your life harder.
## Naming
All files are divided into 4 folders: `core`, `languages`, `mapconfigs`, `modules`. Each folder is designed to hold different types of files.
 - `core` --- holds library files that don't interact with gamemode directly
 - `modules` --- holds most of gamemode files
 - `mapconfigs` --- holds configuration files for maps
 - `languages` --- holds all languages

All files are automatically included, that means you don't have (and you really shouldn't) use `include` function.

All files are named after their content, that means player related stuff will most likely be located in files containing *player* in name.

*You shouldn't edit `cl_init.lua`, `sv_init.lua` and `shared.lua` files!*
## Loading order
1. Core
2. Languages
3. sh_module.lua
4. cl/sv_module.lua
5. Modules
6. Map Config

Order of files inside folder is **ascending** by name. But if your code is well designed the loading order shouldn't be problem. If it's, you can always delay loading of things in [timer](https://wiki.facepunch.com/gmod/timer.Simple) (*Sick!*).
