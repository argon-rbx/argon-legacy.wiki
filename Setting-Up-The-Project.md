# Visual Studio Code
1. Create new folder - there will be stored you project
2. Open it by right-clicking -> `Open with Code` or inside VSC by pressing `File` -> `Open Folder`
3. Start Argon by pressing <kbd>F1</kbd> -> `Argon: Open Menu` *(after initial project setup Argon will start automatically)*
4. If you didn't change any extension settings you are good to go. If you did, follow these steps:
   * If you disabled [Auto Run](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#extension--auto-run) setting run local server by pressing <kbd>F1</kbd> -> `Argon: Open Menu` -> `Run Argon`
   * If you disabled [Auto Setup](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#extension--auto-setup) setting create [Root Folder](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#directories--root-folder) *(`src` by default)* inside newly created folder. If you want to use custom paths, add [Project File](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#project-file)
5. If you want to port existing place from Roblox Studio, look at this [Porting Projects](https://github.com/argon-rbx/argon-legacy/wiki/Porting-Projects) feature. If you want to start from scratch, inside [Root Folder](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#directories--root-folder) *(`src` by default)* create folders with services you want to sync. And then just create new scripts and instances you want, you can learn more in the [Managing Instances](https://github.com/argon-rbx/argon-legacy/wiki/Managing-Instances) section

***

# Roblox Studio
If you didn't change any plugin settings everything is ready. If you did, follow these steps:
1. Open plugin *(top bar -> plugins -> Argon)*
2. If you are using custom [Host](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#server--host) or [Port](https://github.com/argon-rbx/argon-legacy/wiki/VSC-extension-explained#server--port) enter it
3. Press **CONNECT**, and it's done!