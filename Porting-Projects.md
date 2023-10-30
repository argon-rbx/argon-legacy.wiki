# From Roblox Studio to Visual Studio Code
To start porting go to `Tools` -> [Port to VS Code](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#port-to-vs-code) *(Roblox plugin)*. Behaviour of this action can be controlled by following settings:
### [Only Code Mode](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#Only-Code-Mode)
Changes whether every instance or only script instances, instances containing other script instances should be ported.

### [Property Syncing](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#Property-Syncing)
If this setting is disabled there will be no .properties files thus every instance class and properties won't be saved. If you want to use Argon as source control tool you have to enable this option.

### [Class Filtering](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#Class-Filtering)
Applies whitelist or blacklist filter on selected classes.

### [Synced Directories](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#Synced-Directories)
Only instances from selected directories will be synced.

#### There is also an option to ignore single instances described on this [page](https://github.com/argon-rbx/argon-legacy/wiki/Filtering-Options).

***

# From Visual Studio Code to Roblox Studio
To start porting go to `Tools` -> [Port to Roblox](https://github.com/argon-rbx/argon-legacy/wiki/Roblox-Plugin-Explained#port-to-roblox) *(Roblox plugin)*. In this case everything is ported and every filter is ignored.