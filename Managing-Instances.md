# Supported Actions
Argon will recognize and properly sync following file actions:
* Creating
* Deleting
* Renaming
* Changing directory
* Changing script type
* Changing instance class
* Changing properties
* Updating file source

***

# Adding Services
To sync more services such as: `Workspace`, `ReplicatedStorage`, `ServerScriptService`, inside [Root Folder](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#directories--root-folder) *(`src` by default)* create new folder with respective name. If you want services or subfolders to be in a different location, use [Project File](https://github.com/argon-rbx/argon-legacy/wiki/VSC-Extension-Explained#project-file).

***

# Creating Scripts
To create script with no children simply create file using right click -> New File. To create script with children create folder and name it same as the main script. Then add create .source script - this one will contain code for the main script. And then to the same folder add rest of your regular scripts. To properly create scripts you need to follow this schema:
| Type   | Regular Script  | Script With Children | Script With Children, [Compatibility Mode](https://github.com/argon-rbx/argon-legacy/wiki/VSC-Extension-Explained#directories--compatibility-mode) |
|--------|-----------------|----------------------|-----------------|
| Module | name.lua        | .source.lua          | init.lua        |
| Server | name.server.lua | .source.server.lua   | init.server.lua |
| Local  | name.client.lua | .source.client.lua   | init.client.lua |
> .lua or .luau - both file extensions are supported

### Examples:
* Local script named `GuiHandler` inside `game.StarterGui`:
```
src
│
└── StarterGui
    │
    └── GuiHandler.client.lua
```

* Script named `GameController` inside `game.ServerScriptService` containing module script named `EventListener`:
```
src
│
└── ServerScriptService
    │
    └── GameController
        |
        ├── .source.server.lua
        |
        └── EventListener.lua
```

***

# Creating Instances
To create new instance simply create new folder and name it however you want. In Roblox Studio it will create as folder, to change instance class follow steps below.

***

# Creating .Properties File
This is a JSON file containing instance properties and its class *(this file is not required for Argon to work properly)*. It should be created following this schema:
| Default          | [Compatibility Mode](https://github.com/argon-rbx/argon-legacy/wiki/VSC-Extension-Explained#directories--compatibility-mode) |
|------------------|----------------|
| .properties.json | init.meta.json |

***

# Setting Instance Class
To set instance class simply add `Class` variable to [.properties](#Creating-Properties-File) file and set it to desired class name. Example:
```json
{
    "Class": "Frame"
}
```

***

# Adding Instance Properties
To modify instance properties simply add your properties names as variables in [.properties](#Creating-Properties-File) file and set their values. Example:
```json
{
    "Class": "TextLabel",
    "Visible": false,
    "SizeConstraint": "Enum.SizeConstraint.RelativeXY",
    "Position": [200, 0, 100, 0],
    "Size": [0, 0.5, 0, 0.3],
    "TextColor3": [0, 0, 1],
    "AnchorPoint": [0, 0],
    "Text": "ArgonIsCool",
    "ZIndex": 5
}
```
There is no [.properties](#Creating-Properties-File) file for scripts thus if you want to disable a script add `--disable` flag at the very beginning of your code. Example:
```lua
--disable
local ReplicatedStorage = game:GetService('ReplicatedStorage')
local Players = game:GetService('Players')

print('someStuff')
```