### Quick note:
As mentioned on main page, you can use R3V2 on almost every system (Windows, macOS, Linux or Even on your browser).<br>
To use it with all features, is recommended you using Windows, since PC version was meant to run on Windows and many other features requires tools that were built for this OS.

## Windows
#### Stable Version <i>(Compiled)</i><br>
- You can download it from <a href="https://themitosan.github.io/" target="_blank" title="Click here to visit TheMitoSan's Website">TheMitoSan's Website</a> and install as a regular software. By far this is the easiest way to install R3V2 on windows!<br>

#### Using NW.js - Compiling <code>node_modules</code>
* Clone this repository
* Rename <code>nw_package.json</code> to <code>package.json</code>
* Open <code>cmd</code> on this location, run <code>npm install</code> and wait! <i>(This process may take a while)</i>
* Extract <code>memoryjs</code> folder from "nw_easyinstall.zip" inside <code>node_modules</code>
* Run <code>npm start</code>

#### Using NW.js - Easy Install
* Clone this repository
* Extract all contents from "nw_easyinstall.zip" where "nw_package.json" is located
* Download <a href="https://dl.nwjs.io/v0.38.4/" target="_blank">NW.js 0.38.4</a> and extract it where "nw_package.json" is located 
* Rename "nw_easyinstall_package.json" to "package.json"
* Run <code>nw.exe</code>

#### Using Electron
* Clone this repository
* Rename <code>electron_package.json</code> to <code>package.json</code>
* Open <code>cmd</code>, run <code>npm install</code> and wait! (Make sure to have VS 2017 installed - otherwise it will fail!)
* Run <code>npm start</code>

This video shows how to install R3V2 on windows with more details:<br>
[YouTube: How to Setup R3V2](https://www.youtube.com/watch?v=s6xdwc72L4U)<br><br>
_<sup>PS: A new video is being created teaching how to install using new methods!</sup>_

### Linux
This process is almost the same for windows!
What differs - To run R3V2:

- Open your terminal (<code>bash</code>) and navigate to R3V2 folder
- Execute this line: <code>./nw</code>

Download Links: [ <a href="https://dl.nwjs.io/v0.38.4/nwjs-sdk-v0.38.4-linux-ia32.tar.gz" target="_blank">x86 / 32 Bits</a> or <a target="_blank" href="https://dl.nwjs.io/v0.38.4/nwjs-sdk-v0.38.4-linux-x64.tar.gz">x64 / 64 Bits</a> ]

### macOS
- Clone this repository
- Click using right button on <code>nw.app</code> and select "Show Package Contents"
- Navigate to <code>Contents/Resources</code> and create a new folder labelled <code>app.nw</code>
- Paste all content from cloned repo inside this folder
- Go back to NW folder and run <code>nw.app</code>

Download Link: [ <a target="_blank" href="https://dl.nwjs.io/v0.38.4/nwjs-sdk-v0.38.4-osx-x64.zip">x64 / 64 Bits</a> ]
