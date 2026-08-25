## Introduction

Eco Executor is a plugin that almost replicates real roblox executors made for roblox developers to pentest/debug their game.

## Installation

To install the plugin, go to the [Eco Executor Github repo](https://github.com/coolilm/Eco-Executor) and then go to the **releases**, and download the **latest one**.

## Setup

Once you have the rbxm file downloaded on your PC, you can go to: **File Explorer** \> **This PC** \> **Local Disk** \> **Users** \> **User** \> **AppData** \> **Local** \> **Roblox** \> **Plugins**

Like these:

<img width="397" height="31" alt="Screenshot2025-08-09092708" src="https://github.com/user-attachments/assets/28a78072-788b-4905-a4ec-62966183084c" />

Or just open the roblox studio and edit any of your existing roblox place/create a new one, and head to the plugins tab and click plugins folder, then insert the downloaded rbxm file into the plugins folder.

<img width="840" height="445" alt="Screenshot2025-08-09093011" src="https://github.com/user-attachments/assets/d811bc78-a287-4961-9e05-7f662512055d" />

<img width="840" height="117" alt="Screenshot2025-08-09093256" src="https://github.com/user-attachments/assets/574ec38b-6fa8-4d46-a849-bf9cc5c8c62f" />


<img width="154" height="120" alt="Screenshot2025-08-09093412" src="https://github.com/user-attachments/assets/9701b808-6e14-4b88-89ee-b16c1fefd251" />

**WARNING**:
  Using this on an unpublished game will make the executor unstable.

# Eco Config

<img width="427" height="487" alt="image" src="https://github.com/user-attachments/assets/29e490af-ae02-4433-b14c-18b35a329cc5" />


### Injection

The injection is an option which can be disabled or enabled, to toggle whether or not to initialize the eco executor when play testing.

### Debug mode

Self-explanatory, which, if toggled enabled, the plugin will warn about some security settings in the game settings if some settings are turned off and loadstring.

### Auto execute scripts

This option has 2: toggle it, or manage it. If the user enables the **Auto execute scripts**, any script that is an auto file will automatically be executed upon play testing the game. If the user wants to manage the auto files, it can be done by clicking manage on the option, then the user can import from file (**.lua**, **.luau**, **.txt** files only), or import from selection, export the auto file to the workspace (**Right-Click**), and delete the auto file (**Left-Click**).

### Reset plugin keys

As the text says in the [image](https://github.com/coolilm/Eco-Executor/wiki/Eco-Executor-Documentation/#eco-config), it will removes all data that was saved to every keys in the eco executor plugin.

# File System

## File

Eco Executor provides a file system for allowing file interaction in PC.

## Import from File

Allows the user to import `.txt`, `.lua` , and a `.luau` file into the editor.

## Execute from File

Allows the user to execute the code in the file content by selecting the file in the PC.

## FileStore

Eco Executor also has another alternative file system, except that the saving system doesn't use a **DataStoreService.**

## Save to FileStore

Saves the current editing code into the file store, naming the file if the first line in the editor has

```luau
--!nameFile FileName
```
- The `FileName` is a placeholder name, change to whatever you like.

## Import from FileStore

Opens a FileStore UI to view the files saved to import to.

<img width="840" height="432" alt="Screenshot2025-02-15115032" src="https://github.com/user-attachments/assets/1c9dc752-c080-4bc8-9a78-5a9b99aa98f0" />

## Delete file in FileStore

Deletes a file in the FileStore.

## Overwriting a file in FileStore

There's one more comment directive when saving the file into the FileStore

```luau
--!overwriteFile FileName
```

When there is this code in the first line, it will find a file matching the `FileName` And when it does, it will overwrite the file content with the current one.

# Eco Console
Eco Executor has a console for debugging while being undetected (Known as Eco Console)

<img width="840" height="476" alt="Screenshot" src="https://github.com/user-attachments/assets/b1ddee82-cb5c-4f5c-8e39-cf82161221a9" />


## Console input

The console has its own input, so the user doesn't have to execute code to get the text get outputted to the console

<img width="840" height="476" alt="Screenshot1" src="https://github.com/user-attachments/assets/0bffed9d-88df-41cb-8f0d-24ec6587bb02" />


### Console Filters

Used for filtering the outputs in the console.
 
<img width="840" height="476" alt="Screenshot2" src="https://github.com/user-attachments/assets/0c9f2d8b-a832-4e29-8ba4-c048e66926ac" />


- For more information, see the console functions.

# Credits
Thanks to these people for the amazing resource.

### [SQLanguage](https://github.com/3skue)

Thanks for the [xAPI](https://github.com/3skue/xAPI4/)

### [NiceBuild1](https://devforum.roblox.com/u/nicebuild1/summary)

Thanks for the [Syntax Highlighter](https://devforum.roblox.com/t/realtime-richtext-lua-syntax-highlighting/2500399)

### [12345koip](https://github.com/12345koip)

Thanks for the [copyrawmetatable](https://github.com/12345koip/Luau-copyrawmetatable)

### [strawbberrys](https://github.com/strawbberrys)

Thanks for the [getnamecallmethod](https://github.com/strawbberrys/getnamecallmethod)

### [3rdit](https://github.com/3rdit)

Thanks for making [unctest](https://github.com/unified-naming-convention/NamingStandard/blob/main/UNCCheckEnv.lua) possible