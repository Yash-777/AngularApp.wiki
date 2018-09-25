#### 'ng' is not recognized as an internal or external command
```cmd
D:\AngularProjects\AngularApp>ng
'ng' is not recognized as an internal or external command,
operable program or batch file.
```

---

Total installation process of Node and npm modules.
```cmd
Microsoft Windows [Version 10.0.17134.285]
(c) 2018 Microsoft Corporation. All rights reserved.

D:\AngularProjects\AngularApp>node --version
v6.10.2

D:\AngularProjects\AngularApp>node -p process.versions.v8
5.1.281.98

D:\AngularProjects\AngularApp>npm -g install
C:\Users\yashwanth.m\AppData\Roaming\npm
`-- angular-app@0.0.0
  +-- @angular/animations@4.4.7
  | `-- tslib@1.9.3
  +-- @angular/common@4.4.7
  +-- @angular/compiler@4.4.7
  +-- @angular/core@4.4.7
  +-- @angular/forms@4.4.7
  +-- @angular/http@4.4.7
  +-- @angular/platform-browser@4.4.7
  +-- @angular/platform-browser-dynamic@4.4.7
  +-- @angular/router@4.4.7
  +-- core-js@2.5.7
  +-- jquery@3.3.1
  +-- rxjs@5.5.12
  | `-- symbol-observable@1.0.1
  `-- zone.js@0.8.26
```

Installing `@angular/cli`
```cmd
D:\AngularProjects\AngularApp>npm install -g @angular/cli
C:\Users\yashwanth.m\AppData\Roaming\npm\ng 
->
C:\Users\yashwanth.m\AppData\Roaming\npm\node_modules\@angular\cli\bin\ng
C:\Users\yashwanth.m\AppData\Roaming\npm
`-- @angular/cli@6.2.3

npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@^1.2.2 (node_modules\@angular\cli\node_modules\chokidar\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.4: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
`-- @angular/cli@1.2.6
```
From the installation folder open the terminal and type ng « (C:\Users\yashwanth.m\AppData\Roaming\npm)
<br />
Set path to `ng.cmd` as **`set path=%path%;%AppData%\npm\`**
```cmd
C:\Users\yashwanth.m\AppData\Roaming\npm>ng
You are running version v6.10.2 of Node.js, which is not supported by Angular CLI v6.
The official Node.js version that is supported is 8.9 and greater.

Please visit https://nodejs.org/en/ to find instructions on how to update Node.js.
```
Uninstall the latest version and install the supported version related to node version.

```node
npm uninstall -g @angular/cli
npm install -g @angular/cli@1.2.6
```
To check Angular CLI version.
```npm
C:\Users\yashwanth.m\AppData\Roaming\npm>ng
ng version <options...>
  Outputs Angular CLI version.
  aliases: v, --version, -v
  --verbose (Boolean) (Default: false) Adds more details to output logging.
    aliases: --verbose

C:\Users\yashwanth.m\AppData\Roaming\npm>ng -v
    _                      _                 ____ _     ___
   / \   _ __   __ _ _   _| | __ _ _ __     / ___| |   |_ _|
  / △ \ | '_ \ / _` | | | | |/ _` | '__|   | |   | |    | |
 / ___ \| | | | (_| | |_| | | (_| | |      | |___| |___ | |
/_/   \_\_| |_|\__, |\__,_|_|\__,_|_|       \____|_____|___|
               |___/
@angular/cli: 1.2.6
node: 6.10.2
os: win32 x64
```
