# Supported Actions
Argon will recognize and properly sync following file actions:
* Creating
* Deleting
* Renaming
* Changing directory
* Changing script type
* Changing properties
* Updating source

# Defining Script Type
To properly create script you need to follow this schema:
| Type   | Regular Script  | Script With Children | Script With Children, [Compatibility Mode](https://github.com/DervexHero/Argon/wiki/VSC-Extension-Explained#directories--compatibility-mode) |
|--------|-----------------|----------------------|-----------------|
| Module | name.lua        | .source.lua          | init.lua        |
| Server | name.server.lua | .source.server.lua   | init.server.lua |
| Local  | name.client.lua | .source.client.lua   | init.client.lua |
> .lua or .luau - both file extensions are supported

# Creating .Properties File
This is a JSON file containing instance properties and class, which is should be created following this schema:
| Default          | [Compatibility Mode](https://github.com/DervexHero/Argon/wiki/VSC-Extension-Explained#directories--compatibility-mode) |
|------------------|----------------|
| .properties.json | init.meta.json |

# Setting Instance Class
Simply add `Class` variable to [.Properties](#Creating-Properties-File) file and set it to desired class name. Example:
```json
{
    "Class": "Frame"
}
```

# Adding Instance Properties
Simply add your properties names as variables in [.Properties](#Creating-Properties-File) file and set their values. Example:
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