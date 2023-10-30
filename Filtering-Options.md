# Roblox Studio
There are various, important filtering options when using [Port to VS Code](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#port-to-vs-code). Here is a detailed explanation of all of them.

## Ignoring Single Instances
To achieve that you have to add `ArgonIgnore` attribute to selected instance. Only attribute name is important, type doesn't matter and value can be left empty. Example:\
![image](https://user-images.githubusercontent.com/78505208/210117772-70e7f840-cd94-4766-80ad-fc1b418a9930.png)

## Whitelisting or Blacklisting Classes
You can achieve this using [Class Filtering](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#class-filtering) option. First select mode:
* **Ignore** - blacklist
* **Allow** - whitelist

and then enter the classes you want to be filtered inside text box *(separated with commas)*.

## Enabling or Disabling Directories
Achievable with [Synced Directories](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#synced-directories) option. Simply select directories you want to be ported using buttons. List of available directories:
* Workspace
* Players
* Lighting
* MaterialService
* ReplicatedFirst
* ReplicatedStorage
* ServerScriptService
* ServerStorage
* StarterGui
* StarterPack
* StarterPlayer
* Teams
* SoundService
* Chat
* LocalizationService
* TestService