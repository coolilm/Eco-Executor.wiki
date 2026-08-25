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